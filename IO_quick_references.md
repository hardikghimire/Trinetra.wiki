A primer on operating-system level I/O and concurrency concepts.

This is the "read this first" companion to the comprehensive doc — it covers the
underlying OS/runtime mechanisms (syscalls, buffers, blocking models, zero-copy,
io_uring, buffer pools, locking) that the comprehensive doc assumes familiarity with.

---

## What is I/O (Input / Output)?

I/O refers to any operation that moves data into or out of a process, crossing the
boundary between the CPU/process and something slower or external to it. Common
examples:
- Reading/writing files (disk, SSD, NVMe)
- Sending/receiving network data (sockets)
- Mouse / keyboard input
- Display output
- Reading from other processes (pipes, shared memory)

In general, I/O is any operation that takes input and produces output, usually
involving devices or other processes outside the CPU. The defining trait of I/O is
that it's *slow relative to the CPU*: a CPU can execute billions of instructions per
second, while a disk seek or a network round-trip can take milliseconds — millions of
CPU cycles. Almost every I/O design decision (buffering, blocking model, zero-copy,
io_uring) exists specifically to hide or amortize that speed gap.

Devices are broadly split into two categories:
- **Block devices** — data is addressed and transferred in fixed-size chunks
  (e.g. 512-byte or 4096-byte sectors). Disks, SSDs. Supports random access (seek to
  any block).
- **Character devices** — data is a stream, read/written sequentially, one unit
  (character) at a time. Keyboards, serial ports, `/dev/random`.

A process refers to open I/O resources through **file descriptors** (small integers
returned by `open()`, `socket()`, `pipe()`, etc.) — an opaque handle the kernel uses
to look up the actual file/socket/pipe state in its own internal tables. `0`, `1`,
and `2` are conventionally stdin, stdout, and stderr.

---

## What is mmap (memory mapping)?

`mmap` maps a file (or other object) into a process's virtual address space. It lets
a program access file data like regular memory — array-style pointer access instead
of `read()`/`write()` calls — which can improve performance by:
- Eliminating explicit data copies between kernel and user buffers
- Allowing the kernel to page file data in/out on demand (lazily, via page faults)
- Enabling efficient sharing of memory between processes (multiple processes can
  `mmap` the same file and see the same physical pages)
- Letting the OS's existing page-cache/eviction machinery manage the file transparently

Example (POSIX-style):
```c
void *addr = mmap(NULL, length, PROT_READ, MAP_PRIVATE, fd, 0);
```

Key flags:
- `PROT_READ` / `PROT_WRITE` / `PROT_EXEC` — what the mapping is allowed to do.
- `MAP_SHARED` — writes go back to the underlying file and are visible to other
  processes mapping the same file.
- `MAP_PRIVATE` — copy-on-write; writes are private to this process and never reach
  the file (used for loading executables/shared libraries).

How it actually works under the hood: `mmap()` itself doesn't read any data — it just
reserves a range of virtual addresses and marks the corresponding page-table entries
as "not present." The first time the program touches an address in that range, the
CPU raises a **page fault**, the kernel traps it, reads the relevant page off disk
into the page cache, wires up the page table, and resumes the program. This means
the *first* touch of a mapped region is slow (a fault + disk read), but subsequent
accesses are as fast as normal memory access until the page gets evicted.

Trade-offs:
- Great for large files accessed non-sequentially/sparsely (e.g. memory-mapped
  databases, provider-range lookup tables) since you only pay for the pages you
  actually touch.
- Page faults have their own overhead (a form of trap, similar in cost to a syscall),
  so `mmap` isn't automatically faster than `read()` for a single sequential
  full-file scan.
- `MAP_SHARED` writes are asynchronous by default — call `msync()` to force them to
  disk at a specific point rather than waiting for background writeback.

---

## Blocking vs Non-blocking I/O

