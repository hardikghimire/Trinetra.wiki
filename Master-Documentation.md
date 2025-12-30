# System-level I/O — Quick Reference

A short, well-formatted summary of common operating-system level I/O concepts.

---

## What is I/O (Input / Output)?
I/O refers to any operation that moves data into or out of a process. Common examples:
- Reading/writing files (disk)
- Sending/receiving network data
- Mouse / keyboard input
- Display output

In general, I/O is any operation that takes input and produces output (often involving devices or other processes outside the CPU).

---

## What is mmap (memory mapping)?
`mmap` maps a file (or other object) into a process's virtual address space. It lets a program access file data like regular memory, which can improve performance by:
- Eliminating explicit data copies between kernel and user buffers
- Allowing the kernel to page file data in/out on demand
- Enabling efficient sharing of memory between processes

Example (POSIX-style):
```c
void *addr = mmap(NULL, length, PROT_READ, MAP_PRIVATE, fd, 0);
```

---

## Blocking vs Non-blocking I/O

- Blocking I/O  
  The calling thread/process waits until the operation completes. Example: a `read()` that blocks until data arrives. This is simple but can be inefficient for long-latency operations.

- Non-blocking I/O  
  The call returns immediately. If data isn’t ready, the operation returns an error (or a special result like `EAGAIN`/`EWOULDBLOCK`) and the program can do other work and try again later. Often used with polling or event loops.

---

## Synchronous vs Asynchronous I/O

- Synchronous I/O  
  The program issues an operation and waits for each operation to complete before issuing the next. Example flow:
  - Read file A → WAIT → got it → Read file B → WAIT → got it  
  This can be inefficient when many small operations are needed.

- Asynchronous I/O  
  The program issues multiple operations and gets notified when they complete (via callbacks, events, or completion ports). Example flow:
  - Issue Read A, Issue Read B → Do other work → Receive notifications when A and B are ready  
  More efficient for batching and concurrent I/O.

---

## What is a syscall (system call)?
A syscall is the mechanism for a user-space program to request services from the kernel. A syscall causes a mode switch (user → kernel → user) and has non-trivial overhead (often estimated roughly on the order of 1000–2000 CPU cycles depending on architecture and context).

Typical syscall flow:
1. User program calls `read(fd, buf, size)`
2. CPU switches from user mode → kernel mode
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
A kernel buffer is memory the kernel uses as an intermediary between fast CPU memory and slower devices. It:
- Caches frequently used data
- Batches many small writes into fewer large writes
- Prefetches data that may be needed
- Reduces the number of device-level operations

---

## Copies in typical file→network paths
Traditional file-to-network transfer may involve multiple copies:
1. Disk → Kernel buffer (COPY 1)
2. Kernel buffer → User buffer (COPY 2)
3. User buffer → Network (COPY 3)

Multiple copies waste CPU time and memory bandwidth.

---

## Zero-copy
Zero-copy refers to techniques that reduce or eliminate these intermediate copies, allowing data to move from disk to network (or similar) with fewer copies and less CPU involvement.

Goal: reduce copies (often down to a single DMA transfer) so the NIC or device can pull data directly from memory.

Two common zero-copy approaches:

1. sendfile() — file to network (Linux example)
   - Avoids copying file pages into a user-space buffer.
   - Example usage (Linux):
   ```c
   // ssize_t sendfile(int out_fd, int in_fd, off_t *offset, size_t count);
   ssize_t sent = sendfile(socket_fd, file_fd, &offset, count);
   ```
   Data path effectively: Disk -> kernel page cache -> NIC (bypassing user-space buffer copy).

2. DMA (Direct Memory Access)
   - The device (e.g., NIC) reads/writes memory directly without continuous CPU intervention.
   - CPU sets up the transfer and the device performs the memory movement, freeing CPU cycles.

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

## Summary / When to use what
- Use blocking I/O for simple programs or when latency and concurrency are not a concern.
- Use non-blocking + event-driven/asynchronous I/O in servers or programs that must handle many concurrent operations efficiently.
- Use `mmap` when you want to treat file data like memory and avoid explicit read/write calls.
- Use `sendfile` or DMA-based techniques when transferring large file data to a socket and you want to minimize copies and CPU overhead.


---


# io_uring: send/receive flows, initialization & cleanup (GitHub-ready)

This document summarizes a typical pattern for using io_uring to perform concurrent send and receive operations (two parallel flows), and explains initialization and cleanup. It is formatted for a GitHub README or repo documentation.

