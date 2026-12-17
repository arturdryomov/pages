---
title: "Appreciating Backpressure Design"
description: "One image pipeline in Python, Go and Java"
date: "2026-12-17"
slug: "appreciating-backpressure-design"
---

The best thing I tend to bring from travels is... food.
Just can’t imagine a life without [empanadas](https://en.wikipedia.org/wiki/Empanada)
at this point, but without exploring and trying it out, I’m not sure I’d have heard of it.
Development ecosystems are not that different from travelling.
Each one — like countries — has its established culture, approaches and nuances.
It’s debatable whether the cross-pollination of practices across development bubbles is a good idea,
but sometimes even knowing how things are done on the other side of the fence
raises questions. Like, what could’ve been different.
In this particular scenario — dealing with [backpressure](https://en.wikipedia.org/wiki/Back_pressure).
One of the rare terms shared by developers and plumbers alike.

# The Task

The example problem here is mundane — resize hundreds (or thousands, or millions, or billions)
of images. Well, perhaps dealing with billions is a bit much for a single machine —
sharding and distribution might be a good idea. Millions though — shouldn’t be a problem
for a single node. The constraints:
each image is 5 MB, it’s fetched from the network and then resized, and the whole thing has to fit into 512 MB of RAM.

# Python

## Naive Solution

Going all-in on `async` should be a suitable approach.
Not a lot to explain here: fetch each image, resize it,
and run one task per image under an `asyncio.TaskGroup`.

```python
IMAGE_SIZE_BYTES = 5_000_000

async def fetch_image(image_url: str) -> bytes:
    # Simulate I/O-bound work
    await asyncio.sleep(0.01)

    return b"-" * IMAGE_SIZE_BYTES

async def resize_image(image_bytes: bytes) -> bytes:
    # Simulate CPU-bound work
    await asyncio.to_thread(time.sleep, 0.1)

    return image_bytes[: IMAGE_SIZE_BYTES // 10]

async def process_image(image_url: str) -> None:
    await resize_image(await fetch_image(image_url))

async def main() -> None:
    image_urls = [f"localhost/{image_idx}" for image_idx in range(1_000)]

    async with asyncio.TaskGroup() as images_group:
        for image_url in image_urls:
            images_group.create_task(process_image(image_url))


if __name__ == "__main__":
    asyncio.run(main())
```

Even though it looks fine, running it will not be successful.

```console
$ container run --memory "512M" --interactive --remove "python:3.13-alpine" python - < naive.py
$ echo $?
137
```

The `137` exit code means that the process was terminated with `SIGKILL`.
Further examining `/sys/fs/cgroup/memory.events` shows that it was an `oom_kill` —
meaning the script ran out of memory. Why though? There are no obvious issues with the code itself.

Well, this is a classic backpressure problem — the flow is correct but under stress it breaks.
The problem is in the details. Fetching an image is a network task —
which is I/O-bound. Resizing an image — a CPU-bound task. Often the latter
is slower than the former, which becomes a problem in no time.

All 1000 tasks start at once, and their fetches finish much faster than resizing can keep up with.
Each image then occupies RAM, waiting to be resized. 1000 × 5 MB is 5 GB, which is too much
for the 512 MB quota.

The waiting itself happens inside the `asyncio.to_thread` call.
Under the hood it’s a `loop.run_in_executor` with the default `ThreadPoolExecutor` instance.
The executor’s work queue is `queue.SimpleQueue`, which is unbounded.
Unfortunately the executor does not expose the queue or its maximum size, which [can lead to issues](https://bugs.python.org/issue29595).

It’s worth noting that limiting the queue size would not be an amazing design either —
what to do with overflowing tasks? Just drop them?
A more sensible choice is to make the submission wait, which brings us to...

## Not So Naive Solution

```python
async def resize_images(images_queue: asyncio.Queue[bytes]) -> None:
    try:
        while True:
            await resize_image(await images_queue.get())
    except asyncio.QueueShutDown:
        pass

async def main() -> None:
    image_urls = [f"localhost/{image_idx}" for image_idx in range(1_000)]
    images_queue = asyncio.Queue[bytes](maxsize=5)

    async with asyncio.TaskGroup() as images_group:
        for _ in range(os.process_cpu_count()):
            images_group.create_task(resize_images(images_queue))

        for image_url in image_urls:
            await images_queue.put(await fetch_image(image_url))

        images_queue.shutdown()
```

Instead of creating a new task per image, there is a limited number
of tasks doing the resizing — in this case, `os.process_cpu_count()` since
this kind of work is CPU-bound. Such tasks pick images from
an `asyncio.Queue`. The queue is bounded (unlike the `queue.SimpleQueue` from the previous approach).
When it’s full, `put()` waits until one of the resizing tasks takes an image out.
Since fetching happens in the same loop, the next image is not fetched until then.
As a result, the slow resizing dictates the pace of the fast fetching,
and the memory footprint stays flat regardless of the number of images.

The size of this queue in this case is `5` but it’s tunable based on network conditions —
it’s a buffer that keeps resizing tasks occupied when fetching becomes slower than expected.
Each slot costs one image of memory — overall the script peaks at around 75 MB instead of 5 GB.

Runs without issues, as expected:

```console
$ container run --memory "512M" --interactive --remove "python:3.13-alpine" python - < not-naive.py
$ echo $?
0
```

# Go

The `async` keyword is absent in Go. In fact, all the classic async concepts are absent,
but the compensation is extremely powerful — goroutines, channels, `select` and more.

The implementation can be based on [the worker pool pattern](https://golangtutorial.com/golang-worker-pool/)
largely associated with Go. Goroutines are cheap and channels are built into the language,
so the pattern takes just a few lines of code. It looks a lot like
the final Python solution: `asyncio.Queue` becomes `chan`, `asyncio.TaskGroup` — `sync.WaitGroup`.
It differs in the details, but the idea is similar — instead of launching a goroutine per image,
there is a pool of goroutines picking items from a channel.

```go
func resizeImages(images <-chan []byte) {
	for imageBytes := range images {
		resizeImage(imageBytes)
	}
}

func main() {
	imageURLs := make([]string, 1_000)

	for imageIdx := range imageURLs {
		imageURLs[imageIdx] = fmt.Sprintf("localhost/%d", imageIdx)
	}

	images := make(chan []byte, 5)

	var imagesGroup sync.WaitGroup

	for range runtime.NumCPU() {
		imagesGroup.Go(func() { resizeImages(images) })
	}

	for _, imageURL := range imageURLs {
		images <- fetchImage(imageURL)
	}

	close(images)
	imagesGroup.Wait()
}
```

`images <- fetchImage(imageURL)` blocks while the channel is full (the same as `await images_queue.put()` in Python),
so the next image is not fetched until one of the workers takes one out.
`close(images)` plays the role of `images_queue.shutdown()` — it ends the loops in the workers once the channel is drained.

Go is a bit more explicit when handling backpressure.
Yes, it’s possible to launch 1000 goroutines with image bytes and oversaturate the RAM.
At the same time, channels are always bounded — there is no way to create an unbounded one.
Omitting the capacity doesn’t lift the limit — it makes the channel unbuffered, so each send waits for a receiver.
Python is the opposite — `asyncio.Queue` with the default `maxsize` of `0` is unbounded.
The same `0` means “no limit” in Python and “no buffer” in Go.

Also, it’s interesting that the worker pool pattern [seems to be as well-known as slices](https://gobyexample.com/).

# Java

This is a bit of a paradigm shift, but reactive programming can change things for the better.
It’s much more comfortable to write and read when familiar with functional programming.

The idea is standardized as [Reactive Streams](https://www.reactive-streams.org)
and implemented by
[Project Reactor](https://projectreactor.io) and
[RxJava](https://github.com/ReactiveX/RxJava), among others.
The implementation here is based on the latter but, syntax aside, it will be similar across the board.

```java
var resizersCount = Runtime.getRuntime().availableProcessors();

Flowable.range(0, 1_000)
    .map(imageIdx -> "localhost/%d".formatted(imageIdx))
    .map(imageUrl -> fetchImage(imageUrl))
    .subscribeOn(Schedulers.io())
    .flatMap(
        imageBytes -> Flowable
            .fromCallable(() -> resizeImage(imageBytes))
            .subscribeOn(Schedulers.computation()),
        /* maximum concurrency */ resizersCount
    )
    .blockingSubscribe();
```

Fetching images happens on the I/O scheduler’s threads,
resizing — on the computation ones (sized to the number of CPUs).
Since it’s `Flowable` (backpressure-aware) and not `Observable` (not backpressure-aware),
there is no need for separate queues or channels — if the resizing is not done,
a new image index from the `range` operator will not be picked and further work will
not proceed. `resizersCount` controls how many resize operations
can be done concurrently, matching how many images are held in memory.
Without it, `flatMap` falls back to a default of 128 —
which is fine most of the time, but 128 images of 5 MB each (640 MB) don’t fit into the 512 MB constraint.

And that’s a relatively simple example. Just to illustrate how deeply backpressure
support is baked in, there is [an entire `enum` of backpressure strategies](https://reactivex.io/RxJava/3.x/javadoc/io/reactivex/rxjava3/core/BackpressureStrategy.html)
that can be used. They’re meant for sources that can’t be slowed down (UI events, timers).
A lot can be done when thinking about data as streams and not as imperative values,
but again — that requires a paradigm shift.

# Bird’s-Eye View

As with travel, it’s interesting how the same task can be solved in different ways.
None of the approaches described above is worse than the others, but the strictness certainly differs.
From “tools are there” (Python) to “tools and patterns are there and strict” (Go)
to “shifting the view might help” (reactive Java).
Understanding the underlying issue is more important than anything else though.

Widening horizons certainly doesn’t hurt — same as with empanadas!