- **Blocking I/O**
  The calling thread/process is suspended (taken off the CPU run queue) until the
  operation completes. Example: a `read()` that blocks until data arrives. Simple to
  reason about — code reads top-to-bottom in the order things happen — but a thread
  blocked on I/O is a thread doing nothing useful; scaling to many concurrent
  connections this way means one OS thread per connection, which gets expensive in
  both memory (thread stacks) and CPU (context-switch overhead) at scale.

- **Non-blocking I/O**
  The call returns immediately regardless of whether the operation could complete.
  If data isn't ready, the operation returns an error (or a special result like
  `EAGAIN`/`EWOULDBLOCK`) and the program can do other work and try again later. Set
  via `fcntl(fd, F_SETFL, O_NONBLOCK)`. On its own, naive non-blocking I/O just
  becomes a busy-loop (spin-polling), wasting CPU — so it's almost always paired with
  a **readiness notification mechanism** so the program can sleep until there's
  actually something to do:
  - `select()` — oldest, works on a bitmask of fds, capped at `FD_SETSIZE` (typically
    1024), O(n) scan cost per call.
  - `poll()` — like `select()` but no hard fd-count cap, still O(n) per call (kernel
    re-scans every watched fd every time).
  - `epoll()` (Linux) — the kernel maintains the interest list persistently
    (`epoll_ctl`); `epoll_wait()` only returns the fds that actually became ready,
    making it O(ready fds) instead of O(watched fds) — the reason it scales to tens
    of thousands of concurrent connections where `select`/`poll` fall over.

---

## Synchronous vs Asynchronous I/O

- **Synchronous I/O**
  The program issues an operation and waits for each operation to complete before
  issuing the next (this is a separate axis from blocking/non-blocking — you can
  poll a non-blocking fd synchronously, checking it over and over). Example flow:
  - Read file A → WAIT → got it → Read file B → WAIT → got it
  This can be inefficient when many small, independent operations are needed, since
  none of their latencies overlap.

- **Asynchronous I/O**
  The program issues multiple operations up front and gets notified when they
  complete (via callbacks, events, or completion ports/queues), without blocking the
  calling thread on any single one. Example flow:
  - Issue Read A, Issue Read B → do other work → receive notifications when A and B
    are ready
  More efficient for batching and concurrent I/O, since independent operations'
  latencies overlap instead of stacking.

  Two conceptually different async models:
  - **Readiness-based** (`epoll`) — the kernel tells you *"this fd is ready, you go
    do the read/write yourself now."* The actual data-moving syscall still happens
    on your thread, one fd at a time.
  - **Completion-based** (POSIX AIO, Windows IOCP, Linux `io_uring`) — you hand the
    kernel a fully-described operation ("read this fd into this buffer") up front,
    and it tells you *"this operation finished, here's the result"* — the kernel (or
    a helper thread) does the actual work. This removes the read/write syscall from
    the hot path entirely, which is what lets `io_uring`-based tools batch and send
    thousands of packets with a fraction of the syscalls a `select`/`epoll` +
    `send()` loop would need. See the io_uring section below.

---

## What is a syscall (system call)?