---

## Overview

io_uring provides very fast asynchronous I/O by sharing ring buffers between user-space and the kernel. Typical use in networking (e.g., packet send/recv or port scanning) uses:

- One SQ (submission queue) and one CQ (completion queue) per io_uring instance.
- Two concurrent logical flows in many applications:
  - SEND flow: submit outgoing packets
  - RECEIVE flow: post recv buffers for incoming packets
- The kernel processes submissions and posts completions into the CQ.
- The application polls or waits for completions, processes them, and re-arms/send more requests as needed.

---

## High-level diagram

```
                    ┌─────────────────────────────────────────────────────────┐
                    │                    SETUP PHASE                          │
                    │  io_uring_queue_init()  ← Create RINGS                  │
                    │  1. SEND Ring: For OUTGOING packets                     │
                    │  2. RECEIVE Ring: For INCOMING packets                  │
                    │  (Both rings work in PARALLEL)                          │
                    └─────────────────┬───────────────────────────────────────┘
                                      │
                        ╔═════════════╪════════════════════════════════════════╗
                        ║  TWO PARALLEL FLOWS (Both Active Simultaneously)     ║
                        ╠══════════════════════════════════════════════════════╣
                        ║  ╭─────────────────╮       ╭─────────────────╮       ║
                        ║  │   SEND FLOW     │       │  RECEIVE FLOW   │       ║
                        ║  │  (OUTGOING)     │       │  (INCOMING)     │       ║
                        ║  ╞═════════════════╡       ╞═════════════════╡       ║
                        ║  │ 1. get_sqe()    │       │ 1. get_sqe()    │       ║
                        ║  │    ↓            │       │    ↓            │       ║
                        ║  │ 2. prep_sendmsg │       │ 2. prep_recvmsg │       ║
                        ║  │    or sendto()  │       │                 │       ║
                        ║  │    ↓            │       │    ↓            │       ║
                        ║  │ 3. sqe_set_data │       │ 3. sqe_set_data │       ║
                        ║  │    Attach packet│       │ Attach buffer   │       ║
                        ║  │    buffer       │       │ for replies     │       ║
                        ║  │    ↓            │       │    ↓            │       ║
                        ║  │ 4. submit()     │       │ 4. submit()     │       ║
                        ║  │ "Send packets!" │       │"Listen!"        │       ║
                        ║  ╰───────┬─────────╯       ╰────────┬────────╯       ║
                        ║          │                           │               ║
                        ║          └─────┬─────────────────┬───┘               ║
                        ╚════════════════│═════════════════│═══════════════════╝
                                         │                 │
                                         ▼                 ▼
                        ┌─────────────────────────────────────────────────────┐
                        │         KERNEL PROCESSES BOTH REQUESTS             │
                        │  • SEND: Transmits packets to network              │
                        │  • RECEIVE: Waits for incoming packets             │
                        │  → Stores results in COMPLETION QUEUE (CQ)         │
                        └─────────────────────────────────────────────────────┘
                                         │                 │
                        ┌────────────────▼─────────────────▼─────────────────┐
                        │         COMPLETION PROCESSING (for BOTH)           │
                        │  ╭───────────────────────────────────────────────╮ │
                        │  │ Check EITHER ring for completions:            │ │
                        │  │                                               │ │
                        │  │  OPTION A: POLLING (FASTER - Your choice)     │ │
                        │  │     io_uring_peek_cqe(&ring, &cqe)            │ │
                        │  │     "Check if work done"                      │ │
                        │  │                                               │ │
                        │  │  OPTION B: WAITING (EFFICIENT - Fallback)     │ │
                        │  │     io_uring_wait_cqe_timeout(&ring, &cqe,    │ │
                        │  │                         timeout)              │ │
                        │  │     "Sleep until work done or timeout"        │ │
                        │  ╰────────────────────────┬──────────────────────╯ │
                        │                           ↓                        │
                        │  ╭───────────────────────────────────────────────╮ │
                        │  │  For EACH completion found:                   │ │
                        │  │                                               │ │
                        │  │  1. io_uring_cqe_get_data(cqe)                │ │
                        │  │     → Get buffer/data you attached earlier    │ │
                        │  │                                               │ │
                        │  │  2. Process based on ring type:               │ │
                        │  │     • SEND completion: Packet sent status     │ │
                        │  │     • RECEIVE completion: Received packet     │ │
                        │  │                                               │ │
                        │  │  3. io_uring_cqe_seen(&ring, cqe)             │ │
                        │  │     → Mark completion as processed            │ │
                        │  │     → Free CQ slot for new completions        │ │
                        │  ╰───────────────────────────────────────────────╯ │
                        └────────────────────────────────────────────────────┘
                                         │                 │
                        ┌────────────────▼─────────────────▼─────────────────┐
                        │         CONTINUE or CLEANUP?                       │
                        │                                                    │
                        │  ┌────────────────┐    ┌───────────────────────┐   │
                        │  │ CONTINUE       │    │ CLEANUP (when done)   │   │
                        │  │ Scanning       │    │                       │   │
                        │  │ ↓              │    │ io_uring_queue_exit() │   │
                        │  │ Go back to     │    │ • Free ring memory    │   │
                        │  │ SEND/RECEIVE   │    │ • Close ring_fd       │   │
                        │  │ flows ↑        │    │ • Release resources   │   │
                        │  └────────────────┘    └───────────────────────┘   │
                        └────────────────────────────────────────────────────┘
```

