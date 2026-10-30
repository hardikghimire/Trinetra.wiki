# Shiv: io_uring API Reference

This document is a precise, implementation-grounded reference for every `io_uring` call Project
Shiva's C++ raw-socket engine actually uses, organized in two halves. Section 1 is a complete,
standalone explanation of `io_uring` itself — the kernel mechanism, the memory layout, the
syscalls, and every architectural concept the codebase relies on — written from the inside out, so
that nothing in Section 2 depends on outside knowledge. Section 2 goes function by function through
every `liburing` call actually used in this codebase, explains the kernel behavior behind each one
precisely, and then shows exactly how and where this program applies it, verified against the real
call sites. Section 3 walks through the true serial execution order — the "outer frame" — exactly
as the program runs it, start to finish. Sections 4 through 7 add a worked example, an FAQ,
kernel-version notes, and a summary table.

---

## Table of Contents

1. **[io_uring, from the core outward](#1-io_uring-from-the-core-outward)**
   - [1.1 The problem io_uring exists to solve](#1-io_uring-from-the-core-outward)
   - [1.2 The foundational idea: two ring buffers in shared memory](#1-io_uring-from-the-core-outward)
   - [1.3 What actually gets written into these rings](#1-io_uring-from-the-core-outward)
   - [1.4 The syscalls: how the kernel is actually told to do anything](#1-io_uring-from-the-core-outward)
   - [1.5 Submission mechanics, precisely](#1-io_uring-from-the-core-outward)
   - [1.6 Completion mechanics, precisely](#1-io_uring-from-the-core-outward)
   - [1.7 SQPOLL: moving the submission syscall into the kernel itself](#1-io_uring-from-the-core-outward)
   - [1.8 IOPOLL — the completion-side counterpart](#1-io_uring-from-the-core-outward)
   - [1.9 Registered (fixed) files and why they matter](#1-io_uring-from-the-core-outward)
   - [1.10 Cancellation semantics](#1-io_uring-from-the-core-outward)
   - [1.11 Cross-ring signaling with IORING_OP_MSG_RING](#1-io_uring-from-the-core-outward)
   - [1.12 Linked operations and multishot](#1-io_uring-from-the-core-outward)
   - [1.13 liburing's role: a thin, faithful wrapper](#1-io_uring-from-the-core-outward)
   - [1.14 Why this specific program needed io_uring at all](#1-io_uring-from-the-core-outward)
   - [1.15 Memory ordering: why shared-memory rings don't corrupt themselves](#1-io_uring-from-the-core-outward)
   - [1.16 Ring sizing: depth, power-of-two rounding, and what "full" means](#1-io_uring-from-the-core-outward)
   - [1.17 The ring layout, drawn out](#1-io_uring-from-the-core-outward)
   - [1.18 Syscall-count comparison: what io_uring actually saves](#1-io_uring-from-the-core-outward)
   - [1.19 Common pitfalls this codebase's design specifically avoids](#1-io_uring-from-the-core-outward)
   - [1.20 Glossary](#1-io_uring-from-the-core-outward)
2. **[Function-by-function reference](#2-function-by-function-reference)**
   - [2.1 Ring lifecycle — creation & teardown](#2-function-by-function-reference)
   - [2.2 Submission-queue-entry acquisition & operation preparation](#2-function-by-function-reference)
   - [2.3 Attaching metadata & flags to a submission](#2-function-by-function-reference)
   - [2.4 Submitting queued operations](#2-function-by-function-reference)
   - [2.5 Retrieving completions](#2-function-by-function-reference)
   - [2.6 Registration & queue introspection](#2-function-by-function-reference)
3. **[Execution order: the outer frame](#3-execution-order-the-outer-frame)**
   - [3.1 Stage 1 — Ring creation](#3-execution-order-the-outer-frame)
   - [3.2 Stage 2 — Arming the receive ring](#3-execution-order-the-outer-frame)
   - [3.3 Stage 3 — Send loop](#3-execution-order-the-outer-frame)
   - [3.4 Stage 4 — Receive loop](#3-execution-order-the-outer-frame)
   - [3.5 Stage 5 — Shutdown](#3-execution-order-the-outer-frame)
   - [3.6 Secondary frame notes](#3-execution-order-the-outer-frame)
4. **[Worked example: one packet's complete round trip](#4-worked-example-one-packets-complete-round-trip)**
5. **[Frequently asked questions](#5-frequently-asked-questions)**
6. **[Kernel-version dependencies and graceful degradation](#6-kernel-version-dependencies-and-graceful-degradation)**
7. **[Summary reference table](#7-summary-reference-table)**

---

## 1. io_uring, from the core outward

### 1.1 The problem io_uring exists to solve

Every I/O operation a Linux program performs — reading a file, writing a socket, accepting a connection — eventually has to ask the kernel to do something on the program's behalf, because only the kernel has direct control over hardware, network stacks, and the page cache. The way a program "asks the kernel to do something" is a syscall: a deliberate, expensive transition from user mode to kernel mode. The CPU has to save the user-mode register state, switch page tables (or at least switch privilege context), execute kernel code, and then switch back. This round trip costs real, measurable time — typically hundreds of nanoseconds to a few microseconds depending on CPU, kernel version, and mitigations for speculative-execution vulnerabilities (which made syscalls noticeably more expensive on many kernels). It is small compared to a single operation, but it is not small compared to millions of operations.

Before io_uring, Linux offered three broad models for doing I/O, and each has a real limitation that matters at the scale a scanner like this operates at:

- **Blocking syscalls** — call `send()`, the thread stops running until the kernel has copied the data into the socket's send buffer or the operation otherwise completes. Simple to reason about, but it means one syscall per operation, and the calling thread can do nothing else meanwhile — to get concurrency you need more threads, and threads are not free (stack memory, scheduler overhead, context-switch cost when the kernel moves between them).

- **Readiness-based multiplexing (`select`, `poll`, `epoll`)** — a single syscall can watch many file descriptors at once and tell you which ones are "ready" for reading or writing without blocking. This solved the "one thread per connection" problem, but it did not solve the "one syscall per operation" problem — it just moved it. You still make one syscall to find out an fd is readable, and then a *separate* syscall to actually read from it. For a scanner submitting and reading back tens of thousands of individual packets, that is still two-plus syscalls per packet at minimum, often more once you count re-arming the watch list.

- **POSIX AIO / Linux native AIO (`io_submit`)** — an earlier attempt at true asynchronous I/O with in-kernel queuing, but it came with severe practical restrictions — it only reliably worked for O_DIRECT file I/O in most kernel versions, had inconsistent behavior for buffered I/O and sockets, and its interface, while technically "one call submits many operations," still required a syscall to check for completions. It never became a general-purpose async I/O layer for network sockets.

io_uring, introduced in Linux 5.1 (2019) by Jens Axboe, was designed specifically to remove the *per-operation* syscall cost, not just batch it. Its answer: stop treating "describe an operation" and "learn its result" as things that inherently require a kernel round trip. Instead, let the application and the kernel communicate through memory both of them can already see, and reserve the syscall only for the one thing that genuinely needs kernel involvement — actually starting execution of newly-described operations, and (optionally) blocking until some are done.

### 1.2 The foundational idea: two ring buffers in shared memory

At its core, io_uring is two circular buffers (ring buffers) that live in memory mapped into both the kernel's address space and the calling process's address space simultaneously, via `mmap`. Because both sides can see the same physical memory, writing into one of these buffers from userspace is *instantly visible* to the kernel (and vice versa) with no syscall required to transmit that data — the "communication" already happened the moment the memory was written, the syscall is only needed to say "go act on what I just wrote" or "let me know when you've written something."

The two rings:

**The Submission Queue (SQ)** — this is where the *application* writes descriptions of operations it wants performed, and where the *kernel* reads them. The application is the producer for this ring; the kernel is the consumer.

**The Completion Queue (CQ)** — this is where the *kernel* writes the results of operations it has finished, and where the *application* reads them. The kernel is the producer for this ring; the application is the consumer.

Each ring is a fixed-size circular array with a head index and a tail index, following the classic single-producer/single-consumer ring-buffer discipline: the producer only ever writes at the tail and then advances the tail; the consumer only ever reads at the head and then advances the head; the ring is empty when head equals tail, and full when advancing the tail would make it equal the head again (which is why depths must be sized generously — a ring that's too small becomes a bottleneck, and this is exactly why this codebase rounds every requested ring depth up to a power of two and clamps it to a sensible minimum before creating a ring).

Critically, advancing these head/tail indices is itself just a memory write to a shared integer — no syscall. This is what makes `io_uring_get_sqe`, `io_uring_peek_cqe`, and `io_uring_cqe_seen` able to do real, meaningful ring-buffer work with zero kernel involvement, as detailed in Part 2.

### 1.3 What actually gets written into these rings

**The Submission Queue Entry (SQE)** is a fixed-size structure (64 bytes on all current kernels) describing exactly one operation. Its fields, at the level that matters for understanding this codebase, include:

- `opcode` — which operation this is: `IORING_OP_SENDMSG`, `IORING_OP_RECVMSG`, `IORING_OP_ASYNC_CANCEL`, `IORING_OP_MSG_RING`, and dozens more (reads, writes, accepts, connects, opens, closes, timeouts, splices, and so on — io_uring has grown to cover the vast majority of the general syscall surface, not just file/socket I/O).
- `fd` — the file descriptor the operation applies to, *or*, if `IOSQE_FIXED_FILE` is set in `flags`, an index into a table of pre-registered file descriptors rather than a raw fd (see 1.9).
- `addr` / `len` / `off` — opcode-specific arguments; for `sendmsg`/`recvmsg` these point at a `struct msghdr`.
- `user_data` — an opaque 64-bit value (or, via a union, a raw pointer) the *application* sets and the kernel does not interpret at all. Its entire purpose is correlation: because completions do not arrive in the same order operations were submitted (a slow DNS-adjacent socket op might finish after ten faster ones submitted after it), the only way to know which operation a given completion belongs to is this tag traveling with it round-trip. Every tagging scheme in this codebase — buffer pointers on sends, slot indices and type-flag bits on receives — exists purely because of this one design fact.
- `flags` — per-operation behavior bits: `IOSQE_FIXED_FILE` (fd is a registered-file index), `IOSQE_IO_LINK` (chain this operation to the next one so it only starts once the previous one in the chain completes — not used in this codebase, but foundational to understanding what `flags` is *for*), and others.

**The Completion Queue Entry (CQE)** is smaller and simpler:

- `user_data` — the exact same opaque value that was written into the originating SQE, copied through untouched. This is the correlation mechanism from the other end.
- `res` — the result: for most operations this mirrors what the equivalent blocking syscall would have returned — a non-negative byte count on success, or, following the same negative-errno convention the whole io_uring interface uses, a negative errno value on failure (`-ETIMEDOUT`, `-ECONNREFUSED`, `-EAGAIN`, and so on — the exact same numeric space normal syscalls use, just returned as a value instead of set into the global `errno`).
- `flags` — completion-side flags, used by some advanced features (buffer selection, multishot continuation) not exercised by this codebase.

### 1.4 The syscalls: how the kernel is actually told to do anything

Even though most of the day-to-day work is memory reads/writes with no syscall, three syscalls sit underneath every io_uring instance, and understanding what each one does — and does *not* do — is what makes the difference between "io_uring is just a batching trick" and actually understanding why it's fast.

**`io_uring_setup(entries, params)`** — creates a brand-new io_uring instance. The kernel allocates the SQ ring, the CQ ring, and the SQE array, sizes them (rounded to the nearest power of two, capped by kernel limits), applies whatever setup flags were requested in the `io_uring_params` struct (SQPOLL, IOPOLL, ATTACH_WQ, custom CQ size, and others), and returns a file descriptor representing the ring. That returned fd is then `mmap`'d by the caller to actually get pointers into the shared ring memory — `io_uring_setup` itself doesn't map anything, it just creates the kernel-side object and hands back the means to map it. This single syscall is the entire cost of "creating a ring"; it happens once per ring, not once per operation. `liburing`'s `io_uring_queue_init` and `io_uring_queue_init_params` are wrappers that perform both the `io_uring_setup` syscall *and* the subsequent `mmap` calls in one convenient step.

**`io_uring_enter(fd, to_submit, min_complete, flags, ...)`** — this is the syscall that actually does work, and it is deliberately designed to do as much work as possible per invocation. Its parameters:

  - `to_submit`: how many new SQEs (counting from where the kernel last stopped) the application wants the kernel to start processing right now.
  - `min_complete`: how many completions the application wants to wait for before this call returns, if the `IORING_ENTER_GETEVENTS` flag is also set. This can be zero (don't wait at all, just submit and return), one, or many.
  - `flags`: behavior modifiers, most importantly `IORING_ENTER_GETEVENTS` (actually wait for `min_complete` completions rather than just submitting) and internal flags used for SQPOLL wakeups.

  A single `io_uring_enter` call can therefore submit an entire batch of freshly-prepared SQEs *and* block waiting for a batch of completions, in one kernel transition. This is the mechanical reason io_uring's syscall count doesn't scale 1:1 with the number of I/O operations: the number of `io_uring_enter` calls scales with how often the application chooses to *check in* with the kernel, which the application controls, not with how many packets it's sending or receiving. Every `submit`/`wait_cqe`/`submit_and_wait_*` liburing helper described in Part 2 is, underneath, a specific parameterization of this one syscall.

**`io_uring_register(fd, opcode, arg, nr_args)`** — a separate, lower-frequency syscall for *registering* long-lived resources with a ring so that later operations can reference them cheaply: `IORING_REGISTER_FILES` (pre-resolve a set of file descriptors — see 1.9), `IORING_REGISTER_BUFFERS` (pre-pin a set of memory buffers for zero-copy-eligible I/O — not used in this codebase, but part of the same family), and several others added over time. Registration is a one-time (or rarely-repeated) setup cost, amortized over every subsequent operation that references the registered resource, which is exactly why this codebase registers its sockets once at startup rather than treating registration as per-operation.

### 1.5 Submission mechanics, precisely

Putting these pieces together, submitting one operation from userspace looks like this, at the level of what's actually touching memory versus what's actually a syscall:

1. The application computes the next free slot in the locally-mapped SQE array (this is what `io_uring_get_sqe` does) — pure memory arithmetic, comparing the ring's tail against its head, both of which are shared-memory integers the application can read directly. No syscall.
2. The application writes the operation's fields — opcode, fd/fixed-index, buffer pointers, length, and so on — directly into that SQE slot in shared memory (this is what every `io_uring_prep_*` call does). No syscall.
3. The application writes the `user_data` tag into that same SQE (`io_uring_sqe_set_data`/`_data64`) and any behavior flags (`io_uring_sqe_set_flags`). Still no syscall — still just filling in a memory-mapped struct.
4. Steps 1–3 can repeat many times, filling in many SQEs, all still without touching the kernel.
5. Only when the application is ready does it call `io_uring_enter` (wrapped by `io_uring_submit` or one of the `submit_and_wait_*` variants) — at this point, and only at this point, does a syscall actually occur, and it can cover every SQE prepared since the last submission in one shot.
6. Once the kernel is told about the new tail position, it begins executing those operations — for most opcodes this happens asynchronously in kernel worker context, not synchronously inside the `io_uring_enter` call itself, so the syscall returning does not mean the operations are done, only that the kernel has acknowledged and started them.

This is precisely why this codebase's send loop (Part 3, Stage 3) calls `io_uring_get_sqe`/`prep_sendmsg`/`set_flags`/`set_data` in a tight loop for an entire batch of packets *before* calling `io_uring_submit` once at the end — every packet in that batch costs zero syscalls to describe, and the batch as a whole costs exactly one syscall to launch.

### 1.6 Completion mechanics, precisely

The completion side mirrors the submission side, but with kernel and application roles reversed:

1. When an operation finishes (a send actually gets copied to the socket buffer, a receive actually gets data, a cancel actually finds and kills its target), the kernel writes a CQE — `user_data` and `res` — into the next free slot of the CQ ring, and advances the CQ ring's tail. This happens from kernel context, independent of whatever the application thread happens to be doing at that moment.
2. The application, whenever it chooses to check, reads the CQ ring's head and tail (both shared-memory integers, readable with no syscall) to see whether `tail != head`, i.e. whether anything is waiting to be consumed. This is exactly what `io_uring_peek_cqe` and `io_uring_peek_batch_cqe` do — pure memory reads, no syscall, immediate return either way.
3. If the application wants to *block* until something is available rather than just checking, that requires a syscall — `io_uring_enter` with `IORING_ENTER_GETEVENTS` set and `min_complete` ≥ 1 — because only the kernel can put a thread to sleep and wake it up again when a CQE lands; a pure userspace spin-loop checking the shared head/tail would work but would burn a full CPU core doing nothing but polling, which is a legitimate strategy in latency-obsessed contexts but not one this codebase chooses to use for its main receive loop (though the design of `IORING_SETUP_SQPOLL`, discussed next, is precisely that same "burn a core to avoid a syscall" trade-off, applied on the *submission* side instead of the completion side).
4. Once the application has read a CQE's contents, it must advance the CQ ring's head past that slot — this is what `io_uring_cqe_seen` (one at a time) and `io_uring_cq_advance` (many at once) do — before the kernel is permitted to reuse that ring slot for a future completion. Forgetting this step is a real bug class in io_uring code: the ring appears to "stop delivering" new completions once it wraps around into slots the application never marked as consumed.

### 1.7 SQPOLL: moving the submission syscall into the kernel itself

Everything in 1.5 still requires at least one syscall (`io_uring_enter`) per *batch* of submissions, even though it's not one per *operation*. `IORING_SETUP_SQPOLL` removes even that remaining syscall from the hot path, at the cost of dedicating a kernel thread to the job.

When a ring is created with `IORING_SETUP_SQPOLL`, the kernel spawns a dedicated kernel-side thread whose entire job is to continuously watch that ring's SQ tail pointer. The moment the application writes a new SQE and advances the tail — a plain memory write, exactly as described in 1.5 — the poller thread notices on its own, without being told, and begins processing the new entry. The application, in principle, never has to call `io_uring_enter` for submission purposes at all under SQPOLL; it can just write SQEs into shared memory and the kernel thread picks them up on its own polling cadence. (This codebase still calls `io_uring_submit` even under SQPOLL, as a way of prompting the kernel promptly rather than depending purely on poll timing, but the *requirement* to submit is relaxed by SQPOLL in a way it isn't for a plain ring.)

This trade is not free: a thread that's continuously polling is a thread that's continuously consuming CPU, even when there's nothing to do — which is why `sq_thread_idle` exists as a tunable (this codebase sets it to 50ms): after that many milliseconds with no new SQEs to process, the poller thread parks itself (stops actively spinning) rather than burning CPU forever, and the application's next `io_uring_enter` call will wake it back up if needed. The right way to think about SQPOLL is: it converts "N syscalls to submit N batches over time" into "roughly zero application-side submission syscalls, in exchange for a dedicated core-fraction spent polling" — a good trade when packet volume is high enough that the syscall savings outweigh the polling-thread cost, and a bad trade at low volume, which is exactly why this codebase only enables it once probe volume crosses a threshold (`--sqpoll-threshold`) rather than unconditionally.

`IORING_SETUP_ATTACH_WQ` is a refinement on top of SQPOLL specifically for programs, like this one, that create *more than one* ring: instead of every SQPOLL-enabled ring getting its own independent poller thread (multiplying the "dedicated core" cost by the number of rings), a second ring can be created with `ATTACH_WQ` pointing at the first ring's fd, telling the kernel "reuse the poller thread (and underlying async worker pool) you already created for that other ring, rather than spinning up a new one for me." This codebase's global send and receive rings attempt exactly this — one attaches to the other — specifically to avoid paying the SQPOLL cost twice for what is, from the operator's perspective, one logical "scan engine."

### 1.8 IOPOLL — the completion-side counterpart (mentioned for completeness)

Where SQPOLL removes the submission-side syscall by having the kernel poll for new work, `IORING_SETUP_IOPOLL` is a related concept for the completion side, primarily intended for O_DIRECT block-device I/O on hardware fast enough that even completion interrupts are a meaningful overhead — the application actively polls for completions rather than waiting on an interrupt-driven wakeup. This codebase does not use IOPOLL (it's a networking tool, not a storage benchmark, and IOPOLL's benefits are specific to block-device queue depths and NVMe-class hardware), but it's worth naming because it clarifies, by contrast, exactly what SQPOLL is and isn't: SQPOLL is about *submission*, IOPOLL is about *completion*, and they solve analogous problems on opposite sides of the ring pair.

### 1.9 Registered (fixed) files and why they matter

Every normal file descriptor an operation references has to be resolved by the kernel from an integer into an actual `struct file*` — the in-kernel object representing an open file/socket — by walking the calling process's file-descriptor table. That table walk is cheap for a single operation, but at tens of thousands of operations per second it adds up, and more importantly it involves reference-counting churn on the underlying `struct file` (taking and dropping a reference on every single operation), which under heavy concurrent use becomes real, measurable contention.

`io_uring_register_files` (via `IORING_REGISTER_FILES`) lets the application hand the kernel a fixed array of file descriptors *once*, up front. The kernel resolves each one to its `struct file*` immediately and holds that resolved reference for as long as the registration lasts — not per-operation. From then on, any SQE that sets `IOSQE_FIXED_FILE` and supplies a small integer *index* into that array (rather than the original fd number) skips the fd-table walk and reference-counting dance entirely; the kernel already has the resolved pointer sitting in the ring's own registration table and can use it directly. This is a genuine, measurable win specifically because it converts a per-operation cost (table walk + refcount churn) into a one-time setup cost (registration) — precisely the same category of trade-off io_uring's whole design philosophy is built around: move recurring costs out of the hot path wherever the underlying resource is actually long-lived, which sockets used for the duration of a scan certainly are.

This codebase registers exactly the sockets it opens once per scan run (TCP, TCP6, ICMP, ICMPv6) and uses the resulting fixed indices for the entire scan's worth of sends and receives — with a fallback to the raw-fd path if registration itself fails, since not every kernel/configuration guarantees it will succeed.

### 1.10 Cancellation semantics

Because operations submitted to io_uring are asynchronous by nature — an application has no direct way to "reach into" a still-in-flight kernel operation the way it might interrupt a blocking syscall with a signal — cancellation has to be its own explicit operation, submitted through the exact same SQ/CQ mechanism as everything else, rather than a special out-of-band control call. `IORING_OP_ASYNC_CANCEL` (prepared via `io_uring_prep_cancel64`) is itself just another SQE: it asks the kernel to find a *different*, currently in-flight operation — identified either by the exact `user_data` tag it was submitted with, or, with `IORING_ASYNC_CANCEL_ANY`, matching any in-flight operation regardless of tag — and terminate it if possible. The cancel request then completes with its own CQE, reporting how many operations were actually found and cancelled (it's entirely possible for a cancel to "miss" if the target operation already completed a moment earlier — this is a race the application has to tolerate, not an error condition to treat as fatal). This matters operationally whenever a ring is about to be torn down: any operation still in flight at teardown time is holding a reference to memory (buffers, `msghdr` structs) that the application is about to free, so cleanly cancelling everything outstanding first, and only calling `io_uring_queue_exit` after those cancellations have themselves completed, is what prevents a completion arriving into memory that no longer belongs to that operation.

### 1.11 Cross-ring signaling with `IORING_OP_MSG_RING`

Everything described so far assumes a single ring is used by a single logical consumer. But a multi-threaded program with more than one io_uring instance sometimes needs one ring's activity to wake up a thread that's blocked on a *different* ring — and the naive solution (a mutex-guarded flag plus a condition variable, or a self-pipe/eventfd trick where one thread writes a byte purely to wake another) reintroduces exactly the kind of extra synchronization primitive and syscall that io_uring's whole design is trying to eliminate.

`IORING_OP_MSG_RING` (prepared via `io_uring_prep_msg_ring`) solves this natively: it's an operation whose entire effect is to post a synthetic CQE — carrying a caller-chosen result value and `user_data` tag, but with no actual I/O behind it — directly onto a *different* ring's completion queue, identified by that other ring's fd. From the perspective of whatever thread is waiting on that target ring (via `wait_cqe`, `peek_cqe`, or any of the wait variants), this synthetic completion is indistinguishable in shape from a real I/O completion; it just shows up in the CQ ring like anything else, and the waiting thread's ordinary completion-processing loop picks it up without needing any special-case code path. This is precisely how this codebase's global receive-reader thread wakes an idle, per-target ring the moment a reply for that specific target arrives — a genuinely kernel-native cross-thread signal riding the same mechanism as every other completion in the program, rather than a bolted-on synchronization primitive.

### 1.12 Linked operations and multishot (named for context, not used directly here)

Two further io_uring concepts are worth naming, not because this codebase exercises them directly, but because understanding what they *are* sharpens what the features this codebase does use are *for*, by contrast.

- **Linked SQEs** (`IOSQE_IO_LINK`) — normally, every SQE in a submitted batch is independent and can complete in any order, racing against the others. Setting `IOSQE_IO_LINK` on an SQE tells the kernel "do not start the *next* SQE in submission order until this one has completed" — building a dependent chain out of otherwise-independent operations, entirely in-kernel, with no application-side coordination required between the steps. This codebase doesn't chain operations this way; every send and every receive slot is genuinely independent of every other, which is exactly why the program is free to batch them for parallel, unordered completion rather than needing a dependency chain.

- **Multishot operations** — certain opcodes (multishot accept, multishot receive on some kernel versions) can be armed *once* and then keep producing new CQEs for new events indefinitely, without the application needing to re-submit a fresh SQE after every single completion — the kernel keeps the operation "live" and simply keeps posting results. This codebase's receive path instead uses the classic re-arm pattern explicitly: each slot's `recvmsg` is a one-shot operation, consumed exactly once, and then explicitly re-submitted with a fresh `io_uring_get_sqe`/`prep_recvmsg`/`submit` sequence (Part 3, Stage 4) before it can produce another completion. This is a deliberate, more manual design than multishot receive would be, but it keeps the per-slot buffer-reuse and re-arming logic fully under the program's own control — which matters here because each slot's buffer is being actively managed against `PacketBufferPool`-style reuse and per-socket-type dispatch logic that a fully automatic multishot mode would make harder to reason about.

### 1.13 liburing's role: a thin, faithful wrapper

Every function covered in Part 2 is part of `liburing`, the userspace convenience library that sits directly on top of the raw ring-buffer protocol and the three syscalls described in 1.4. It is deliberately *not* a heavyweight abstraction: `io_uring_get_sqe` really is just "compute the next slot in the mapped SQE array and return a pointer to it"; `io_uring_prep_sendmsg` really is just "write the right opcode and arguments into that SQE"; `io_uring_submit` really is just "call `io_uring_enter` with the right `to_submit` count." Nothing in liburing hides extra behavior, buffering, or scheduling logic behind these calls — which is precisely why understanding the raw mechanism in 1.1 through 1.12 tells you, exactly and completely, what every liburing call in Part 2 actually does; there is no additional layer of "but liburing secretly also does X" to account for.

### 1.14 Why this specific program needed io_uring at all

A raw-packet scanner's fundamental I/O pattern is: construct a large number of small, independent packets; send them; and, separately and asynchronously, receive a large number of small, independent replies that may arrive in any order, mixed with irrelevant background network traffic. Every one of io_uring's design points maps directly onto that pattern: batched submission (1.5) matches "send a batch of constructed packets with one syscall instead of one per packet"; batched, poll-based completion draining (1.6) matches "harvest as many arrived replies as possible per wakeup instead of processing one reply per syscall"; `user_data` tagging (1.3) matches "figure out which buffer/port/socket-type a given reply belongs to without a separate lookup"; registered files (1.9) matches "this program's four raw sockets are opened once and used for the entire scan, so resolve them once too"; and SQPOLL (1.7), used conditionally at high probe volume, matches "once packet rate is high enough, even the batched submission syscall becomes worth eliminating." The rest of this document is about exactly how those general mechanisms get wired into this specific program.

### 1.15 Memory ordering: why shared-memory rings don't corrupt themselves under concurrency

A natural question once you know two independent execution contexts — the application thread and the kernel, potentially itself running operations across multiple CPU cores via kernel worker threads — are reading and writing the same memory without a mutex: what stops them from racing each other and reading garbage?

The answer is that the ring-buffer protocol is deliberately designed so that the *only* shared state that needs coordinating is a small number of head/tail index integers, and those are updated using memory barriers (acquire/release semantics) rather than a lock. Concretely: when the application writes an SQE's contents (opcode, fd, buffers, user_data) and only *then* advances the SQ tail, the tail update acts as a release barrier — it guarantees, on every CPU architecture Linux supports, that the kernel will never observe the *new* tail value without also being able to see the fully-written SQE contents that preceded it. The kernel's read of the tail is a matching acquire barrier. The same discipline applies in reverse on the CQ ring: the kernel writes a CQE's contents, then advances the CQ tail; the application's read of that tail is what guarantees it will see complete, non-torn CQE data once it observes the new tail value.

This is precisely why the ordering in Part 2 matters and isn't arbitrary: `io_uring_get_sqe` (compute the slot) always happens before the `prep_*` call that fills it in, which always happens before `set_data`/`set_flags`, which always happens before the tail-advancing effect of `io_uring_submit` — get this order wrong (e.g. advance the tail before finishing writing the SQE) and you introduce a genuine race the memory-barrier discipline can no longer protect against. liburing's helper functions enforce this ordering structurally: there is no `io_uring_submit`-equivalent call that doesn't sit downstream, in the call graph, of every `get_sqe`/`prep_*`/`set_data`/`set_flags` call it's flushing.

### 1.16 Ring sizing: depth, power-of-two rounding, and what "full" actually means

Every ring created in this codebase goes through the same depth-normalization step before creation — subtract one, smear the highest set bit rightward across all lower bits (`depth |= depth >> 1; depth |= depth >> 2; depth |= depth >> 4; depth |= depth >> 8; depth |= depth >> 16;`), then add one back. This is the standard bit-twiddling idiom for "round up to the next power of two," and it exists because the kernel represents ring positions as indices that are masked (via a bitwise AND against `size - 1`) rather than computed via a modulo/division operation against an arbitrary size — division is measurably slower than a bitmask on every CPU architecture that matters here, and at the volume of index-wrapping operations a busy ring performs, that difference is worth designing around. A non-power-of-two depth would either be silently rounded up by the kernel anyway (wasting the difference) or, on stricter code paths, rejected outright — doing the rounding explicitly in this codebase means the depth the program *thinks* it configured is the depth it actually gets, which matters for the buffer-sizing logic that's derived from it elsewhere (e.g. the global receive context's slot count is derived directly from the final, rounded ring depth).

"Full," precisely: an SQ ring of depth *N* can hold at most *N* outstanding, not-yet-consumed-by-the-kernel SQEs at once — not N-1, because unlike some simpler ring-buffer implementations, io_uring's rings don't reserve a sentinel empty slot to disambiguate full from empty; instead, the kernel tracks a strictly-monotonic tail counter and computes `tail - head` (allowing natural unsigned-integer wraparound) to determine occupancy, so head equal to tail unambiguously means empty regardless of how many times the counter has wrapped around the ring's physical size. This is why `io_uring_sq_ready` (2.6) — which computes exactly this `tail - head` difference — is a reliable backpressure signal: it reflects true outstanding count, not an approximation.

A ring's CQ side is deliberately sized larger than its SQ side by default (the kernel's default is twice the SQ depth, and `io_uring_queue_init_params` allows an even larger explicit override via `cq_entries` in `io_uring_params`) precisely because completions can, in bursty conditions, arrive faster than the application drains them — a CQ ring that filled up would have nowhere to put new completions and the kernel would have to either drop them (unacceptable — silent packet-reply loss) or stall the operations trying to complete (defeating the entire async model). This codebase does not override the default CQ sizing, relying on the kernel's built-in headroom, but understanding *why* that headroom exists explains why the batch-drain loop in Part 3, Stage 4 is allowed to lag behind arriving completions by up to 256 entries without risk of overflow under normal conditions.

### 1.17 The ring layout, drawn out

It helps to see the actual memory layout the two `mmap` calls behind `io_uring_queue_init`/`_params` produce, since every function in Part 2 is manipulating specific pieces of this picture:

```
                         Process address space
        +-----------------------------------------------------------+
        |                                                            |
        |   SQ ring region (mmap'd from the ring fd)                 |
        |   +----------------------------------------------------+   |
        |   |  head (kernel-writable, app-readable)               |   |
        |   |  tail (app-writable, kernel-readable)               |   |
        |   |  ring_mask, ring_entries, flags, dropped, ...       |   |
        |   |  array[ring_entries]  --- indices into the SQE array|   |
        |   +----------------------------------------------------+   |
        |                                                            |
        |   SQE array region (mmap'd separately, or combined         |
        |   depending on kernel version/IORING_SETUP_NO_MMAP)        |
        |   +----------------------------------------------------+   |
        |   |  sqe[0]: opcode, fd, addr, len, user_data, flags... |   |
        |   |  sqe[1]: ...                                        |   |
        |   |  ...                                                |   |
        |   |  sqe[ring_entries-1]                                |   |
        |   +----------------------------------------------------+   |
        |                                                            |
        |   CQ ring region (mmap'd from the ring fd)                 |
        |   +----------------------------------------------------+   |
        |   |  head (app-writable, kernel-readable)               |   |
        |   |  tail (kernel-writable, app-readable)               |   |
        |   |  ring_mask, ring_entries, overflow, flags, ...      |   |
        |   |  cqes[ring_entries]: user_data, res, flags          |   |
        |   +----------------------------------------------------+   |
        |                                                            |
        +-----------------------------------------------------------+
                                    ^
                                    |  same physical pages
                                    v
        +-----------------------------------------------------------+
        |                     Kernel address space                  |
        |            (the same ring structures, kernel-side view)   |
        +-----------------------------------------------------------+
```

The indirection in the SQ ring — an `array[]` of indices pointing into the separate SQE array, rather than the SQ ring directly holding full SQE structs — exists so that the application can prepare SQEs out of order or reuse SQE slots flexibly while still controlling the exact order the kernel processes them in via the array; `io_uring_get_sqe` hides this indirection completely, handing back a plain pointer into the SQE array and managing the index-array bookkeeping internally, which is why nothing in Part 2 ever has to reason about the array-of-indices layer directly.

### 1.18 Syscall-count comparison: what io_uring actually saves, concretely

To make 1.1's abstract "fewer syscalls" claim concrete, here is the same workload — sending *N* packets and receiving *N* replies — counted under each model, assuming the application processes work in batches of *B* wherever the model allows batching at all:

**Blocking syscalls (send/recvfrom)**: `N` send calls + `N` receive calls = `2N` syscalls total. No batching is possible at all in this model; every single packet costs its own dedicated kernel transition on both the send and receive side.

**epoll-based readiness multiplexing**: `N` send calls (still one syscall per send — epoll doesn't help the send side at all here since sends aren't usually the thing being multiplexed) + at least `N / B_epoll` `epoll_wait` calls (where `B_epoll` is however many fds happen to be ready in a given wait, which the application doesn't control) + `N` actual `recvfrom` calls once each ready fd is serviced = roughly `2N + N/B_epoll` syscalls, i.e. *strictly worse* than plain blocking I/O on the receive side, because epoll adds a readiness-check syscall on top of the syscall that actually performs the read, rather than replacing it.

**io_uring, as used in this codebase**: send side, `N / B_send` submission syscalls, where `B_send` is the actual batch size achieved before each `io_uring_submit`/`io_uring_submit_and_wait_timeout` call (bounded above by the port-batch size, §3 of the main documentation, and by SQ depth) — every packet within a batch costs zero additional syscalls beyond the one that flushes the whole batch. Receive side, one `io_uring_submit_and_wait_min_timeout` call per wakeup, where each wakeup can harvest up to 256 completions via the zero-syscall `peek_batch_cqe` follow-up reads — so roughly `N / 256` receive-side syscalls in the best case, when replies are arriving fast enough to fill batches, degrading gracefully toward `N / 1` only in the worst case (replies trickling in one at a time slower than the 50ms/settle-time window), which is still no worse than the blocking-syscall baseline and never worse than epoll's compounded model.

Under SQPOLL (1.7), the send-side syscall count can drop further still, toward zero application-side submission syscalls, since the kernel poller thread is picking up newly-written SQEs on its own schedule rather than waiting to be told.

### 1.19 Common pitfalls this codebase's design specifically avoids

Understanding what *goes wrong* in naive io_uring code clarifies why several of the specific patterns in Part 2 and Part 3 look the way they do:

- **Forgetting to advance the CQ head.** Reading a CQE's `user_data`/`res` without calling `cqe_seen`/`cq_advance` afterward leaves that ring slot permanently marked occupied from the kernel's point of view; once the ring wraps back around to that slot, no new completion can be delivered there, and the ring appears to silently stop working under load — a notoriously hard bug to diagnose because everything looks correct until the ring has processed exactly `ring_size` completions. This codebase's batch-drain loop pairs every single `peek_batch_cqe` chunk with an immediate `cq_advance` for exactly that chunk's size, and every single-CQE wait call with an immediate `cqe_seen`, with no code path that reads a CQE and skips the corresponding advance.
- **Freeing memory an in-flight operation still references.** A `recvmsg` operation holds a reference to its target buffer and `msghdr` for as long as it's in flight; freeing or reusing that memory before the operation completes (or is confirmed cancelled) is a use-after-free from the kernel's perspective. This is exactly what the mandatory cancel-before-teardown sequence in Stage 5 (3.5) exists to prevent — every outstanding recv is explicitly cancelled, and the cancel operations are themselves submitted and given a chance to complete, before `io_uring_queue_exit` releases the ring (and implicitly, from the application's side, before the buffer memory backing those slots is torn down alongside the owning context).
- **Submitting one operation at a time and negating the entire performance model.** It's possible to write correct io_uring code that calls `io_uring_get_sqe`/`prep_*`/`submit` for a single operation, then immediately waits for its single completion, before moving to the next — this compiles, runs, and produces correct results, but it reduces io_uring to a slightly-more-complex blocking-syscall model, with none of the batching benefit described in 1.18. This codebase's send loop and receive-batch loop are both structured specifically to prepare many operations before any submission call, and to drain many completions before any re-submission — the batching is architectural, not incidental.
- **Treating `IOSQE_FIXED_FILE` indices as interchangeable with raw fds.** Because a fixed-file index and a raw fd are both plain integers, it's easy to accidentally pass one where the other is expected — the kernel has no way to detect this misuse from the value alone, and the visible symptom is an operation silently targeting the wrong socket (or an invalid one) rather than a clean error. This codebase avoids the ambiguity by making fixed-index usage and `IOSQE_FIXED_FILE` flag-setting a single conditional pair, gated on the same `fixed_files_active`/`g_send_fixed_file_active` state, so a given code path either consistently uses fixed indices with the flag set, or consistently uses raw fds with the flag unset — never a mismatched combination.
- **Assuming CQE order matches SQE submission order.** Because operations complete asynchronously and at different real-world speeds (a `recvmsg` waiting on network traffic that hasn't arrived yet versus a `sendmsg` that the kernel can process almost immediately), there is no guarantee that CQEs arrive in the same order their SQEs were submitted — a later-submitted, faster operation can complete before an earlier-submitted, slower one. Code that assumes ordering (for example, matching the Nth completion to the Nth submission by position rather than by tag) will silently misattribute results under load. This is precisely why `user_data`/`user_data64` tagging (1.3, 2.3) exists as the *only* correlation mechanism this codebase relies on — every completion is matched back to its operation by the tag it carries, never by its position in a sequence of completions.

### 1.20 Glossary

- **SQ (Submission Queue)**: the ring buffer the application writes operation descriptions into.
- **CQ (Completion Queue)**: the ring buffer the kernel writes operation results into.
- **SQE (Submission Queue Entry)**: one fixed-size operation description, written by the application.
- **CQE (Completion Queue Entry)**: one fixed-size operation result, written by the kernel.
- **`user_data`**: the opaque 64-bit/pointer tag the application attaches to an SQE and receives back, unmodified, on the matching CQE — the only correlation mechanism between a completion and the operation that produced it.
- **Opcode**: which operation an SQE describes (`IORING_OP_SENDMSG`, `IORING_OP_RECVMSG`, `IORING_OP_ASYNC_CANCEL`, `IORING_OP_MSG_RING`, and many more).
- **Registered/fixed files**: file descriptors pre-resolved with the kernel via `io_uring_register_files`, referenced afterward by small integer index (with `IOSQE_FIXED_FILE` set) instead of by raw fd, skipping the per-call fd-table lookup.
- **SQPOLL**: a ring-creation mode (`IORING_SETUP_SQPOLL`) where a dedicated kernel thread polls the SQ ring continuously, removing the need for the application to call `io_uring_enter` to trigger submission.
- **ATTACH_WQ**: a ring-creation mode (`IORING_SETUP_ATTACH_WQ`) letting a new ring share an existing ring's async worker pool/poller thread instead of spawning its own.
- **IOPOLL**: a completion-side polling mode (`IORING_SETUP_IOPOLL`), primarily for O_DIRECT block I/O; not used in this codebase.
- **Backpressure**: the condition where a ring's SQ is full and the application must either submit what's queued or wait, rather than continuing to queue more work.
- **Negative-errno convention**: the pattern where io_uring calls return 0/positive on success and a negative errno value (not a positive `errno` global) on failure.
- **Cross-ring wake (`IORING_OP_MSG_RING`)**: an operation that posts a synthetic completion directly onto a different ring, used here to wake a per-target idle ring from the global receive-reader thread.
- **Ring depth**: the number of SQE/CQE slots a ring can hold, always a power of two internally; requested depths are rounded up to the next power of two before ring creation.
- **`io_uring_enter`**: the single syscall underlying nearly every liburing submission/wait helper — submits newly-written SQEs and, optionally, blocks until a minimum number of CQEs are available.
- **`io_uring_setup`**: the syscall that creates a new ring instance and returns its fd; wrapped by `io_uring_queue_init`/`_params` together with the subsequent `mmap` calls.
- **`io_uring_register`**: the syscall underlying resource-registration calls like `io_uring_register_files`; a lower-frequency, setup-time syscall distinct from the per-batch `io_uring_enter`.
- **Fixed-file index**: the small integer handed back by `io_uring_register_files` for each registered fd, used in place of the raw fd on subsequent operations that set `IOSQE_FIXED_FILE`.
- **Slot (in this codebase)**: one of the global receive context's fixed, pre-allocated buffer+`msghdr` pairs, reused for the life of the scan and re-armed after every completion, as distinct from the send side's freshly-acquired-per-packet buffers.
- **RAII (Resource Acquisition Is Initialization)**: the C++ idiom this codebase uses to guarantee `io_uring_queue_exit` (and socket/thread cleanup generally) fires on every code path, including crash/signal paths, by tying resource release to object destruction rather than to explicit cleanup calls at every possible exit point.

Two ring "frames" exist in the codebase:

- Primary frame: `GlobalSendCtx` / `GlobalRecvCtx` (scan.cpp/scan.hpp) — the shared rings behind the raw-packet scan engine.
- Secondary frames: the ARP request/reply ring (arp_handler.cpp) and the per-shard rings inside the `-sV` async reactor (async_io.cpp) — smaller, self-contained rings following the same lifecycle pattern at lower throughput.

### 2.1 Ring lifecycle — creation & teardown

#### `io_uring_queue_init`

**Signature**:
```c
int io_uring_queue_init(unsigned entries, struct io_uring *ring, unsigned flags);
```

| Parameter | Meaning |
|---|---|
| `entries` | desired SQ/CQ depth; rounded to the next power of two |
| `ring` | output — the io_uring instance to initialize |
| `flags` | setup flags, e.g. IORING_SETUP_COOP_TASKRUN |

**Kernel mechanism** (see 1.4): performs the `io_uring_setup` syscall with default/caller-supplied setup flags but no advanced `io_uring_params` fields, then `mmap`s the resulting SQ ring, CQ ring, and SQE array into the process. The kernel allocates ring sizes rounded to the nearest power of two. This is the "simple constructor" — everything needed for a working ring with no SQPOLL, no IOPOLL, no custom CQ sizing.

**Why/where it's used here**: this is the fallback ring-creation path whenever SQPOLL isn't requested or its setup fails (see 1.7 for why SQPOLL is conditional). It's called with `IORING_SETUP_COOP_TASKRUN` for the global send/recv contexts — a flag that changes how the kernel schedules deferred completion-related task work so it runs cooperatively rather than forcing extra interrupts on the submitting thread — and used directly, with no params struct at all, for the ARP ring and the other simpler, lower-throughput rings (the `-sV` reactor's per-shard rings, discovery-sweep rings).

**What it does in code**: allocates the ring's shared memory and returns a ready-to-use `struct io_uring`. Depth is always rounded to a power of two beforehand in this codebase, using the classic bit-smearing idiom (`depth--; depth |= depth >> 1; depth |= depth >> 2; depth |= depth >> 4; depth |= depth >> 8; depth |= depth >> 16; depth++;`) before being handed to this call, since the kernel requires power-of-two ring sizes internally and the library will otherwise round it up silently anyway — doing it explicitly here lets the code reason about the exact depth it ends up with. If the call fails, the caller logs `strerror(-ret)` (following the negative-errno convention from 1.4) and returns `nullptr` (send/recv context init) or aborts that ring's setup entirely.

#### `io_uring_queue_init_params`

**Signature**:
```c
int io_uring_queue_init_params(unsigned entries, struct io_uring *ring, struct io_uring_params *params);
```

| Parameter | Meaning |
|---|---|
| `entries` | desired SQ/CQ depth |
| `ring` | output — the io_uring instance to initialize |
| `params` | in/out — setup flags (SQPOLL, ATTACH_WQ, IOPOLL, cq_entries, sq_thread_idle, wq_fd); kernel fills in resulting ring offsets/features on return |

**Kernel mechanism**: the same underlying `io_uring_setup` syscall as above, but the caller supplies a fully-populated `struct io_uring_params` instead of letting the wrapper build a minimal default one. This is the *only* entry point that exposes `IORING_SETUP_SQPOLL` (1.7), `IORING_SETUP_ATTACH_WQ` (1.7), `IORING_SETUP_IOPOLL` (1.8), and custom CQ-entry counts — anything beyond the simple case requires going through this variant.

**Why/where it's used here**: this is the **only** way SQPOLL gets enabled in this program. When probe volume crosses `--sqpoll-threshold` (or `--sqpoll` is forced), the global send/recv setup builds an `io_uring_params` with `IORING_SETUP_SQPOLL` set and `sq_thread_idle = 50` (the kernel poller thread idles for 50ms with no new work before parking itself — see 1.7 for exactly why that idle timeout exists and what trade-off it represents), first attempting `IORING_SETUP_ATTACH_WQ` with `wq_fd` pointing at the *other* ring (send attaches to recv, or vice versa), so that the send and receive rings share a single kernel poller thread instead of each spinning one up independently.

**What it does in code**: on `ATTACH_WQ` failure (a negative return from this call), the code clears that flag and `wq_fd`, and retries `io_uring_queue_init_params` with SQPOLL alone — an independent poller thread per ring instead of a shared one. If *that* also fails, it falls through to `io_uring_queue_init` with `IORING_SETUP_COOP_TASKRUN` and no SQPOLL at all. This three-stage fallback — `SQPOLL+ATTACH_WQ` → `SQPOLL` alone → no SQPOLL — is exactly what the main documentation's SQPOLL tuning guidance is describing, and it exists because SQPOLL and ATTACH_WQ availability can vary by kernel version, container/namespace restrictions, and privilege level, so the code degrades gracefully rather than failing outright.

#### `io_uring_queue_exit`

**Signature**:
```c
void io_uring_queue_exit(struct io_uring *ring);
```

| Parameter | Meaning |
|---|---|
| `ring` | the io_uring instance to tear down; must have no in-flight operations left uncancelled |

**Kernel mechanism**: tears a ring down — `munmap`s the shared SQ/CQ/SQE memory regions and closes the ring fd, which causes the kernel to release the ring's internal state and free its kernel-side buffers. As covered in 1.10, this should only be called after any operations still in flight against that ring have been cancelled and those cancellations have themselves completed — using a ring's memory after `queue_exit` has been called against it is undefined behavior, since the mapping backing that memory has just been removed.

**Why/where it's used here**: called from every ring's cleanup path — the ARP ring's cleanup, the `GlobalSendCtx`/`GlobalRecvCtx` destructors, the RAII `UringGuard` wrapper's destructor, and each `-sV` reactor shard's ring teardown.

**What it does in code**: because it's paired with RAII guards and context destructors throughout the codebase (constructor acquires a ring; destructor calls `queue_exit` if the ring was successfully created, tracked via a `valid` flag), it fires automatically on normal scope exit *and* on the emergency-cleanup path triggered by fatal signals — a ring is never intentionally left open past process lifetime, which matters because an unclosed ring fd holds real kernel memory (the mapped rings themselves) and, if SQPOLL was active, a live kernel thread.

### 2.2 Submission-queue-entry acquisition & operation preparation

#### `io_uring_get_sqe`

**Signature**:
```c
struct io_uring_sqe *io_uring_get_sqe(struct io_uring *ring);
```

| Parameter | Meaning |
|---|---|
| `ring` | the io_uring instance to reserve a submission slot from |

**Kernel mechanism** (see 1.5, step 1): purely userspace — no syscall. Computes the next free slot index in the locally-mapped SQ ring buffer by comparing the ring's tail against its head (both shared-memory integers already visible to the application) and returns a pointer directly into that shared memory for the caller to fill in. If the SQ ring is currently full — meaning the kernel hasn't yet consumed enough previously-submitted entries to free up room — it returns `nullptr`. There is no blocking variant of this call; a full SQ is a signal to either submit what's already queued (freeing room as the kernel processes it) or defer the new operation to a later loop iteration.

**Why/where it's used here**: called immediately before every single prepared operation in the codebase — once per outgoing packet in the send loop, once per receive slot being (re-)armed, once per cross-ring wake message, once per cancel request during shutdown. Every SQE in this program starts its life at this call.

**What it does in code**: the return value is checked for `nullptr` everywhere it's used — if the SQ is momentarily full (most visibly in the recv-slot re-arm loop, where many slots may need re-arming in one pass), the code defers that specific slot to the next loop iteration (`++pi; continue;`) rather than blocking or spinning on it.

#### `io_uring_prep_sendto`

**Signature**:
```c
void io_uring_prep_sendto(struct io_uring_sqe *sqe, int sockfd, const void *buf, size_t len, int flags, const struct sockaddr *addr, socklen_t addrlen);
```

| Parameter | Meaning |
|---|---|
| `sqe` | the SQE slot to fill in, from io_uring_get_sqe |
| `sockfd` | socket fd, or a fixed-file index if IOSQE_FIXED_FILE will be set |
| `buf, len` | payload pointer and length |
| `flags` | send() flags, e.g. 0 or MSG_* bits |
| `addr, addrlen` | explicit destination address, connectionless-style |

**Kernel mechanism**: fills in an SQE with the send opcode plus an explicit destination `sockaddr` supplied per call, mirroring the plain `sendto(2)` syscall's semantics — a connectionless send where the destination doesn't come from a prior `connect()` call but is specified fresh on every single send.

**Why/where it's used here**: used specifically in the ARP send path (arp_handler.cpp) — each ARP request is a raw AF_PACKET frame sent to a specific link-layer destination address, and there is no meaningful "connection" concept for a raw link-layer ARP frame in the first place, making the connectionless, explicit-destination-per-call model exactly what's needed.

#### `io_uring_prep_sendmsg`

**Signature**:
```c
void io_uring_prep_sendmsg(struct io_uring_sqe *sqe, int fd, const struct msghdr *msg, unsigned flags);
```

| Parameter | Meaning |
|---|---|
| `sqe` | the SQE slot to fill in |
| `fd` | socket fd or fixed-file index |
| `msg` | struct msghdr describing destination, iovec(s), and control data |
| `flags` | sendmsg() flags |

**Kernel mechanism**: fills in an SQE with `IORING_OP_SENDMSG`, wrapping the full `sendmsg(2)` semantics — operates against a `struct msghdr`, which bundles a destination address, one or more `iovec` buffers (scatter/gather I/O, though this codebase mostly uses a single iovec per packet), and optional ancillary control data, all in one operation description, richer than what `prep_sendto`'s single-buffer, no-control-data model can express.

**Why/where it's used here**: this is the primary transmit call for every constructed raw packet in `send_tcp_packets` (scan.cpp) — every SYN/FIN/ACK/etc. probe and every IP fragment goes out through `prep_sendmsg`, targeting either a registered fixed-file index (`SEND_SOCK_FIXED_IDX`/`SEND6_SOCK_FIXED_IDX`, combined with `IOSQE_FIXED_FILE` — see 1.9 and 2.3) or the raw socket fd, depending on whether `io_uring_register_files` succeeded for that context at setup time.

#### `io_uring_prep_recvmsg`

**Signature**:
```c
void io_uring_prep_recvmsg(struct io_uring_sqe *sqe, int fd, struct msghdr *msg, unsigned flags);
```

| Parameter | Meaning |
|---|---|
| `sqe` | the SQE slot to fill in |
| `fd` | socket fd or fixed-file index |
| `msg` | struct msghdr to be populated with payload, sender address, and control data (e.g. SO_TIMESTAMP) |
| `flags` | recvmsg() flags |

**Kernel mechanism**: fills in an SQE with `IORING_OP_RECVMSG`, the receive counterpart to `prep_sendmsg` — also built around a `struct msghdr`, so a single completed operation simultaneously captures the payload into the supplied iovec(s), the sender's source address into `msg_name`, and any ancillary control-message data into `msg_control`. The specific ancillary data this codebase cares about is a kernel-generated `SO_TIMESTAMP` receive timestamp, when that socket option is enabled — this is not retrievable from a plain `recv`/`read`-style operation at all, which is the concrete reason `recvmsg` (and its io_uring `prep_recvmsg` form) was the required choice rather than a simpler receive opcode.

**Why/where it's used here**: used everywhere a reply needs its sender address and timestamp captured — the global receive context's per-slot TCP/TCP6/ICMP/ICMPv6 receives, the ARP reply listener, and the `-sV` async reactor's socket reads. This is the receive-side counterpart to nearly every `prep_sendmsg` call in the program.

#### `io_uring_prep_cancel64`

**Signature**:
```c
void io_uring_prep_cancel64(struct io_uring_sqe *sqe, __u64 user_data, int flags);
```

| Parameter | Meaning |
|---|---|
| `sqe` | the SQE slot to fill in |
| `user_data` | the 64-bit tag of the target operation to cancel |
| `flags` | e.g. IORING_ASYNC_CANCEL_ANY to match any in-flight operation regardless of tag |

**Kernel mechanism** (see 1.10): fills in an SQE with `IORING_OP_ASYNC_CANCEL`, asking the kernel to find and terminate a *different*, still-in-flight operation on the same ring, matched either by its exact `user_data` tag or, with `IORING_ASYNC_CANCEL_ANY`, matching any still-in-flight operation regardless of tag. The cancel request itself is asynchronous like everything else in io_uring — it produces its own CQE reporting how many operations were actually found and cancelled, and it's entirely possible for it to "miss" a target that completed naturally a moment before the cancel was processed, which is a normal race the calling code has to tolerate rather than an error to treat as fatal.

**Why/where it's used here**: used exclusively during ring drain/shutdown — right before a ring is torn down, every outstanding tagged recvmsg operation on it is cancelled in bulk with `IORING_ASYNC_CANCEL_ANY`, so nothing is left in-flight against socket/buffer memory that's about to be freed by the subsequent `io_uring_queue_exit`. As explained in 1.10, skipping this step would risk the kernel writing a late completion into memory userspace has already deallocated.

#### `io_uring_prep_msg_ring`

**Signature**:
```c
void io_uring_prep_msg_ring(struct io_uring_sqe *sqe, int fd, unsigned int len, __u64 data, unsigned int flags);
```

| Parameter | Meaning |
|---|---|
| `sqe` | the SQE slot to fill in |
| `fd` | the target ring's fd — a *different* ring than the one this SQE is submitted on |
| `len` | result value delivered in the synthetic CQE's res field |
| `data` | user_data tag delivered in the synthetic CQE |
| `flags` | behavior flags, typically 0 here |

**Kernel mechanism** (see 1.11 for the full explanation): fills in an SQE with `IORING_OP_MSG_RING`, an operation whose entire purpose is posting a synthetic CQE — carrying a caller-chosen result value and `user_data` tag, with no real I/O behind it — directly onto a **different**, target io_uring instance's completion queue, identified by that ring's fd. To the thread waiting on the target ring, this synthetic completion is indistinguishable in shape from a real I/O completion.

**Why/where it's used here**: this is the most advanced primitive used in the codebase — the global receive-reader thread maintains per-target "idle rings" (`ctx->idle_ring_fds`) that an individual host's scan loop can block on while waiting for a reply. When a reply for that specific target IP arrives on the global receive ring, the reader posts a `WAKE_ACK_FLAG`-tagged synthetic completion straight into that target's idle ring via `prep_msg_ring`, waking its waiter directly — no condition variable, mutex-guarded flag, eventfd, or any other extra synchronization primitive is needed for that cross-thread signal; it rides the exact same completion-delivery path as every other reply in the program.

### 2.3 Attaching metadata & flags to a submission

#### `io_uring_sqe_set_data`

**Signature**:
```c
void io_uring_sqe_set_data(struct io_uring_sqe *sqe, void *data);
```

| Parameter | Meaning |
|---|---|
| `sqe` | the SQE to tag |
| `data` | opaque pointer, returned unmodified via the matching CQE's io_uring_cqe_get_data |

**Kernel mechanism** (see 1.3, 1.6): writes an arbitrary `void*` into the SQE's `user_data` field — technically a `union { void *data; __u64 data64; }`, and this helper writes the pointer half of that union. The kernel treats this value as fully opaque; it plays no role in what operation executes and is copied byte-for-byte into the matching CQE's `user_data` field on completion, unmodified.

**Why/where it's used here**: used on the **send** path — each send SQE gets the raw `PacketBufferPool` buffer pointer attached, so that when the send operation completes, the exact buffer that held that outgoing packet can be identified directly from the CQE alone (no separate lookup table needed) and released back into the pool. Also used in the ARP send/receive path for the equivalent buffer-identification purpose.

#### `io_uring_sqe_set_data64`

**Signature**:
```c
void io_uring_sqe_set_data64(struct io_uring_sqe *sqe, __u64 data);
```

| Parameter | Meaning |
|---|---|
| `sqe` | the SQE to tag |
| `data` | opaque 64-bit integer, returned unmodified via io_uring_cqe_get_data64 |

**Kernel mechanism**: the same `user_data` field, written as a raw 64-bit integer instead — semantically identical mechanism to `set_data`, just the other half of that same union. Cheaper to construct and to compare against than a full pointer when the identifying value is a small tag, index, or bitfield rather than a real memory address.

**Why/where it's used here**: used throughout the **receive** path — each recvmsg SQE is tagged with its slot index, optionally OR'd with a type-flag bit (`TCP6_SLOT_FLAG`, `ICMP_SLOT_FLAG`, `ICMPV6_SLOT_FLAG`) or set to `WAKE_ACK_FLAG` for cross-ring wake messages, letting the receive-completion handler decode both "which slot" and "what socket type this came from" purely from a single integer, before any pointer dereference or lookup is needed. The `-sV` reactor uses an analogous `TAG_SEND_HI`/`TAG_RECV_HI` bit-tagging scheme for its own send/recv operations, following the identical pattern.

**Important distinction**: the send side of the primary frame uses `set_data` (a real pointer), while the receive side uses `set_data64` (an integer tag) — these are not interchangeable choices in this codebase. Sends need to recover a *specific buffer object* directly and immediately on completion; receives only need to recover a small, cheaply-compared slot/type identifier and then look the actual buffer up through the `ctx->slots[...]` array using that identifier, because the receive side has a fixed, pre-allocated set of slots to index into rather than a fresh buffer per operation the way sends do.

#### `io_uring_sqe_set_flags`

**Signature**:
```c
void io_uring_sqe_set_flags(struct io_uring_sqe *sqe, unsigned flags);
```

| Parameter | Meaning |
|---|---|
| `sqe` | the SQE to modify |
| `flags` | OR'd behavior bits, e.g. IOSQE_FIXED_FILE |

**Kernel mechanism** (see 1.9 for `IOSQE_FIXED_FILE` specifically, 1.12 for `IOSQE_IO_LINK` by contrast): OR's per-operation behavior bits into the SQE's `flags` byte. The one this codebase uses is `IOSQE_FIXED_FILE`, which tells the kernel that the file/socket argument passed to the `prep_*` call is not a raw fd but an index into the ring's previously-registered fixed-file table — the kernel resolves it via a direct array lookup instead of walking the process's fd table and taking a fresh reference on the underlying `struct file`.

**Why/where it's used here**: set to `IOSQE_FIXED_FILE` whenever a send or receive operation targets one of the registered sockets — conditionally, checked against `fixed_files_active`/`g_send_fixed_file_active` for that context — with an automatic raw-fd fallback path (the flag simply not set, and the real fd passed instead of an index) whenever `io_uring_register_files` wasn't available or failed at setup for that context.

### 2.4 Submitting queued operations

#### `io_uring_submit`

**Signature**:
```c
int io_uring_submit(struct io_uring *ring);
```

| Parameter | Meaning |
|---|---|
| `ring` | the io_uring instance whose queued SQEs should be flushed to the kernel |

**Kernel mechanism** (see 1.4, 1.5 step 5): wraps `io_uring_enter` with `min_complete = 0` and `IORING_ENTER_GETEVENTS` not set — tells the kernel "here are N newly-written SQEs, start processing them," and returns as soon as the kernel has acknowledged the submission, without waiting for any of the submitted operations to actually finish. Under SQPOLL (1.7), the strict *requirement* to call this is relaxed since the kernel poller thread is independently watching for new SQEs anyway, but this codebase still calls it explicitly rather than depending purely on poll timing, to guarantee prompt pickup.

**Why/where it's used here**: the general-purpose "flush what I've prepared" call — used after queuing a batch of sends, after re-arming a batch of receive slots, and after queuing cross-ring wake messages. It's the non-blocking submission primitive that every wait-variant call below builds on top of.

#### `io_uring_submit_and_wait_timeout`

**Signature**:
```c
int io_uring_submit_and_wait_timeout(struct io_uring *ring, struct io_uring_cqe **cqe_ptr, unsigned wait_nr, struct __kernel_timespec *ts, sigset_t *sigmask);
```

| Parameter | Meaning |
|---|---|
| `ring` | the io_uring instance |
| `cqe_ptr` | output — pointer to the first available CQE once the call returns |
| `wait_nr` | minimum completions to wait for (typically 1 in this codebase) |
| `ts` | timeout; NULL blocks indefinitely |
| `sigmask` | signal mask to apply during the wait; NULL here |

**Kernel mechanism**: a single `io_uring_enter` call that both submits pending SQEs (`to_submit` set to however many are queued) *and* requests the kernel block the calling thread until at least one CQE is available, or a caller-supplied `__kernel_timespec` timeout elapses (`min_complete = 1`, `IORING_ENTER_GETEVENTS` set, plus a timeout mechanism) — combining what would otherwise be a separate submit call and a separate blocking-wait call into one single syscall, halving the syscall count for this specific "submit, then wait a bit" pattern.

**Why/where it's used here**: used in the send path specifically for backpressure handling — when the send ring's SQ is full or nearly so (checked via `io_uring_sq_ready`, 2.6), instead of busy-looping on `io_uring_get_sqe` returning `nullptr` repeatedly, the sender submits whatever it currently has queued and waits briefly, bounded by a short timeout so the batch can't stall indefinitely, for at least one prior send to complete and free up SQ room.

#### `io_uring_submit_and_wait_min_timeout`

**Signature**:
```c
int io_uring_submit_and_wait_min_timeout(struct io_uring *ring, struct io_uring_cqe **cqe_ptr, unsigned wait_nr, struct __kernel_timespec *ts, unsigned min_wait_usec, sigset_t *sigmask);
```

| Parameter | Meaning |
|---|---|
| `ring` | the io_uring instance |
| `cqe_ptr` | output — pointer to the first available CQE |
| `wait_nr` | minimum completions to wait for (8 in this codebase's recv loop) |
| `ts` | timeout bound (50ms here) |
| `min_wait_usec` | extra settle delay after wait_nr is reached, to accumulate a larger batch (tunable via --batch-settle) |
| `sigmask` | signal mask; NULL here |

**Kernel mechanism**: an extended version of the above — submits, then blocks until at least **N** completions are ready (not just one, `min_complete = N`), bounded by a timeout, with an additional caller-supplied minimum-batch-settle microsecond delay layered on top of that: even once N completions are ready, the kernel deliberately waits a little longer (up to that extra delay) to see whether *more* completions arrive within the same window before finally waking the caller. This deliberately trades a small amount of added latency for a larger completion batch per wakeup — directly reducing the number of times the calling thread wakes up, processes a batch, and goes back to sleep, which is where per-completion overhead actually lives at scale (see 1.6).

**Why/where it's used here**: the core wait call in the global receive-reader loop (`recv_reader_thread_func`) — it waits for at least 8 CQEs or a 50ms timeout, with the extra settle delay tunable via `--batch-settle` (`g_cong_tune.batch_settle_us`, default 500µs). This single call is what lets one thread harvest dozens or hundreds of replies per wakeup instead of waking up and re-entering the kernel once per packet, which is the entire point of the batching philosophy described in 1.1 and 1.14.

### 2.5 Retrieving completions

#### `io_uring_wait_cqe`

**Signature**:
```c
int io_uring_wait_cqe(struct io_uring *ring, struct io_uring_cqe **cqe_ptr);
```

| Parameter | Meaning |
|---|---|
| `ring` | the io_uring instance |
| `cqe_ptr` | output — pointer to the single available CQE once the call returns |

**Kernel mechanism** (see 1.6, step 3): a thin wrapper that calls `io_uring_enter` requesting exactly one completion (`min_complete = 1`), with no timeout — blocks indefinitely until a CQE is available. The simplest possible blocking wait: no batching, no bound on how long it might block, no submission bundled in.

**Why/where it's used here**: used in the ARP receive-drain loop and a couple of other low-concurrency, single-completion-at-a-time paths where the global receive engine's batching throughput isn't needed, and an indefinite block is acceptable because the caller already knows a reply (or the ring's own shutdown-cancel completions) is coming eventually.

#### `io_uring_wait_cqe_timeout`

**Signature**:
```c
int io_uring_wait_cqe_timeout(struct io_uring *ring, struct io_uring_cqe **cqe_ptr, struct __kernel_timespec *ts);
```

| Parameter | Meaning |
|---|---|
| `ring` | the io_uring instance |
| `cqe_ptr` | output — pointer to the available CQE |
| `ts` | timeout; returns -ETIME if exceeded with nothing available |

**Kernel mechanism**: identical to `wait_cqe`, but with a caller-supplied timeout — the kernel returns `-ETIME` if no completion arrived within that window, rather than blocking forever. This is what lets a caller poll in the pattern "is there a reply yet? no? fine, I'll check other state (retry counters, `terminate_flag`) and try again."

**Why/where it's used here**: the most common single-completion wait in the codebase (18 call sites) — used across the ARP reply listener, discovery sweeps, and other per-batch/per-host receive loops that need a bounded wait per iteration, so they can re-check cooperative-shutdown and retry state between waits, but don't need the global recv path's batching throughput.

#### `io_uring_peek_cqe`

**Signature**:
```c
int io_uring_peek_cqe(struct io_uring *ring, struct io_uring_cqe **cqe_ptr);
```

| Parameter | Meaning |
|---|---|
| `ring` | the io_uring instance |
| `cqe_ptr` | output — pointer to an available CQE, or unset if none is ready |

**Kernel mechanism** (see 1.6, step 2): a purely userspace, non-blocking check — reads the locally-mapped CQ ring's head and tail directly, without any syscall, and returns immediately: either a pointer to an available CQE, or an indication that none is ready yet. No kernel round-trip at all, which is exactly what makes it appropriate for tight, latency-sensitive drain loops where a blocking call would be wasteful.

**Why/where it's used here**: used in a ring-drain loop right before final teardown — repeatedly peeks and consumes whatever completions remain, emptying the ring of anything the kernel had already finished before `io_uring_queue_exit` is called on it, without paying a syscall for each one.

#### `io_uring_peek_batch_cqe`

**Signature**:
```c
unsigned io_uring_peek_batch_cqe(struct io_uring *ring, struct io_uring_cqe **cqes, unsigned count);
```

| Parameter | Meaning |
|---|---|
| `ring` | the io_uring instance |
| `cqes` | output array to receive pointers to available CQEs |
| `count` | maximum number of CQEs to retrieve in this call |

**Kernel mechanism**: the same no-syscall, direct-ring-read approach as `peek_cqe`, but returns as many currently-ready CQEs as possible in one call (up to a caller-specified maximum), writing pointers to each into a caller-supplied array — avoiding both a syscall *and* a function-call round-trip per completion when several are already sitting in the ring waiting.

**Why/where it's used here**: used immediately after the initial blocking wait (`submit_and_wait_min_timeout`) in the global receive-reader loop, to drain any additional already-ready completions from that same wakeup — building up to a 256-entry batch, harvested in chunks of up to 64 per call, looping until either the batch is full or the ring comes back empty, before the whole batch is processed together.

#### `io_uring_cqe_seen`

**Signature**:
```c
void io_uring_cqe_seen(struct io_uring *ring, struct io_uring_cqe *cqe);
```

| Parameter | Meaning |
|---|---|
| `ring` | the io_uring instance |
| `cqe` | the CQE being marked consumed; its ring slot may be reused after this call |

**Kernel mechanism** (see 1.6, step 4): advances the CQ ring's head pointer by exactly one slot — a plain shared-memory write, no syscall — telling the kernel that slot's completion has been consumed and its space can be reused for a future completion. Until this is called for a given CQE, that ring slot remains occupied from the kernel's perspective even though the application already read its contents.

**Why/where it's used here**: called once, immediately after reading a completion's data, for every completion obtained via the single-CQE wait calls (`wait_cqe`/`wait_cqe_timeout`/`submit_and_wait_*`) — since those calls only ever hand back one CQE at a time, they're always paired one-for-one with `cqe_seen`.

#### `io_uring_cqe_get_data`

**Signature**:
```c
void *io_uring_cqe_get_data(const struct io_uring_cqe *cqe);
```

| Parameter | Meaning |
|---|---|
| `cqe` | the completion to read the pointer-tag from |

**Kernel mechanism**: reads the pointer half of the CQE's `user_data` union — the exact value that was written by `sqe_set_data` on the SQE that produced this completion, passed through by the kernel unmodified.

**Why/where it's used here**: used on the send-completion side to recover the `PacketBufferPool` buffer pointer that a just-completed send operation was using, so it can be released back into the pool for reuse without any separate table mapping completions back to buffers.

#### `io_uring_cqe_get_data64`

**Signature**:
```c
__u64 io_uring_cqe_get_data64(const struct io_uring_cqe *cqe);
```

| Parameter | Meaning |
|---|---|
| `cqe` | the completion to read the integer-tag from |

**Kernel mechanism**: reads the 64-bit integer half of the same `user_data` union — the value written by `sqe_set_data64`.

**Why/where it's used here**: used throughout the receive path to recover the slot index and type flag from each completed recvmsg — this integer alone tells the reader which buffer slot now holds a reply and whether it came from the TCP, TCP6, ICMP, or ICMPv6 socket (or was a wake-ack posted via `prep_msg_ring`), without needing to inspect the buffer contents or consult any other structure first.

#### `io_uring_for_each_cqe`

**Signature**:
```c
io_uring_for_each_cqe(struct io_uring *ring, unsigned head, struct io_uring_cqe *cqe);   /* macro, not a callable function */
```

| Parameter | Meaning |
|---|---|
| `ring` | the io_uring instance being iterated |
| `head` | loop-local cursor variable, managed by the macro |
| `cqe` | loop-local pointer, set to each CQE in turn |

**Kernel mechanism**: a liburing macro (expanded inline at compile time, not a real function call) that iterates every CQE currently available in the ring by computing ring positions directly — a lower-level, more manual iteration primitive than `peek_batch_cqe`, useful when the caller wants to inspect a whole batch of completions in place before deciding how many to actually consume/advance past.

**Why/where it's used here**: used in the ARP receive-processing path to sweep every completion currently sitting in the ring in one pass before deciding whether to resubmit further requests, with the CQ head then advanced for the whole batch afterward.

#### `io_uring_cq_advance`

**Signature**:
```c
void io_uring_cq_advance(struct io_uring *ring, unsigned nr);
```

| Parameter | Meaning |
|---|---|
| `ring` | the io_uring instance |
| `nr` | number of CQ slots to mark consumed in one bulk update |

**Kernel mechanism**: advances the CQ ring's head pointer by **N** slots in a single operation — the bulk equivalent of calling `cqe_seen` N times, but done as one arithmetic update to the shared head pointer instead of N separate ones.

**Why/where it's used here**: called once per `peek_batch_cqe` chunk in the global receive-reader loop, advancing the CQ head by however many completions were just harvested in that chunk — this is what keeps the batch-drain loop cheap even when 256 completions are processed in a single wakeup; without it, the loop would need 256 separate head-pointer updates instead of a handful of bulk ones.

### 2.6 Registration & queue introspection

#### `io_uring_register_files`

**Signature**:
```c
int io_uring_register_files(struct io_uring *ring, const int *files, unsigned nr_files);
```

| Parameter | Meaning |
|---|---|
| `ring` | the io_uring instance to register files against |
| `files` | array of file descriptors to pre-resolve |
| `nr_files` | length of that array |

**Kernel mechanism** (see 1.9 for the full explanation): wraps the `io_uring_register` syscall with `IORING_REGISTER_FILES` — the caller supplies an array of file descriptors, and the kernel pre-resolves each one into its internal `struct file*` once, storing the resolved references in a fixed table attached to the ring. From then on, any operation that sets `IOSQE_FIXED_FILE` and supplies an index into that array, instead of a raw fd, skips the normal per-call fd-table lookup and reference-counting churn entirely.

**Why/where it's used here**: called once at setup time for both the global send and global receive contexts, registering the TCP, TCP6, ICMP, and ICMPv6 sockets in a single call. On success, the resulting fixed indices (`SEND_SOCK_FIXED_IDX`, `ctx->tcp_fixed_idx`, `ctx->icmp_fixed_idx`, and so on, assigned sequentially as each socket is registered) are what the rest of the send/receive code addresses instead of raw fds; on failure, the code logs `strerror(-reg_ret)` and falls back to the raw-fd path automatically for that context, with `g_send_fixed_file_active`/`fixed_files_active` tracking which mode is currently in effect.

#### `io_uring_sq_ready`

**Signature**:
```c
unsigned io_uring_sq_ready(const struct io_uring *ring);
```

| Parameter | Meaning |
|---|---|
| `ring` | the io_uring instance to inspect (read-only, no kernel round-trip) |

**Kernel mechanism**: a purely userspace computation — reads the SQ ring's tail and the kernel-visible head pointer (both in shared memory) and returns the difference: how many SQEs have been written by the application but not yet consumed/started by the kernel. No syscall.

**Why/where it's used here**: used in the send loop to decide whether to submit-and-wait for backpressure relief versus continuing to batch more sends before flushing — checked alongside a `will_block` condition to decide the right moment to call `io_uring_submit_and_wait_timeout` instead of a plain non-blocking `io_uring_submit`, so the sender neither submits one packet at a time (wasteful, defeating the entire batching rationale from 1.5) nor lets an unbounded queue build up before ever checking on completions (risking SQ exhaustion and repeated `nullptr` returns from `io_uring_get_sqe`).

---

## 3. Execution order: the outer frame

This is the actual serial sequence, as the program runs it, for the primary frame (`GlobalSendCtx`/`GlobalRecvCtx`). Every call named below is explained in full in Part 2, and every mechanism it relies on is explained in Part 1 — this section is purely about the *order* things happen in, not what each step does internally.

### 3.1 Stage 1 — Ring creation (once, at startup)

```
io_uring_queue_init_params     # attempted first if SQPOLL requested/thresholded (+ ATTACH_WQ)
      |   (on failure, retry without ATTACH_WQ; on failure again, fall through)
      v
io_uring_queue_init             # fallback: plain ring, IORING_SETUP_COOP_TASKRUN
      |
      v
io_uring_register_files         # register TCP/TCP6/ICMP/ICMPv6 sockets as fixed indices
```
Both the send ring and the receive ring go through this stage independently, each negotiating SQPOLL/ATTACH_WQ on its own, and each registering its own set of sockets.

### 3.2 Stage 2 — Arming the receive ring (once, before the reader loop starts)

Before the receive-reader thread's main loop ever runs, every pre-allocated receive slot across all four socket types must have an operation already in flight against it — otherwise the very first replies to arrive would have nowhere to land. For every slot (TCP, ICMP, TCP6, ICMPv6):

```
io_uring_get_sqe
io_uring_prep_recvmsg           # targets the fixed index if registration succeeded
io_uring_sqe_set_flags          # IOSQE_FIXED_FILE, if applicable
io_uring_sqe_set_data64         # slot index (+ type flag)
      :  (repeat for every slot across all four socket types)
io_uring_submit                 # flush all initial recv arms in one call
```

### 3.3 Stage 3 — Send loop (per batch of outgoing packets)

```
for each packet in the batch:
    io_uring_get_sqe
    io_uring_prep_sendmsg
    io_uring_sqe_set_flags      # IOSQE_FIXED_FILE, if applicable
    io_uring_sqe_set_data       # raw PacketBufferPool buffer pointer

io_uring_sq_ready               # check pending-but-unsubmitted count
      |
      +-- SQ has room / not blocking yet --> io_uring_submit
      +-- SQ full / about to block         --> io_uring_submit_and_wait_timeout
```

### 3.4 Stage 4 — Receive loop (continuous, on its own dedicated thread)

This is the steady-state loop that runs for the entire duration of a scan, repeating indefinitely until shutdown:

```
io_uring_submit_and_wait_min_timeout    # block for >=8 CQEs or 50ms/settle-time
      |
      v
first CQE:  io_uring_cqe_get_data64  -->  io_uring_cqe_seen
      |
      v
loop:  io_uring_peek_batch_cqe  -->  io_uring_cqe_get_data64 (per entry)  -->  io_uring_cq_advance (per chunk)
      |                              (repeat until batch full at 256, or ring drained)
      v
dispatch batch to per-target queues
      |
      +-- target has a waiting idle ring --> io_uring_get_sqe --> io_uring_prep_msg_ring
      |                                      --> io_uring_sqe_set_data64(WAKE_ACK_FLAG) --> io_uring_submit
      v
re-arm every slot consumed this round:
    io_uring_get_sqe --> io_uring_prep_recvmsg --> io_uring_sqe_set_flags --> io_uring_sqe_set_data64
      |
      v
(loop back to io_uring_submit_and_wait_min_timeout)
```

Note that Stage 2 and the "re-arm" step at the bottom of this loop are the exact same operation sequence — Stage 2 is simply this loop's re-arm step run once, up front, against every slot, before the first wait.

### 3.5 Stage 5 — Shutdown (once, on scan completion or signal)

```
for each outstanding tagged recv operation:
    io_uring_get_sqe
    io_uring_prep_cancel64      # IORING_ASYNC_CANCEL_ANY
    io_uring_sqe_set_data64(0)  # don't care about this CQE's payload
io_uring_submit
      |
      v
io_uring_queue_exit             # send ring and receive ring, each torn down independently
```

### 3.6 Secondary frame notes

- **ARP ring** (arp_handler.cpp): `io_uring_queue_init` -> per-request `io_uring_get_sqe` + `io_uring_prep_sendto` (request) / `io_uring_prep_recvmsg` (reply) + `io_uring_sqe_set_data` + `io_uring_submit` -> `io_uring_wait_cqe`/`io_uring_wait_cqe_timeout` + `io_uring_for_each_cqe` to drain -> `io_uring_queue_exit`. This frame never registers files and never uses SQPOLL — ARP traffic volume is orders of magnitude lower than the raw scan engine's, so the fixed-cost setup for those optimizations isn't worth paying.
- **`-sV` reactor shard rings** (async_io.cpp): `io_uring_queue_init`/`_params` -> `io_uring_get_sqe` + `io_uring_prep_sendmsg`/`io_uring_prep_recvmsg` + `io_uring_sqe_set_data64` (`TAG_SEND_HI`/`TAG_RECV_HI`) + `io_uring_submit` -> `io_uring_wait_cqe_timeout`/`io_uring_peek_batch_cqe` + `io_uring_cqe_get_data64` + `io_uring_cqe_seen` -> on shutdown, `io_uring_prep_cancel64` (`TAG_RECV_HI`, `IORING_ASYNC_CANCEL_ANY`) + `io_uring_submit` -> `io_uring_queue_exit`, driven by the RAII `UringGuard` destructor rather than an explicit call site. Each shard is its own independent ring, one per epoll-shard worker thread in the `-sV` reactor, following the same shape as the primary frame but scoped to that shard's own subset of in-flight probe connections.

---

## 4. Worked example: one packet's complete round trip

Everything above has been organized by function and by stage. This section instead follows a single SYN probe from the moment it's constructed to the moment its buffer is released, naming every io_uring call it touches along the way, in order — a concrete thread through the abstractions above.

### 4.1 The packet is constructed

Before any io_uring call happens at all, `build_packet` (scan.cpp) has already written a complete IPv4 header and TCP SYN segment into a buffer acquired from `PacketBufferPool::acquire()` (§7.4 of the main documentation). This buffer is plain heap memory at this point — io_uring has not been involved yet, and won't be until the packet is actually handed to the send path.

### 4.2 Entering the send loop

`send_tcp_packets` is holding a batch of these constructed packets, one of which is our SYN probe. For this specific packet:

1. `io_uring_get_sqe(&send_ring)` — reserves the next free SQE slot in the global send ring. This is a pure memory operation (1.5, step 1); no syscall has happened yet for this packet.
2. `io_uring_prep_sendmsg(sqe, fd_or_fixed_idx, &msghdr, 0)` — the SQE is filled in with `IORING_OP_SENDMSG`, targeting either `SEND_SOCK_FIXED_IDX` (if `io_uring_register_files` succeeded for this context) or the raw TCP socket fd, and a `msghdr` pointing at our packet's buffer and its destination `sockaddr_in`.
3. `io_uring_sqe_set_flags(sqe, IOSQE_FIXED_FILE)` — set only if the fixed-file path is active for this context; if not, this call is skipped entirely and the raw fd from step 2 is used as-is.
4. `io_uring_sqe_set_data(sqe, buffer_ptr)` — the buffer pointer itself, not an index, is attached as this SQE's `user_data`. This is the critical step that lets the send-completion side (4.4) identify this exact buffer later without any separate bookkeeping.

At this point, our packet's SQE is fully described and sitting in the shared SQ ring's memory — still no syscall.

### 4.3 Submission

Once the whole batch (which may include many other packets alongside ours, each having gone through the same four steps) has been queued, `io_uring_sq_ready` is checked; assuming the SQ isn't already backed up, `io_uring_submit(&send_ring)` is called exactly once for the entire batch. This is the first syscall our packet has cost the program — and it's shared across every other packet in the same batch, not paid individually.

Underneath, `io_uring_submit` performs `io_uring_enter(send_ring_fd, N, 0, 0)`, where `N` is the number of new SQEs since the last submission (1.4) — the kernel acknowledges all of them, including our SYN probe's SQE, and begins actually transmitting them, asynchronously, from kernel context.

### 4.4 The send completes

At some point after the kernel has actually written our packet's bytes out to the network (a process our application thread isn't blocked waiting for), the kernel produces a CQE for this operation: `user_data` set to the exact buffer pointer from 4.2 step 4, `res` set to the number of bytes sent (or a negative errno on failure, e.g. `-ENETUNREACH`). This CQE sits in the CQ ring until the application gets around to reading it — the send side of this codebase drains its own completions with the single-CQE wait/peek calls (2.5) rather than the batched receive-loop machinery, since send completions aren't time-critical the way incoming replies are: `io_uring_cqe_get_data(cqe)` recovers the buffer pointer, the buffer is released back to `PacketBufferPool`, and `io_uring_cqe_seen(&send_ring, cqe)` marks the slot consumed.

Our packet's involvement with the *send* ring ends here. Everything from this point forward concerns the *reply*, on the completely separate global receive ring.

### 4.5 The reply arrives

Independently of all of the above, the global receive ring already has a `recvmsg` operation permanently in flight against the TCP socket's receive slot — armed during Stage 2 (3.2) before the scan even started, and re-armed after every previous completion on that slot (Stage 4, 3.4). When the target's SYN/ACK (or RST, or nothing at all, or an ICMP unreachable on a different socket) arrives on the wire, the kernel's networking stack delivers it to that already-posted `recvmsg` operation, which then completes: the kernel writes the reply's bytes into the slot's pre-allocated buffer, the sender's address into the slot's `msghdr`, the `SO_TIMESTAMP` kernel receive timestamp into the slot's ancillary data, and produces a CQE with `user_data` set to that slot's tag (its index, OR'd with a type flag — `set_data64`, not `set_data`, per the important distinction noted in 2.3).

### 4.6 The receive-reader thread processes it

The dedicated receive-reader thread is asleep in `io_uring_submit_and_wait_min_timeout`, waiting for at least 8 completions or 50ms (3.4). Assuming our reply is the one that satisfies that wait (or arrives bundled with others in the same wakeup):

1. The wait call returns, handing back the first CQE. `io_uring_cqe_get_data64(cqe)` recovers our slot's tag; `io_uring_cqe_seen` marks it consumed.
2. `io_uring_peek_batch_cqe` drains any further already-ready completions from the same wakeup, each processed the same way, with `io_uring_cq_advance` marking each chunk consumed in bulk.
3. Using the recovered slot tag, the reader reads the actual reply bytes and sender address out of that slot's buffer — the buffer itself was never touched by any io_uring call directly; io_uring only ever moved the *tag* through the CQE, and the tag is what tells the reader where to look.
4. The parsed reply is matched, via its source IP/port, to the specific target it belongs to, and handed off to that target's per-host processing logic — this is application-level dispatch, not an io_uring operation.

### 4.7 Waking the target's scan loop, if it was idle

If the specific host our SYN probe was sent to had its own worker thread blocked waiting on a per-target idle ring for exactly this reply (rather than actively polling), the receive-reader now issues the cross-ring wake described in 1.11: `io_uring_get_sqe` on that target's idle ring, `io_uring_prep_msg_ring` targeting it, `io_uring_sqe_set_data64(WAKE_ACK_FLAG)`, and `io_uring_submit`. The target's own thread, itself blocked in a wait call on its idle ring, wakes up exactly as if a real I/O completion had landed, and proceeds to classify the port state (`process_response`, §7.19 of the main documentation) using the parsed reply data from 4.6.

### 4.8 The slot is re-armed

Before the receive-reader loop goes back to sleep, every slot that was consumed this round — including the one our SYN probe's reply used — gets a fresh `recvmsg` operation posted against it: `io_uring_get_sqe`, `io_uring_prep_recvmsg`, `io_uring_sqe_set_flags`, `io_uring_sqe_set_data64` with that same slot's tag, ready to catch the *next* reply that happens to land in that slot — which, on a busy scan, might belong to an entirely different target than ours. The slot itself is a bounded, reused resource; our specific SYN probe's involvement with the system ends here, having touched exactly the sequence of calls traced above, each one explained in full in Part 2 and grounded in the raw mechanics of Part 1.

---

## 5. Frequently asked questions

**Q: Why does the send path use a real pointer (`set_data`) while the receive path uses an integer tag (`set_data64`)? Isn't that inconsistent?**
A: No — it reflects a genuine difference in what each side needs to recover. A send operation is transient: a specific buffer, sent once, and never needed again in that form after the send completes — recovering the exact buffer object directly via a pointer is the simplest possible mechanism, with nothing else to look up. A receive operation, by contrast, targets one of a small, fixed, pre-allocated set of slots that get reused indefinitely for the life of the scan — an integer index into that fixed set is cheaper to generate, tag, and compare than a pointer would be, and it additionally allows packing a type flag into unused high bits of the same integer (TCP vs TCP6 vs ICMP vs ICMPv6 vs wake-ack) without needing a second field. Using a pointer on the receive side would work, but would be solving a problem ("distinguish a fixed small set of slots") with a tool sized for a different, harder problem ("identify one of an unbounded number of independent objects").

**Q: What happens if `io_uring_get_sqe` returns `nullptr` in the middle of preparing a batch?**
A: It means the SQ ring is currently full — there are more not-yet-submitted SQEs already queued than the ring has room for. This codebase's response depends on context: in the send loop, it's a signal to stop queuing and submit (or submit-and-wait) what's already prepared, freeing SQ room as the kernel starts consuming those entries; in the receive-slot re-arm loop, the specific slot that couldn't get a fresh SQE is simply skipped for this pass and picked up on the next iteration, since that slot will naturally get another chance the next time the reader loop runs.

**Q: Does SQPOLL mean the application never calls `io_uring_enter`/`io_uring_submit` at all?**
A: Not quite, and this codebase deliberately doesn't rely on that. SQPOLL means the *requirement* to call it for submission purposes is relaxed — the kernel poller thread will eventually notice new SQEs on its own polling cadence even with zero application-side submit calls. But "eventually, on its own cadence" is a weaker guarantee than "as soon as the application asks," so this codebase still calls `io_uring_submit` explicitly after each batch even under SQPOLL, trading away part of SQPOLL's theoretical maximum syscall savings for more predictable, prompt pickup latency.

**Q: Why is the completion side allowed to batch up to 256 entries, but the wait call only requires a minimum of 8?**
A: These are two different, complementary numbers serving different purposes. The minimum of 8 (`wait_nr` in `io_uring_submit_and_wait_min_timeout`) is the threshold for the *blocking* part of the wait to return — the thread won't be woken for fewer than 8 completions (barring the 50ms timeout override). The maximum of 256 is a separate, purely local cap on how many completions the subsequent `peek_batch_cqe` loop will harvest from the ring *after* that wait returns, in case many more than 8 happened to already be sitting there — it's an upper bound on batch-processing size, not a wait condition. The two numbers aren't required to match, and using different values in each direction is what lets the loop wake up reasonably promptly (small minimum) while still being able to absorb a much larger burst if one happens to be available (large maximum) in the very same wakeup.

**Q: Could this program have used `io_uring_prep_send`/`io_uring_prep_recv` (the simpler, non-`msg` variants) instead of `sendmsg`/`recvmsg`?**
A: Not without losing functionality it actually depends on. The plain `send`/`recv` opcodes operate on a flat buffer with an implicit destination (for a connected socket) and no ancillary control-message channel — but this program's raw sockets are not connected to a single peer (a raw TCP/ICMP socket used across many different scan targets has no single "the" peer), so the explicit per-call destination address that only `sendto`/`sendmsg` provide is required on the send side, and the `SO_TIMESTAMP` kernel receive-timestamp data that only `recvmsg`'s ancillary-data channel exposes is required on the receive side for the RTT measurement described in the main documentation's §7.14. `sendmsg`/`recvmsg` were not an arbitrary choice among equivalent options; they were the only opcodes in the family that expose both capabilities this program actually needs.

**Q: What actually happens to a CQE the application never calls `cqe_seen`/`cq_advance` on?**
A: Nothing happens to the CQE's *contents* — they remain readable, and rereading the same unconsumed slot will show the same data every time. What changes is that the CQ ring's head pointer never advances past that slot, which means, once the ring's write position wraps back around to that same physical slot, the kernel has nowhere new to write the *next* completion that would naturally land there — from the kernel's perspective, that ring position is still "owned" by the unconsumed old entry. In practice this doesn't crash anything immediately; it manifests as completions silently failing to appear once the ring has cycled through its full depth's worth of unconsumed entries, which is exactly why every wait/peek call in this codebase is unconditionally paired with a `seen`/`advance` call before any other processing continues.

**Q: Why does the ARP ring never bother with SQPOLL or registered files, when the main scan engine uses both?**
A: Both optimizations exist specifically to reduce *per-operation* overhead at *high operation volume* — SQPOLL removes a submission syscall that would otherwise be paid many times per second, and registered files remove an fd-table lookup that would otherwise be paid on every single operation. ARP resolution, even for a large subnet scan, involves at most a few hundred requests total, resolved once at the start of a scan rather than continuously for its duration — the fixed setup cost of negotiating SQPOLL (including its fallback chain) or registering files would, at that volume, cost more than it could possibly save. The main scan engine's raw-packet traffic, by contrast, can run into the tens of thousands of operations per second, which is exactly the regime where both optimizations start paying for themselves.

**Q: Could the batch-drain loop in the receive-reader thread ever fail to keep up, and what happens if it does?**
A: Yes, in principle — if replies arrive faster than the reader thread can drain and dispatch them, the CQ ring's built-in headroom (1.16, sized larger than the SQ by default) absorbs the burst, but if that headroom is also exhausted, the kernel has no choice but to report an overflow condition rather than silently drop data — this shows up as the ring's overflow counter incrementing and, on some kernel versions, a flag set on subsequent CQEs indicating that some completions were lost. This codebase's defense against reaching that state at all is architectural rather than reactive: the 256-entry batch cap combined with the 8-completion/50ms wait tuning is chosen specifically to keep the reader thread's wake-process-rearm cycle fast enough, under realistic scan rates, that the CQ ring's headroom is never seriously threatened — the pacing/rate-limiting controls described in the main documentation's §14 exist partly for this reason too, letting an operator deliberately slow the send side down if the receive side ever needs more breathing room on a particularly resource-constrained host.

A: They differ in who controls consumption. `io_uring_peek_batch_cqe` is a self-contained function call: hand it a buffer and a maximum count, and it copies pointers to that many available CQEs into your array and returns how many it found — the caller then decides separately, afterward, how many to mark consumed (typically via `io_uring_cq_advance`). `io_uring_for_each_cqe` is a macro that expands into an inline loop body at the call site, iterating live over the ring's current contents without copying anything into a separate array first, and it's the caller's own loop body — not a returned array — that inspects each entry. This codebase uses `peek_batch_cqe` where it wants a bounded, sized batch to hand off to further processing as a unit (the global receive-reader loop, working toward its 256-entry cap), and `for_each_cqe` where it wants to sweep and inspect whatever happens to be in the ring right now without pre-committing to a maximum batch size (the ARP receive-drain path, where completion volume is small enough that an unbounded sweep is safe).

**Q: If `io_uring_submit_and_wait_min_timeout` already submits and waits in one call, why does the codebase ever call plain `io_uring_submit` separately in the same subsystem?**
A: They're used at different points in the lifecycle for different reasons, not as redundant alternatives to each other. `io_uring_submit_and_wait_min_timeout` is the receive-reader's *steady-state* wait — it's called once per iteration of the main loop, after the previous iteration's re-arm SQEs have already been queued, and its whole job is "flush those and then wait for replies." Plain `io_uring_submit` is used at other moments where submitting needs to happen but waiting would be actively wrong — most notably the initial arming pass in Stage 2 (3.2), which must flush every slot's first `recvmsg` operation *before* the reader loop's first wait call, and the cross-ring wake path in Stage 4, which needs its `prep_msg_ring` operation flushed promptly but has no completion of its own worth waiting for on this ring. Each call site uses the specific submit/wait combination its position in the lifecycle actually calls for.

---

## 6. Kernel-version dependencies and graceful degradation

io_uring's feature surface grew substantially across kernel releases after its 5.1 introduction, and several of the calls and flags this codebase uses were not available on day one — which is precisely why the codebase treats so many of them as *attempted, with a fallback* rather than *required*. This section lists, feature by feature, roughly when each became available and how this codebase behaves on a kernel that predates it, so the fallback chains described throughout Part 2 and Part 3 can be understood as targeted at real version gaps rather than defensive programming against a hypothetical.

- **Base io_uring (`io_uring_setup`/`io_uring_enter`, plain SQ/CQ rings)** — available from Linux 5.1 onward. This is the floor this entire program assumes; on anything older, `io_uring_queue_init` itself fails and every ring-dependent subsystem in the codebase falls back to its non-uring path (`sendmsg` directly, for the send side, per the "Fallback send path if io_uring is unavailable" feature noted in the main documentation's §3).

- **`IORING_SETUP_SQPOLL`** — available from 5.1, but its early behavior required elevated privileges (`CAP_SYS_ADMIN`) that were relaxed in later kernels (5.11) to allow unprivileged use under certain conditions. This is one concrete reason this codebase's SQPOLL setup treats failure as expected and recoverable rather than fatal — a kernel or container/namespace configuration that restricts SQPOLL will make `io_uring_queue_init_params` fail with an `-EPERM`-class error, which the fallback chain (1.7, and the three-stage sequence in Part 2's `io_uring_queue_init_params` section) simply treats the same as any other SQPOLL setup failure: fall back to plain `SQPOLL` without `ATTACH_WQ`, then to no SQPOLL at all.

- **`IORING_SETUP_ATTACH_WQ`** — available from 5.6 onward. On a 5.1–5.5 kernel, requesting this flag would fail even if plain SQPOLL itself would have succeeded, which is exactly the scenario the fallback chain's middle stage (retry SQPOLL alone, without ATTACH_WQ) is designed to recover from.

- **`IORING_SETUP_COOP_TASKRUN`** — available from 5.19 onward; on earlier kernels the flag is simply unrecognized. This codebase passes it unconditionally on the `io_uring_queue_init` fallback path; on a kernel old enough not to recognize it, the setup call itself would need to omit it to succeed — the practical implication is that this specific scheduling optimization is a bonus available on sufficiently recent kernels, not a hard requirement, and its absence doesn't change correctness, only how completion-related task work gets scheduled relative to the submitting thread.

- **`io_uring_prep_msg_ring` / `IORING_OP_MSG_RING`** — available from 5.18 onward. This is the newest primitive this codebase depends on, and the one with the narrowest deployment window historically — a scan running on a kernel older than 5.18 would not be able to use the cross-ring idle-wake mechanism described in 1.11 and 4.7 at all. (The codebase's per-target idle-ring wake path is a performance/latency optimization for that specific wake, not a correctness requirement for the scan to function — the underlying reply data is still captured and dispatched via the ordinary batch-drain path regardless of whether the wake message itself could be delivered.)

- **`IORING_ASYNC_CANCEL_ANY`** (used with `io_uring_prep_cancel64`) — available from 5.19 onward; earlier kernels supported cancellation only by exact `user_data` match, not the wildcard "any in-flight operation" mode. On a kernel predating this flag, a bulk-cancel-everything call using it would fail, meaning the shutdown-drain sequence (Stage 5, 3.5) would need to fall back to cancelling by exact tag, one operation at a time, rather than in a single bulk call — a slower but still correct shutdown path.

- **`io_uring_register_files` / `IORING_REGISTER_FILES`** — available from the earliest 5.1 io_uring implementation, one of the original registration mechanisms alongside registered buffers, so this one carries essentially no version-gap risk on any kernel modern enough to have io_uring at all.

- **Fixed-file addressing (`IOSQE_FIXED_FILE`)** — likewise present from 5.1 onward, alongside file registration itself, since the two features were introduced together as a pair.

The overall shape this produces across the codebase: the *oldest* features (plain rings, file registration, fixed-file addressing) are treated as safe to assume once io_uring exists at all; the *newer* features (SQPOLL, and especially ATTACH_WQ and MSG_RING) are each wrapped in their own explicit attempt-then-fall-back logic, layered so that a kernel supporting fewer of them simply lands on a correspondingly earlier stage of each fallback chain, rather than failing the scan outright. This is the practical reason the fallback chains in Part 2 look as granular as they do — each stage boundary corresponds to a real kernel-version feature boundary, not an arbitrary retry policy.

---

## 7. Summary reference table

A single consolidated view of every function covered above: which ring-lifecycle stage it belongs to, whether it involves a syscall, and which side of the send/receive split (or neither) it's used on in the primary frame.

| Function | Stage | Syscall? | Primary-frame usage |
|---|---|---|---|
| `io_uring_queue_init` | Creation | Yes (`io_uring_setup`) | Both rings, fallback path |
| `io_uring_queue_init_params` | Creation | Yes (`io_uring_setup`) | Both rings, SQPOLL path |
| `io_uring_queue_exit` | Teardown | Yes (`munmap`+`close`) | Both rings |
| `io_uring_register_files` | Creation | Yes (`io_uring_register`) | Both rings, once each |
| `io_uring_get_sqe` | Preparation | No | Send + receive (every operation) |
| `io_uring_prep_sendto` | Preparation | No | ARP frame only |
| `io_uring_prep_sendmsg` | Preparation | No | Send side |
| `io_uring_prep_recvmsg` | Preparation | No | Receive side |
| `io_uring_prep_cancel64` | Shutdown | No (prep only; submitted later) | Both rings, at teardown |
| `io_uring_prep_msg_ring` | Cross-ring wake | No (prep only) | Receive-reader thread |
| `io_uring_sqe_set_data` | Preparation | No | Send side (buffer pointer) |
| `io_uring_sqe_set_data64` | Preparation | No | Receive side (slot tag) |
| `io_uring_sqe_set_flags` | Preparation | No | Both, when fixed-file active |
| `io_uring_submit` | Submission | Yes (`io_uring_enter`) | Both, general flush |
| `io_uring_submit_and_wait_timeout` | Submission+Wait | Yes (`io_uring_enter`) | Send side, backpressure |
| `io_uring_submit_and_wait_min_timeout` | Submission+Wait | Yes (`io_uring_enter`) | Receive-reader main loop |
| `io_uring_wait_cqe` | Completion wait | Yes (`io_uring_enter`) | ARP / low-volume paths |
| `io_uring_wait_cqe_timeout` | Completion wait | Yes (`io_uring_enter`) | ARP / discovery / bounded waits |
| `io_uring_peek_cqe` | Completion check | No | Ring-drain-before-teardown |
| `io_uring_peek_batch_cqe` | Completion check | No | Receive-reader batch harvest |
| `io_uring_cqe_seen` | Completion ack | No | Paired with every single-CQE wait |
| `io_uring_cqe_get_data` | Completion read | No | Send-completion buffer recovery |
| `io_uring_cqe_get_data64` | Completion read | No | Receive-completion slot/type recovery |
| `io_uring_for_each_cqe` | Completion iterate | No | ARP receive-drain loop |
| `io_uring_cq_advance` | Completion ack (bulk) | No | Receive-reader batch harvest |
| `io_uring_sq_ready` | Introspection | No | Send-loop backpressure check |

This table is a index into Part 2, not a substitute for it — every "No" in the syscall column still relies on the memory-ordering guarantees explained in 1.15 to be safe without a syscall, and every row's "primary-frame usage" is explained in full, with exact call ordering, in Part 3.

---

## Closing note

Every mechanism described above — the shared ring buffers, the memory-ordering guarantees that make them safe without locks, the syscall-batching model, SQPOLL's kernel-side polling thread, registered files, and the cross-ring wake primitive — exists in the Linux kernel independently of this program; none of it was designed for a network scanner specifically. What this document has tried to show is how a program with a genuinely good fit for io_uring's design (many small, independent, high-volume I/O operations, with results that can tolerate being processed in batches rather than instantly) ends up using nearly the entire breadth of the API's lifecycle: ring creation with graceful multi-stage fallback across kernel-version gaps (Part 6), careful buffer/tag bookkeeping across the send/receive asymmetry (2.3, 4.2–4.8), backpressure-aware batching on both submission and completion (1.18, 3.3–3.4), and even one of io_uring's newer, less commonly used primitives — cross-ring messaging — applied to a real cross-thread synchronization problem (1.11, 4.7) rather than left unused. Reading Part 1 once is enough to make every subsequent function reference, execution-order diagram, and FAQ answer in this document self-explanatory without needing to consult outside sources.

This document covers exactly the 26 liburing functions confirmed in use in this codebase, at the depth needed to explain not just what each one returns but why the kernel behaves the way it does underneath it. It deliberately does not cover io_uring features the codebase doesn't use — registered buffers, provided buffers, multishot accept/receive, splice/tee operations, IOPOLL-driven storage I/O, or the newer zero-copy send path — beyond naming them for contrast where doing so clarifies a design choice this codebase did make (1.8, 1.12). A reader who has followed Part 1 through Part 7 should be able to look at any `io_uring_*` call anywhere in this codebase's source and know, without further lookup, what it does to the kernel, why that call was the right one for its position in the program, and what would happen if it were removed or reordered.

Quick index of where each major concept lives, for future reference:

- Ring buffer mechanics and memory layout: 1.2, 1.15, 1.17
- Why a syscall is needed at all, and how rarely: 1.4, 1.18
- SQPOLL and its kernel-thread trade-off: 1.7, 6
- Registered files and the fixed-index optimization: 1.9, 2.6
- Tagging and completion correlation: 1.3, 2.3, 5
- Cancellation and safe teardown: 1.10, 2.2, 3.5
- Cross-ring wake mechanism: 1.11, 2.2, 4.7
- The exact, real order everything runs in: Part 3
- One packet followed start to finish: Part 4