A syscall is the mechanism for a user-space program to request services from the
kernel — it's the only sanctioned door between unprivileged user code and privileged
kernel code (opening files, sending packets, allocating memory, etc. all require the
kernel, since it's the thing that actually owns the hardware). A syscall causes a
**mode switch** (user → kernel → user): the CPU flips a privilege bit, jumps into a
fixed kernel entry point, runs kernel code with full hardware access, then flips back
and returns to userspace.

That switch has real, non-trivial overhead — often estimated roughly on the order of
1000–2000 CPU cycles depending on architecture and context (mitigations like KPTI,
introduced for Meltdown, made this notably more expensive on affected CPUs by also
forcing a page-table swap on every entry/exit). At high packet or request rates, the
syscall count itself — not just the work each syscall does — becomes a bottleneck,
which is the core motivation behind batching APIs like `sendmmsg()`, `io_uring`, and
`recvmmsg()`.

Not every kernel-provided facility needs a full trap, though: Linux's **vDSO**
(virtual dynamic shared object) maps a handful of read-only kernel pages directly
into every process's address space so calls like `gettimeofday()`/`clock_gettime()`
can be served as an ordinary function call, with no mode switch at all.

Typical syscall flow:
1. User program calls `read(fd, buf, size)`
2. CPU switches from user mode → kernel mode (via a trap instruction, e.g. `syscall`
   on x86-64)
3. Kernel performs the I/O
4. CPU switches back to user mode
5. Result returned to user program

ASCII diagram:
```
┌─────────────────┐      knock       ┌─────────────────┐
│  User Program   │ ─────────────▶  │     Kernel      │
│   (user space)  │ ◀─────────────  │   (kernel)      │
└─────────────────┘                  └─────────────────┘
```

---

## What is a kernel buffer?

A kernel buffer is memory the kernel uses as an intermediary between fast CPU memory
and slower devices. For file I/O specifically, this is the **page cache**: a kernel-
managed pool of physical pages holding recently read or written file data. It:
- Caches frequently used data, so a second read of the same file data can be served
  from RAM instead of hitting the disk again
- Batches many small writes into fewer, larger writes (write-back: dirty pages sit in
  memory and are flushed to disk periodically or under memory pressure, rather than
  synchronously on every `write()` call)
- Prefetches data that may be needed (sequential-access detection triggers readahead)
- Reduces the number of device-level operations, which matters enormously for
  spinning disks (seek-dominated) and still matters, less dramatically, for SSDs/NVMe

This is "buffered I/O" — the default mode for `read()`/`write()`. The opposite is
**direct I/O** (`O_DIRECT`), which bypasses the page cache entirely and transfers
straight between the device and a user buffer. It trades away caching/readahead for
predictable latency and avoiding double-buffering — used by systems (databases,
some network tools) that implement their own, more informed caching/buffering policy
and don't want the kernel's generic one duplicating that work.

---

## Copies in typical file→network paths

Traditional (buffered, non-zero-copy) file-to-network transfer — e.g. a naive
`read()` + `send()` loop — involves multiple copies *and* multiple mode switches:
1. Disk → Kernel buffer / page cache (COPY 1, via DMA from the device)
2. Kernel buffer → User buffer (COPY 2, the `read()` syscall itself — a mode switch)
3. User buffer → Kernel socket buffer (COPY 3, the `send()` syscall — another mode
   switch)
4. Kernel socket buffer → NIC (COPY 4, via DMA out to the network)

So a "simple" file-to-network transfer is really 4 copies and (at minimum) 2 mode
switches, most of which are pure overhead: the data never actually needs to be
visible to or touched by user-space code, it just needs to move from disk to NIC.
Multiple copies waste CPU time and memory bandwidth, and on a busy server doing this
at scale (e.g. serving static files), that overhead adds up to a meaningful chunk of
total CPU time spent on memcpy rather than useful work.

---

## Zero-copy

Zero-copy refers to techniques that reduce or eliminate these intermediate copies,
allowing data to move from disk to network (or similar) with fewer copies and less
CPU involvement.

Goal: reduce copies (often down to a single DMA transfer on each end) so the NIC or
device can pull data directly from memory, without the CPU ever touching the actual
payload bytes.

Common zero-copy approaches:

1. **`sendfile()`** — file to network (Linux example)
   - Avoids copying file pages into a user-space buffer: the kernel copies directly
     from the page cache to the socket buffer (or, on hardware that supports it,
     hands the NIC scatter-gather pointers straight into the page cache — no copy at
     all).
   - Example usage (Linux):
   ```c
   // ssize_t sendfile(int out_fd, int in_fd, off_t *offset, size_t count);
   ssize_t sent = sendfile(socket_fd, file_fd, &offset, count);
   ```
   Data path effectively: Disk → kernel page cache → NIC (bypassing the user-space
   buffer copy entirely, and collapsing 2 syscalls into 1).

2. **`splice()` / `vmsplice()`** — a more general Linux primitive that moves data
   between two file descriptors (or between a pipe and user memory, for `vmsplice`)
   via the kernel's internal buffer representation, without a user-space copy.
   `sendfile()` is essentially a specialized case of what `splice()` does generally —
   `splice` works fd-to-fd for arbitrary pairs (e.g. socket-to-socket), not just
   file-to-socket.

3. **`MSG_ZEROCOPY`** (Linux, `send()`/`sendmsg()` flag) — for the network-send side
   when the source data is already in user memory (not coming from a file): instead
   of copying the user buffer into the kernel socket buffer, the kernel pins the
   user pages and has the NIC DMA directly from them, notifying the application via
   an error-queue completion once it's safe to reuse/free the buffer. Most useful for
   large sends, since pinning pages and the completion round-trip have their own
   fixed overhead that only pays off above a certain size.

4. **DMA (Direct Memory Access)**
   - The underlying hardware mechanism the above techniques rely on: the device
     (e.g. NIC, disk controller) reads/writes memory directly without continuous CPU
     intervention.
   - The CPU sets up the transfer (source, destination, length) and the device
     performs the actual memory movement itself, freeing CPU cycles for other work
     while the transfer is in flight. Every "zero-copy" technique above is ultimately
     just different ways of arranging for DMA to happen instead of a CPU-driven
     `memcpy`.

Before zero-copy:
```
Disk -> Kernel Buffer -> User Buffer -> Network Card
  read     copy           copy           send
```

After zero-copy (idealized):
```
Disk  ━━━━━━━━━━━━━━━▶  Network (via DMA)
```

---

## io_uring

`io_uring` (Linux, since kernel 5.1) is a completion-based async I/O interface built
around two ring buffers shared between user space and the kernel via `mmap`'d memory:

- **Submission Queue (SQ)** — the application writes Submission Queue Entries (SQEs)
  describing operations it wants performed (read, write, send, recv, accept, and
  more), then tells the kernel to process them.
- **Completion Queue (CQ)** — the kernel writes Completion Queue Entries (CQEs) back
  as operations finish, which the application reads at its own pace.

Because both rings live in shared memory, an application can queue up many
operations and reap many results with **zero or near-zero syscalls per operation** —
a stark contrast to the traditional model where every `read()`/`write()`/`send()` is
its own syscall (and, per the syscall section above, its own ~1000–2000-cycle mode
switch). Submitting a batch of 100 operations can cost a single `io_uring_enter()`
call instead of 100 separate syscalls.

Notable features:
- **Batching** — many SQEs submitted and many CQEs reaped in one kernel entry.
- **SQPOLL** — the kernel can spin up a dedicated polling thread that continuously
  watches the SQ ring for new entries, so the application doesn't even need to call
  `io_uring_enter()` to submit — it just writes SQEs and the kernel thread picks them
  up. Trades a CPU core dedicated to polling for eliminating submission syscalls
  entirely; worthwhile at very high operation rates, wasteful at low ones (which is
  why implementations often auto-enable it only past a rate threshold).
  Registered/fixed file descriptors and buffers let the kernel skip repeated
  fd-lookup and memory-pinning work on every operation.
- **Unifies readiness and completion models** — unlike `epoll` (readiness: "go do the
  syscall yourself now"), `io_uring` is completion-based like the async I/O described
  above: you describe the operation once, the kernel performs it, and you're told
  when it's done.

Conceptually, `io_uring` is what happens when you push the "reduce syscalls, reduce
copies, let the kernel/device do the work" theme running through this whole document
as far as it currently goes on Linux: fewer mode switches per operation than
`epoll`-based event loops, and a natural fit for zero-copy sends (`MSG_ZEROCOPY`
composes with `io_uring`) on top.

---

## What is a buffer?

Zoom out from kernel-specific buffers for a moment: a **buffer** is just a chunk of
memory used to temporarily hold data while it moves between two things that don't
produce/consume it at the same rate or in the same shape. A network card can deliver
a packet faster than your program can process it; your program can generate log
lines faster than the disk can absorb them. A buffer sits in between and smooths
that mismatch out, the same way a bucket under a slow drip lets you empty it on your
own schedule instead of needing to catch every drop by hand.

Some common buffer shapes:
- **Flat/linear buffer** — a plain array (`char buf[4096]`). Simple, but once it's
  full you either grow it, block, or drop data.
- **Double buffer** — two buffers, swapped back and forth: one is being filled while
  the other is being drained (e.g. by a display refresh, or a network send). Avoids
  the producer and consumer ever fighting over the *same* memory at the same time,
  at the cost of using twice the memory.
- **Ring buffer (circular buffer)** — a fixed-size buffer where the "end" wraps back
  around to the "start," tracked with a read index and a write index. Extremely
  common in high-performance I/O (it's literally what `io_uring`'s SQ/CQ are) because
  it reuses the same fixed memory region forever — no allocation, no copying data to
  "make room," just moving two indices.

```
Ring buffer (capacity 8), 3 items currently held:

index:   0    1    2    3    4    5    6    7
        [ ]  [ ]  [ ]  [D]  [E]  [F]  [ ]  [ ]
                    ▲              ▲
                  read_idx       write_idx
```

The recurring cost a buffer is trying to dodge is **allocation**: asking the
general-purpose memory allocator (`malloc`/`new`) for memory is itself surprisingly
expensive relative to just using memory you already have — bookkeeping, possibly a
syscall (`brk`/`mmap`) if the allocator needs more memory from the OS, and (in a
multi-threaded program) potential lock contention inside the allocator itself. A
program that allocates and frees a buffer per packet, per request, or per connection
is paying that cost over and over on its hottest path. That's the exact problem
**buffer pools** exist to solve.

---

## Buffer pools

A **buffer pool** (also called object pooling, when applied to buffers specifically)
pre-allocates a set of fixed-size buffers once, up front, and then hands them out
and takes them back as needed — instead of calling `malloc`/`free` (or `new`/
`delete`) for every single use. The lifecycle looks like:

1. **Warm-up**: allocate N buffers of size S once, at startup, and put them all in
   a pool (often literally a queue).
2. **Acquire**: a thread that needs a buffer takes one out of the pool instead of
   allocating a new one.
3. **Use**: the thread fills/reads the buffer, does its work.
4. **Release**: instead of freeing the memory, the thread hands the buffer *back* to
   the pool so someone else can reuse it.

```
        ┌───────────────────────────────┐
        │      Buffer Pool (queue)      │
        │  [buf] [buf] [buf] [buf] [buf] │
        └───────────────────────────────┘
             │  acquire()      ▲ release()
             ▼                 │
        ┌─────────┐      ┌─────────┐
        │ Thread A│      │ Thread B│
        │ (using  │      │ (done,  │
        │  a buf) │      │ gives it│
        │         │      │  back)  │
        └─────────┘      └─────────┘
```

Why this matters in practice:
- **No allocator calls on the hot path** — acquiring/releasing a pooled buffer is
  just moving a pointer in and out of a queue, not asking the OS or the general
  allocator for memory.
- **Predictable memory use** — the pool's total size is bounded and known up front,
  instead of growing unpredictably under load.
- **Cache-friendlier** — the same physical memory gets reused over and over, so it's
  more likely to already be warm in CPU cache than freshly-`malloc`'d memory would be.
- **Avoids fragmentation** — repeatedly allocating and freeing variable-sized chunks
  can fragment the heap over time; fixed-size pooled buffers sidestep that entirely.

Variations worth knowing:
- **Thread-local pools** — instead of one pool shared by every thread (which needs
  locking to stay safe — see Mutex below), each thread gets its own private pool.
  Acquire/release become pure thread-local operations with *no* synchronization
  needed at all, at the cost of some memory being "stuck" in whichever thread's pool
  it lives in rather than shared globally. This is the fastest option when
  work is naturally partitioned per-thread (e.g. each thread owns a slice of ports
  to scan and needs its own packet buffers).
- **Slab allocation** — a specific pooling strategy where one large contiguous block
  ("the slab") is carved up into many fixed-size buffer slots up front (tracked with
  something as simple as a start pointer, an end pointer, and a cursor), rather than
  the pool being a collection of individually-allocated buffers. One big allocation
  instead of thousands of small ones.
- **Over-allocation tuning** — sizing a pool for the *average* load means it runs out
  under a burst; sizing it for the *peak* load means most of it sits idle most of the
  time. Real systems often size the pool as a tunable multiple of the expected
  concurrent need (e.g. "1.3× the average number of buffers in flight") so it has
  headroom to absorb bursts without either starving under load or wasting large
  amounts of idle memory.

---

## Mutex (mutual exclusion)

Once more than one thread touches the *same* piece of memory — a shared buffer pool,
a shared counter, a shared queue — you get a **race condition**: the outcome depends
on the unpredictable order in which the CPU happens to interleave the threads'
instructions. Two threads incrementing the same counter can genuinely lose an
increment, because "increment" isn't atomic — it's really *read*, *add one*, *write
back*, and if both threads read the same starting value before either writes back,
one increment vanishes.

A **mutex** (mutual exclusion lock) is the classic tool for preventing this: it's a
lock that only one thread can be holding at a time. Code that touches shared data is
wrapped in `lock()`/`unlock()` calls (a "critical section"); if a thread calls
`lock()` while another thread already holds it, the calling thread blocks until the
lock is released.

```cpp
std::mutex m;
int shared_counter = 0;

void increment() {
    m.lock();
    shared_counter++;   // safe: only one thread can be here at a time
    m.unlock();
}
```

The trade-off is exactly what the name implies — mutual *exclusion* means threads
take turns instead of running in parallel through that section, so a mutex around a
hot, frequently-touched piece of shared state becomes a serialization point: a place
where your otherwise-parallel program is forced back down to one thread at a time.
Under heavy **contention** (many threads trying to acquire the same lock at once),
most of them end up waiting rather than doing useful work, and the OS-level
mechanics of blocking/waking a thread (a context switch) add their own overhead on
top. This is the exact motivation for lock-free structures like the concurrent queue
below: on a hot path shared across many threads, a mutex can become the bottleneck
that erases the benefit of having multiple threads in the first place.

(Related, lighter-weight primitives worth knowing by name: a **spinlock** busy-waits
instead of sleeping while blocked — cheaper for very short critical sections, wasteful
for long ones; **RAII lock guards** like `std::lock_guard`/`std::unique_lock` acquire
the mutex in their constructor and release it in their destructor, so the lock can't
accidentally be left held if an exception or an early `return` skips past a manual
`unlock()` call.)

---

## Concurrent queues (and lock-free structures)

A **concurrent queue** is a queue designed to be safely pushed to and popped from by
multiple threads at once. The naive way to build one is "a regular queue plus a
mutex around every push/pop" — correct, but exactly the contention bottleneck
described above if many threads hit it constantly (e.g. every worker thread
acquiring/releasing pooled buffers through one shared queue, many times a second).

**Lock-free** concurrent queues take a different approach: instead of a mutex
serializing access, they rely on **atomic CPU instructions** — most importantly
**compare-and-swap (CAS)** — to update shared state safely without ever blocking a
thread. The pattern looks roughly like: "read the current value, compute the new
value, then atomically write it back *only if* nothing else changed it in the
meantime; if something did change it, retry." No thread ever waits for another one
to finish and release something — at worst, a thread retries its own attempt a few
times.

```cpp
// simplified idea of a lock-free increment, using CAS instead of a mutex
int old_val, new_val;
do {
    old_val = shared_counter.load();
    new_val = old_val + 1;
} while (!shared_counter.compare_exchange_weak(old_val, new_val));
```

This trades "threads block and wait" for "threads retry a cheap CPU instruction,"
which scales far better under high contention, but is genuinely harder to implement
correctly than a mutex-protected structure (getting memory ordering and the
ABA problem — where a value changes away and back before a CAS notices — wrong is a
classic source of subtle concurrency bugs). In practice, most codebases reach for a
well-tested existing implementation (e.g. `moodycamel::ConcurrentQueue`, a popular
C++ lock-free MPMC — multi-producer, multi-consumer — queue) rather than
hand-rolling one.

A few concepts that come up specifically around high-throughput concurrent queues:

- **MPMC vs SPSC** — Multi-Producer-Multi-Consumer queues (any thread can push, any
  thread can pop) are the general case and the hardest to make fast; Single-Producer-
  Single-Consumer queues (exactly one pusher, exactly one popper) can use much
  simpler and faster algorithms since there's no producer-vs-producer or
  consumer-vs-consumer race to resolve, only producer-vs-consumer.
- **Blocking vs non-blocking variants** — a plain concurrent queue's `pop()` returns
  immediately (empty or not); a *blocking* concurrent queue's `pop()` instead waits
  (efficiently, typically via a condition variable, not by spinning) until an item is
  available, which is often what a worker thread pulling in work items actually
  wants instead of manually polling an empty queue in a loop.
- **Bulk-dequeue batching** — popping items one at a time still pays a small
  per-call overhead (synchronization, cache-line traffic between cores) on every
  single call. A bulk-dequeue call that grabs, say, up to 64 items in one call
  amortizes that overhead across the whole batch instead of paying it 64 times —
  directly analogous to why `io_uring` batches syscalls: fewer, larger operations
  beat many small ones whenever there's meaningful fixed cost per operation.
- **False sharing** — a subtle performance trap where two threads modify *different*
  variables that happen to sit on the *same CPU cache line* (typically 64 bytes).
  Even though there's no actual data race, the CPU cache-coherency protocol has to
  bounce that cache line back and forth between cores on every write, as if they
  really were fighting over the same data. High-performance concurrent structures
  often pad/align per-thread data to its own cache line specifically to avoid this.

Putting it together: a **thread-local buffer pool backed by a lock-free concurrent
queue** — the pattern this primer is building toward — gets the best of both
sections above. Each thread mostly acquires/releases its own buffers with zero
synchronization at all (thread-local), and on the occasions where work does need to
cross threads (a buffer produced by one thread consumed by another), the hand-off
happens through a lock-free queue instead of a mutex, so even the cross-thread path
avoids blocking. Bulk-dequeue support lets a thread grab a whole batch of buffers in
one call rather than one at a time, and cache-line-aware layout avoids false sharing
between threads hammering on adjacent pool state.

---

## Summary / When to use what

- Use **blocking I/O** for simple programs or when latency and concurrency are not a
  concern — it's the easiest model to reason about and debug.
- Use **non-blocking + `epoll`-based event loops** in servers or programs that must
  handle many concurrent connections efficiently on commodity kernels/hardware, where
  each connection does modest amounts of I/O and the readiness model's overhead is
  fine.
- Use **`io_uring`** when syscall overhead itself is the bottleneck — very high
  packet/request rates, or workloads issuing large numbers of small I/O operations
  (a high-throughput packet scanner or storage engine, for instance), where
  batching submissions/completions and optionally offloading submission to a
  polling kernel thread (SQPOLL) meaningfully cuts CPU spent on mode switches.
- Use **`mmap`** when you want to treat file data like memory and avoid explicit
  read/write calls — especially for large files accessed sparsely/randomly, or data
  shared read-only across many processes.
- Use **`sendfile`/`splice`/`MSG_ZEROCOPY`/DMA-based techniques** when transferring
  large amounts of data to a socket (or between fds) and you want to minimize copies
  and CPU overhead — most valuable above a certain transfer size, where the fixed
  setup cost of the zero-copy path is dwarfed by the copies it avoids.
- Use a **buffer pool** (ideally thread-local, ideally slab-allocated) instead of
  `malloc`/`free`-per-item whenever the same size/shape of buffer is acquired and
  released at high frequency — packet buffers, request buffers, connection buffers.
- Reach for a **mutex** by default when sharing state between threads — it's the
  simplest correct tool. Reach for a **lock-free concurrent queue** instead
  specifically when profiling shows that mutex to be a real contention bottleneck
  under many threads, and prefer an existing, well-tested implementation over
  hand-rolling one.