---

## Typical step-by-step usage

1. SETUP
   - Call io_uring_queue_init() to create an io_uring (SQ/CQ) pair.
   - Determine `queue_depth` based on workload (ports, threads, etc.).

2. SUBMISSION (both flows run concurrently)
   - get an SQE: `io_uring_get_sqe(&ring)`
   - prepare operation:
     - send flow: `io_uring_prep_sendmsg()` or `io_uring_prep_sendto()`
     - receive flow: `io_uring_prep_recvmsg()` or `io_uring_prep_recvfrom()`
   - attach context: `io_uring_sqe_set_data(sqe, ptr)` (store buffer/metadata)
   - submit: `io_uring_submit(&ring)`

3. COMPLETION PROCESSING
   - Poll for completed CQEs:
     - Polling: `io_uring_peek_cqe(&ring, &cqe)`
     - Waiting (blocking with timeout): `io_uring_wait_cqe_timeout(&ring, &cqe, &ts)`
   - For each CQE:
     - retrieve attached data: `io_uring_cqe_get_data(cqe)`
     - inspect `cqe->res` for result (bytes, error)
     - process accordingly (e.g., mark port open/closed)
     - mark seen: `io_uring_cqe_seen(&ring, cqe)`

4. REPEAT or CLEANUP
   - Continue submitting new SQEs while processing completions, or
   - When finished, call `io_uring_queue_exit(&ring)` to free resources and close FD.

---

## Initialization details and sizing strategy

Example code pattern (pseudocode):

- Choose queue_depth:

  - If explicit depth configured: use it.
  - Else derive from workload, e.g.:
    - queue_depth = std::min(128, std::max(32, ports.size() / 4))

- Rationale:
  - For 1000 ports → queue_depth = min(128, max(32, 250)) = 128
  - For 50 ports → queue_depth = min(128, max(32, 12)) = 32

- Example snippet from a receiver function:

```c
struct io_uring ring;
size_t queue_depth;

if (rcv_uring_depth > 0) {
    queue_depth = rcv_uring_depth;
} else {
    queue_depth = std::min<size_t>(128, std::max<size_t>(32, ports.size() / 4));
}

if (io_uring_queue_init(queue_depth, &ring, 0) < 0) {
    // handle error
}
```

---

## Memory layout explanation

- After `io_uring_queue_init()`, the SQ and CQ ring buffers are mapped into user-space memory:
  - SQ: user writes SQEs; kernel reads them
  - CQ: kernel writes CQEs; user reads them
- This shared-memory mapping avoids syscalls for every operation and gives low-latency I/O.

Physical/Logical view:

- Program Virtual Memory
  - SQ Ring Buffer (N entries) — application writes requests
  - CQ Ring Buffer (N entries) — kernel writes completions
- Kernel sees the same underlying buffers (with kernel virtual addresses) and updates its head/tail indices.

Important fields:
- ring.sq.head (user-owned index)
- ring.cq.tail (kernel-owned index)

---

## Multi-threading note

- Often each worker thread creates its own io_uring instance:
  - Thread 1: create send_ring, handle subset of targets
  - Thread 2: create send_ring, handle another subset
- Per-thread rings reduce locking and contention: each thread has its own SQ/CQ and kernel FD. Threads operate independently and can achieve better throughput with less synchronization.

---

## Cleanup

- When done, call:
  - `io_uring_queue_exit(&ring);`
  - Frees mapped memory and closes ring file descriptor.
- Always ensure outstanding operations are completed or cancelled before exit.

---


