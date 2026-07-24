# Project Tripundra — Complete, Exhaustive Documentation

Repository: hardikghimire/project-tripundra
Binary name: `shiv`
Description: Linux io_uring-based advanced network scanner — raw-socket TCP/UDP port scanning, ARP/NDP/ICMP host discovery, nmap-style service/version detection, traceroute, network-namespace traffic isolation, public-DB enrichment (Shodan/SecurityTrails), and heavy packet-crafting/evasion controls.

This document is a single authoritative reference for every feature implemented in the repository as of the current source. It supersedes earlier versions of this doc — several subsystems below (version detection, host discovery, traceroute, namespace splitting, anomaly analysis) did not exist in the original release and are documented here for the first time; a few things the original doc claimed (IPv6 unsupported, `-t`/thread-pool concurrency model) are no longer accurate and have been corrected.

---

Table of contents
1. Quick summary
2. Feature checklist (exhaustive)
3. Build & runtime quickstart
4. Permissions & safety
5. High-level architecture and data flow
6. Core components deep-dive
   - io_uring usage (raw-socket scan/discovery path)
   - The async_io Reactor (epoll-based — used by -sV, NOT io_uring)
   - moodycamel::ConcurrentQueue
   - PacketBufferPool
   - Packet lifecycle
   - ARP / NDP handling
   - State-machine handshake (-G) and the RST-blocking helper
   - Checksum manipulation strategies
   - TCP options & TFO cookie injection
   - IPv6 extension header chain builder
7. Host discovery subsystem (-sn / -sn6 / -Pn)
8. Service & version detection subsystem (-sV)
9. Traceroute subsystem (--traceroute)
10. Network-namespace traffic isolation (--split)
11. Anomaly analysis (--debug wsn / --debug ttl)
12. CLI / Options (complete list & semantics)
13. Important data structures and types (full field-level explanations)
14. File-by-file summary
15. Output formats & enrichment (Shodan/SecurityTrails integration)
16. Concurrency, thread & process model
17. Error handling, signals & emergency cleanup
18. Performance tuning (all knobs) and recommended defaults
19. Testing, debugging and capture tips
20. Security, legal, and operational considerations
21. Known limitations and recommended future work
22. Appendix: example commands and typical workflows
23. Appendix: mapping of features to implementation locations
24. Appendix: port-state determination reference

---

1 — Quick summary
`shiv` is a direct, raw-packet network scanner for Linux that leans on io_uring for asynchronous, high-throughput packet send/receive on its core scanning path. On top of the original raw TCP scan engine (multiple TCP-flag scan types, stateful handshake mode, ARP-based MAC discovery, checksum corruption experiments, custom TCP options including TFO cookie injection, IPv6 extension-header crafting, and public-DB enrichment) it now also ships:
- A full IPv4/IPv6 host-discovery layer (ICMP echo, NDP neighbor solicitation, and a raw TCP SYN "ping" fallback), all built on io_uring, used to pre-filter targets before the port scan (`-sn`, `-sn6`, `-Pn`).
- An nmap-style service/version detection engine (`-sV`) with its own PCRE2-based `nmap-service-probes`-format matcher and a completely separate, epoll-based async connect/TLS/HTTP-fingerprinting reactor (`async_io`) — this half of the tool intentionally does *not* use io_uring, since it needs a real userspace TCP/TLS stack rather than raw packets.
- A traceroute implementation (IPv4 and IPv6) with RFC 4884 MPLS label-stack extraction and best-effort GeoIP/ASN enrichment.
- A network-namespace splitting mode (`--split`) that creates an isolated macvlan + netns pair so scan traffic doesn't share the host's default routing table / conntrack state.
- A statistical anomaly-detection module for TTL and TCP-window-scaling responses (robust z-score / MAD / Shannon-entropy based), surfaced via `--debug ttl` and `--debug wsn`.

---

2 — Feature checklist (exhaustive)

- IO & performance:
  - Asynchronous I/O via io_uring for the raw-packet send/receive path (TCP/UDP scan, ARP, ICMP/NDP/SYN discovery).
  - `IORING_SETUP_SINGLE_ISSUER` used where the ring has exactly one submitting thread (icmp/NDP/SYN discovery rings), avoiding unnecessary internal locking in the kernel.
  - Configurable send/rcv io_uring depths (`--send-uring`, `--rcv-uring`), plus an explicit `--sqpoll` flag to force a kernel-side SQPOLL polling thread (eliminates the `io_uring_submit()` syscall entirely, at the cost of one dedicated CPU/kernel thread).
  - Separate, epoll-based Reactor (`async_io`) for the version-detection subsystem — a userspace TCP/TLS client with a proper connect → (TLS handshake) → send → recv state machine, timeout ladder per stage, and an adaptive-connect-timeout mechanism driven by a rolling median of observed connect RTTs.
- Packet construction:
  - Raw IPv4/IPv6 + TCP header building (IP fields: src/dst, TTL, flags, ID, DSCP/ECN, IP Security option, Router Alert option).
  - TCP fields: src/dst ports, seq/ack, tcp flags, window, urg/psh, etc.
  - TCP options: MSS, Window Scale, SACK permitted, Timestamp (TSval/TSecr), NOP padding, TCP-AO (Authentication Option, RFC 5925), MPTCP capability flag.
  - TCP Fast Open Cookie injection with multiple encodings (`len:`, `str:`, `hex:`, legacy numeric).
  - IPv6 extension-header chain builder: Hop-by-Hop Options, Destination Options, Routing header, Fragment header controls, AH (Authentication Header), ESP (Encapsulating Security Payload, header-only), Flow Label override, and an explicit `--chain`/`--stop` mechanism to control extension-header ordering and where the chain terminates.
  - Ethernet-layer controls: custom source/destination MAC, custom EtherType, 802.1Q VLAN tag or double-tag (QinQ) stack, destination multicast MAC presets (`ipv4-all`, `stp`, `lldp`, `all-nodes`), and configurable/random Ethernet padding.
  - IP fragmentation: classic offset-based fragmentation (`-f`), an MTU-driven mode that derives fragment size from a target MTU (`--mtu`), and deliberately adversarial fragment orderings for evasion/robustness testing (`--frag ofo|lap|zof` — out-of-order, overlapping, or zero-offset-fragment-last).
- Checksum manipulation:
  - Normal correct TCP checksum.
  - `--badsum` for a full invalid checksum (optional explicit 16-bit value).
  - `--prsum` for partial/varied corruption strategies (bitflip, swap, incremental, RFC1141-style, seq-tied, port-tied, etc. — see scan.cpp for the full strategy list).
- Scan types:
  - SYN (default), FIN, ACK, NULL, XMAS, WINDOW, MAIMON, CWR, ECE, URG, PSH.
  - Custom named scans: HANUMAN, KAKABHUSUNDI, GANESH, RAM, GARUD, JATAYU — each a distinct flag combination (see scan.hpp's ScanType map).
- Stateful mode (`-G`):
  - Completes the TCP 3-way handshake and performs a graceful 4-way close instead of the default probe+RST.
  - `RstBlockGuard` (netns_split.cpp) can transparently install/remove an `iptables OUTPUT` rule that drops the kernel's own outgoing RSTs for the duration of the scan, so the local TCP stack doesn't tear down the state machine's connections out from under it.
- Host discovery (new — see §7):
  - `-sn` / `-sn6`: ICMP echo (v4) or ICMP echo + NDP neighbor solicitation (v6) sweep to find live hosts before scanning ports.
  - `-Pn`: skip discovery entirely and treat every target as up.
  - A raw TCP SYN "ping" against a small fixed port set as a fallback discovery technique when ICMP is filtered.
  - All discovery paths are io_uring-driven, batched, and run independently of the port-scan send/recv rings.
- Service/version detection (new — see §8):
  - `-sV` — nmap-`nmap-service-probes`-compatible matching engine (PCRE2, with prefix-literal fast rejection and an on-demand JIT warm-up after repeated hits).
  - Raw/HTTP/HTTPS probe forcing, TLS verification with full chain + hostname checking, mTLS client-cert support, custom SNI/Host override, response save-to-file, and its own independent timeout/connect-timeout knobs.
- Traceroute (new — see §9):
  - IPv4 and IPv6 (`--traceroute`, `-6` for the v6 path), per-hop RTT over N probes, RFC 4884 MPLS label-stack decoding, reverse-DNS + GeoIP/ASN enrichment with an in-process cache.
- Network-namespace splitting (new — see §10):
  - `--split` plus `--split-ip[6]`/`--split-gw[6]`/`--split-mac`/`--split-iface`, or a system-wide default config file (`/usr/share/shiv/shiv_split.conf`).
- Anomaly analysis (new — see §11):
  - `--debug ttl` / `--debug wsn`: robust statistical scoring (median/MAD, z-score, Shannon entropy) of TTL and TCP window-scaling behavior across a scan, to surface likely-spoofed or load-balanced/anomalous responses.
- ARP:
  - Send batched ARP requests on same-subnet targets using AF_PACKET and io_uring.
  - Receive ARP replies and map IP → MAC; vendor lookup via mac-vendors.txt.
- Port specification:
  - Read ports from `ports.txt` by default; also supports `-p` (list, ranges), `--exclude-ports`.
- Target specification:
  - Single IP/domain, comma-separated list, CIDR expansion, and `-iL` file with comments and domain resolution.
  - `--trail <api-key>` integrates SecurityTrails subdomain enumeration; supports a jq-free fallback JSON parser as well as the jq-based path.
  - Optional custom DNS resolver configuration (`--dns-servers`, `--dns-servers-tls` for DNS-over-TLS) for both forward lookups and PTR (reverse) lookups, with a PTR cache to avoid repeat queries.
- Enrichment & DB:
  - Shodan InternetDB fetch for an IP (https://internetdb.shodan.io/<ip>), pretty-printed via nlohmann::json (network info, CPEs, ports, hostnames, tags, vulnerabilities).
  - SecurityTrails subdomain fetch (via curl), with request-abort tied to the scanner's global `terminate_flag` (Ctrl-C cancels in-flight HTTP calls too).
- Output:
  - Pretty console output with Unicode icons and color-coded states.
  - Grepable output mode (`--grep`).
  - Save results to `.txt`, `.xml`, `.json`, `.csv` via `-o`.
- Buffer & concurrency:
  - PacketBufferPool (thread_local buffers with a moodycamel queue) for the raw-packet path.
  - A dedicated `Reactor` with its own epoll-shard-per-thread pool for the version-detection path.
- Misc:
  - Reverse DNS lookup with a persistent PTR cache.
  - Adaptive RTT learning to tune connect timeouts (both in the raw-scan path and in the async_io Reactor).
  - Global resource tracking (raw sockets / io_uring rings / worker threads) plus `emergency_cleanup()` for signal/crash paths.
  - IP-range → provider-name lookup (AWS/Cloudflare/Akamai/Azure/DigitalOcean/Google/Alibaba/Apple/Anthropic/Googlebot/Linode/Vultr/Zscaler/Tor/Hetzner/Fastly) loaded from bundled range files.
  - A tripundra/third-eye ASCII banner and a live "typewriter" print of the Mahamrityunjaya mantra, shown when the tool is invoked with no target.

---

3 — Build & runtime quickstart (concise)
Prerequisites:
- Linux kernel with io_uring support (5.6+ minimum; `IORING_SETUP_SINGLE_ISSUER` requires a newer kernel/liburing — check liburing's changelog if that setup call fails at startup).
- g++ with C++20 (the codebase uses `std::span`), liburing dev headers, libcurl dev, nlohmann::json dev, PCRE2 dev (`libpcre2-dev`), OpenSSL dev, concurrentqueue headers.
Build:
- `./setup.sh` (as root) — detects Debian/Ubuntu or Arch, installs system deps, builds and installs liburing and concurrentqueue from source, copies bundled data files to `/usr/share/shiv/`, then builds and installs the project.
- Or manually: `make` (see the Makefile section in §14 for flags).
Run (must be root or have CAP_NET_RAW; `--split` additionally needs CAP_SYS_ADMIN for `unshare(CLONE_NEWNET)`):
- `sudo ./shiv <target> -p <ports> [options]`
Examples:
- `sudo ./shiv 192.168.1.71 -p 22,80 -o result.json`
- `sudo ./shiv 10.0.0.0/24 -p 1-1024 --send-uring 256 --rcv-uring 128`
- `sudo ./shiv scanme.example.com -p 1-1000 -sV --tls-verify`
- `sudo ./shiv 2001:db8::1 -p 22,80 --traceroute -6`

---

4 — Permissions & safety
- Raw sockets require CAP_NET_RAW or root. ARP/NDP and Ethernet-layer crafting require AF_PACKET raw sockets (same privilege).
- `--split` additionally requires CAP_SYS_ADMIN (for `unshare(CLONE_NEWNET)`) and CAP_NET_ADMIN (for the netlink calls that create the macvlan device and configure it inside the new namespace), and shells out to `iptables` for `-G`'s RST-blocking guard.
- Scanning without permission may be illegal — only test systems you're authorized to test.
- Advanced features (badsum, malformed TFO cookies, adversarial fragmentation, IPv6 extension-header abuse) can break or trigger IDS — use in a lab first.

---

5 — High-level architecture & data flow

Components:
- CLI/Orchestrator (main.cpp): parse args into a `Config` struct, read targets & ports, optionally enter a split namespace, optionally run host discovery, then process targets in macro-batches.
- Host discovery layer (icmp_ping.hpp): for each batch, if discovery is enabled, runs an io_uring-backed ICMP/NDP/SYN sweep and filters out hosts that didn't answer (unless `-Pn`).
- Per-host/port scanning flow (scan.cpp):
  - prepare port batches → call `receive_response` for the batch → inside `receive_response`:
    - a sender path builds and submits raw packets via io_uring (`send_tcp_packets`)
    - a receive io_uring ring on a raw socket waits for replies, parses them, and calls `process_response`
  - collect `RecPross` and aggregate outputs
- Version-detection layer (probe.cpp / control.cpp / async_io.cpp): for every port classified `open` (when `-sV` is set), runs an independent epoll-based Reactor to connect (optionally over TLS), send one or more scripted probes, and match the response against the nmap-service-probes-format database.
- Traceroute layer (traceroute.cpp): independent of the above, invoked once per target when `--traceroute` is set.
- Utilities: service-name mapping, ports parsing, MAC-vendor mapping, reverse DNS + PTR cache, IP-range/provider lookup.

Data flow (raw scan path):
1. Targets & ports enumerated in main.
2. Optional discovery sweep filters the target list.
3. For each batch, packets are built directly into `PacketBufferPool` buffers and submitted via io_uring.
4. The receive ring parses replies into `PacketDetails` and updates `RecPross`/`PortState`.
5. Aggregated results are printed and optionally saved; if `-sV` is set, open ports are additionally handed to the version-detection layer before final printing.

---

6 — Core components deep-dive

6.1 io_uring — primer & shiv's raw-packet-path usage
(See doc3.txt for the full mechanism-level deep dive — this section only summarizes how the pieces fit together.)
- Each worker/discovery path typically owns its own `struct io_uring` instance (own SQ/CQ), so independent scans don't contend on a shared ring.
- Send path: build packet into a pooled buffer, `io_uring_get_sqe`, `io_uring_prep_sendmsg`/`sendto`, `io_uring_sqe_set_data64` with a tag that lets the completion be routed back to the right buffer/host/port, `io_uring_submit`, then drain completions (often in batches via `io_uring_peek_batch_cqe`) to release buffers and re-arm receives.
- ARP/NDP: `io_uring_prep_sendto` with an `AF_PACKET`/`AF_INET6` sockaddr, batched sends, and a fixed pool of always-armed `RECVMSG` slots that get immediately re-armed after each completion.
- The newer discovery engines (icmp_ping.hpp) tag every SQE's `user_data` with a high byte identifying send-vs-receive (`TAG_SEND_HI` / `TAG_RECV_HI`) plus a low-48/32-bit index, so a single CQ can carry both send- and receive-completions and still be demultiplexed cheaply.
- Graceful shutdown issues `io_uring_prep_cancel64` for every outstanding receive slot, submits, and drains the CQ for a short bounded window before tearing the ring down — this avoids leaking in-flight kernel-side buffer references.

6.2 The async_io Reactor — epoll-based, used only by -sV (async_io.h / async_io.cpp)
This is a materially different I/O engine from the rest of the tool, and it is worth being explicit about the distinction: **the version-detection subsystem does not use io_uring at all.** It needs a conventional connect()/send()/recv() (and, for TLS ports, a real OpenSSL client handshake) rather than raw packets, so it's built as a small non-blocking reactor on top of `epoll`:
- `Reactor` owns a pool of `EpollShard`s (one epoll fd + mutex-protected map of in-flight `Operation`s + a `std::multimap` of stage deadlines per shard), each serviced by its own worker thread. `Operation`s are round-robin assigned to shards on `submit()`.
- Each `Operation` moves through an explicit state machine: `CONNECTING → [TLS_HANDSHAKE] → SENDING → RECV_FIRST → RECV_IDLE → DONE`, with a fresh deadline set on every stage transition (connect timeout, first-byte timeout, idle timeout).
- The connect stage uses an **adaptive timeout**: each shard keeps a rolling window (last 32 samples) of observed connect RTTs; once at least 5 samples exist, the connect budget for new operations is `clamp(median_rtt * 4, floor_ms, fixed_timeout_ms)` instead of the fixed `--connect-timeout`, so a scan of a fast local network converges to short per-port timeouts quickly while a first few probes still get the full budget.
- TLS is handled via a small `SSL_CTX` cache keyed by the effective TLS options (CA file/path, client cert/key, verify-peer flag, cipher lists) so repeated connections with identical TLS config reuse one context instead of rebuilding it per port.
- `run_blocking()` bridges this async reactor back into synchronous call sites: it submits an `Operation`, attaches a completion callback that signals a `OneShotSignal`, and blocks the calling thread on that signal (interruptibly, polling the global `terminate_flag` every 50ms) — so callers in control.cpp can write straight-line blocking-looking code while the actual I/O happens on the Reactor's shard threads.
- A process-wide `shared_reactor()` singleton is used everywhere in the version-detection path rather than creating a new Reactor per connection.

6.3 moodycamel::ConcurrentQueue (why & how)
- High-performance lock-free queue used for:
  - Per-thread buffer queue (`PacketBufferPool::buffer_queue`).
  - Decoupling the packet-build/timeout-tracking side of `receive_response` from whatever consumes/sends the resulting packets.

6.4 PacketBufferPool (design & usage)
- Purpose: minimize heap allocations per packet by reusing pre-allocated fixed-size buffers.
- thread_local `slab` (one big vector<char>) sliced into fixed `buffer_size`-byte chunks; a thread_local moodycamel queue of free-buffer pointers.
- `pool_size`/`max_buffers` are computed heuristically from port count, thread count, and batch size (log2-scaled with clamped min/max per-thread buffer counts), then peak-scaled by 1.3x up to an absolute cap of 2048 buffers.
- `acquire()`/`release()` are simple try-dequeue/enqueue against that thread-local queue; `release()` validates the pointer actually falls within this thread's slab and is buffer-aligned before re-enqueueing it (defends against a stray/foreign pointer corrupting the pool).

6.5 Packet lifecycle (end-to-end, raw path)
1. A packet task is built with destination sockaddr, source port, seq/ack, TCP flags, and any requested options.
2. A buffer is acquired from the pool, headers/options/payload are written into it (`build_packet` equivalent logic in scan.cpp), and it's queued for send.
3. The packet is submitted via io_uring (batched); on completion the buffer is returned to the pool.
4. The receive ring waits for replies; parsed responses become `PacketDetails` and feed `process_response`, which updates `RecPross`/`PortState` and may enqueue follow-up packets (ACK/FIN for `-G` mode).
5. Once all ports in a batch are resolved (or the batch times out), aggregated results move on to version detection (if `-sV`) and then to output.

6.6 ARP / NDP handling
- Same-subnet IPv4 targets: `send_arp_request`/`receive_arp_reply` (scan.cpp) resolve MAC addresses via AF_PACKET + io_uring, populating a MAC/vendor cache used for display and for constructing custom Ethernet frames.
- IPv6 discovery additionally uses NDP Neighbor Solicitation/Advertisement (icmp_ping.hpp's `ndp_*` sweep) for the same purpose on the v6 side, targeting the RFC 4291 §2.7.1 solicited-node multicast address derived from each target's low 24 bits.

6.7 Stateful handshake (-G) and the RST-blocking guard
- On SYN-ACK for a SYN-type scan when `-G` is set: the scanner completes the handshake (ACK), then performs a graceful FIN/ACK 4-way close instead of an immediate RST — behaving like a legitimate client.
- Problem: the local kernel's own TCP stack, seeing raw-injected SYN/ACK traffic it never associated with a socket, will often generate its own outgoing RST that clobbers the scanner's carefully-managed state machine.
- Fix (`RstBlockGuard` in netns_split.cpp): a scoped RAII guard that shells out to `iptables -A OUTPUT -p tcp --tcp-flags RST RST -j REJECT` on construction (when `-G` is active) and removes the rule on destruction, regardless of how the scan exits. This is a system-wide rule for the duration of the scan — see §20 for the operational caveats.

6.8 Packet building — full pipeline (build_packet(), scan.cpp)
`build_packet()` is the single function that constructs every outgoing packet, IPv4 or IPv6, in the codebase — both the initial send path and every fragment re-use it (or its inline fragment-splitting counterpart, see §6.11). It takes a `PacketTask` plus a `TcpBuildOptions` bag (~26 previously-individual parameters now grouped into one struct) and writes directly into a caller-supplied `PacketBufferPool` buffer. The build proceeds in a fixed order:
1. **Header skeleton**: a `static const` template (20 zeroed IPv4-header bytes with version/IHL/TTL/protocol pre-set, and a 20-byte TCP-header template with the data-offset nibble pre-set) is memcpy'd in as a starting point, then fields are overwritten per-task. IPv4 and IPv6 diverge here into two branches that both set up `iph`/`ip6h` and eventually converge back onto a single, IP-version-agnostic tail that fills in the TCP header, options, and payload exactly once.
2. **IPv6 extension headers** (v6 branch only, v4 has none): each requested extension header (Hop-by-Hop, Destination Options, Routing, AH, ESP) is independently built by its own `build_*_header()` helper into a small stack buffer, then the headers are linked together into a Next-Header chain in the order `--chain` specifies (or a sensible default order if `--chain` wasn't given), with `--stop` able to truncate the chain early. Extension headers and fragmentation are **mutually exclusive** in a single packet — `build_packet()` returns false immediately if both are requested together (`v6_wants_ext && v6_will_fragment`), since RFC 8200 requires the Fragment header to be the last one before the fragmentable part, which this codebase doesn't currently attempt to interleave with the other extension-header types.
3. **TCP header fields**: sequence/ack numbers, flags (from the resolved `ScanType`), window size (fixed 1024 for `WINDOW`-type scans so the RST-window-size heuristic has something stable to read, 65535 otherwise unless `-g`/window override is set), data offset (clamped to 15 32-bit words = 60 bytes if the accumulated options would overflow the 4-bit field — `intentional_malformed` mode and normal mode currently clamp identically rather than actually emitting a malformed >60-byte options block).
4. **Options and payload memcpy**: the previously-assembled TCP options block and any custom/random payload are copied in, each guarded by a `buffer_size` bounds check before the memcpy.
5. **Checksum** (see §6.9 below) — computed last, once the full segment is in its final byte layout, since the checksum covers the entire TCP segment (header + options + payload) plus a pseudo-header.
6. **Optional exact-length forcing** (`--packet-length`, see §6.10) — runs after the normal checksum, and recomputes the checksum a second time if it changes the segment length.
7. **Debug snapshot** (`debug_send`): if enabled, a full `SentPacketDetails` record of everything just built is pushed onto a mutex-guarded `sent_debug_log` for later `--debug send` display.

6.9 Checksum strategies (build_packet(), scan.cpp ~L1983-2113)
- **Normal** (default): a proper pseudo-header + full-segment Internet checksum. IPv4 uses the classic 12-byte src/dst/zero/protocol/length pseudo-header; IPv6 uses the RFC 8200 §8.1 pseudo-header (16+16-byte addresses, a 32-bit length field instead of 16-bit, 3 zero bytes, 1-byte next-header) — computed by two separate code paths inside the same function since the pseudo-header shapes differ.
- **`--badsum [value]`**: overwrites the just-computed correct checksum entirely. With no value given, picks uniformly at random from 8 fixed "obviously wrong" bit patterns (`0x0000, 0xFFFF, 0x1234, 0x5678, 0x9ABC, 0xDEF0, 0xBEEF, 0xDEAD`); with an explicit value, uses exactly that.
- **`--prsum <type>`**: computes the correct checksum first, then applies one specific, deterministic transformation to it, rather than randomizing. The full set of `<type>` values actually implemented:
  - `lower` — corrupt only the low byte (XOR with `0x00FF`).
  - `upper` — corrupt only the high byte (XOR with `0xFF00`).
  - `bitflip` — flip one random bit.
  - `middle` — flip the middle 8 bits (XOR `0x0FF0`).
  - `swap` — byte-swap the two checksum bytes.
  - `incremental` — subtract `0x0100` (useful for testing off-by-one-in-the-high-byte stack behavior across a sequence of probes).
  - `pattern` — XOR against one of 6 fixed bit patterns, cycling per-call via a `thread_local` counter (so a burst of probes gets a rotating sequence of corruption patterns rather than the same one every time).
  - `null` — force the checksum to `0x0000` outright (distinct from `--badsum 0`: this path is reached without ever touching the random-pattern table, and is intended specifically to probe how a stack treats a checksum of exactly zero, which has special meaning in some contexts — e.g. UDP's "no checksum" convention — even though it's being sent here on a TCP segment).
  - `msb` — flip only the most-significant bit.
  - `lsb3` — randomly flip one of the low 3 bits.
  - `rfc1141` — XOR `0x1000`, named for the RFC describing the (now superseded) incremental-checksum-update algorithm, used here as a plausible "this looks like a stack bug in that update path" test pattern.
  - `seq-tied` — corruption value is derived from the packet's own sequence number (XOR against `seq >> 16`), so the "wrongness" is deterministically different per-packet rather than fixed.
  - `port-tied` — corruption derived from source XOR destination port.
  - `timestamp-lie` — corruption derived from the TCP timestamp option's high byte, if timestamps are in use.
  - `ones-complement` — bitwise-NOT the entire checksum.
  - `walking-bit` — flips a different single bit each call, cycling 0-15 via a `thread_local` counter (produces a sequence of single-bit-error packets across a scan, useful for characterizing exactly how sensitive a target's checksum validation is).
  - `entropy` — replace the checksum with a fully random 16-bit value (uniform, not from the small fixed pattern table `--badsum` uses).
  - `valid-ish` — the correct checksum plus 1 (the smallest possible corruption, useful for testing off-by-one tolerance).
  - `carry-break` — deliberately mis-handles the checksum's end-around carry (adds `0xFFFF` and only partially folds it back), producing a checksum that's wrong specifically in a way that mimics a broken/naive checksum implementation rather than a transmission error.
  - `goodbye` — full bitwise complement via XOR `0xFFFF` (arithmetically identical to `ones-complement`, kept as a separately-named option for readability/scripting purposes).
  - *(unrecognized type string)* — silently falls back to the same single-random-bit-flip behavior as `bitflip`.
  - All of the `--prsum` transformations are computed on a `thread_local std::mt19937` seeded from `random_device` XORed with the calling thread's ID, so concurrent worker threads get independent randomness without needing to share/lock a single RNG.
  - The resulting checksum mode (`manual` / `badsum` / `partial-badsum:<type>` / `normal`) is recorded into the packet's debug snapshot, so `--debug send` output shows exactly which strategy produced a given on-the-wire checksum.

6.10 Exact packet-length forcing (`--packet-length <N>`, scan.hpp / scan.cpp, IPv4 only)
A feature independent of fragmentation: `--packet-length <N>` (40-65535, validated by `parse_packet_length()`) forces the *total* outgoing IPv4 packet to be exactly N bytes, either by padding or truncating, after the normal packet has already been built and checksummed:
- **If N is larger** than the packet as built: the buffer is zero-padded out to N bytes (bounded by the pooled buffer's actual capacity), `ip_len` is updated, and the TCP checksum is recomputed over the new, longer segment (a local `recompute_tcp_checksum` lambda re-derives the pseudo-header and walks the extended buffer).
- **If N is smaller**: the packet is truncated to N bytes. If the cut would land inside the TCP options block, the options length is rounded down to the nearest 4-byte boundary (with a floor at the bare 20-byte TCP header) and `th_off` is corrected to match — i.e., a too-aggressive truncation loses whole options rather than leaving a corrupt partial option; if the cut only removes payload, the options themselves are left untouched. Either way, the checksum is recomputed over the new, shorter segment and `ip_len` is updated.
- This is useful for MTU/fragmentation-boundary testing or for crafting packets of a specific size for stack-fingerprinting, independently of (and not composable with, since fragmentation's own length-splitting logic doesn't currently account for a post-hoc length override) the `-f`/`--frag`/`--mtu` fragmentation features below.

6.11 TCP options & TFO cookie injection
- Standard options (MSS, Window Scale, SACK-permitted, Timestamps) plus NOP padding to keep the options block 4-byte aligned.
- TCP-AO (`--tcp-ao [keyid[:rnextkeyid[:maclen]]]`) and MPTCP-capable (`--tcp-mtcp`) flags for protocol-level probing/evasion experiments.
- TFO cookie option (Kind 34): supports a random cookie of length N (`len:N`, auto-adjusted to an odd length ≥ 5 bytes), a literal string (`str:`), a hex-encoded value (`hex:`), or legacy bare-numeric/hex-prefixed forms with best-effort auto-detection.

6.12 IPv6 extension-header chain builder
- `--hop` / `--dest` / `--route` / `--ah` / `--esp` / `--flow` build individual IPv6 extension headers (Hop-by-Hop Options, Destination Options, Routing header, Authentication Header, ESP header, and a Flow Label override respectively); each is parsed by its own `parse_*_option()` helper into a shared `ipv6_ext_opts` struct.
- `--chain` controls the order these headers are linked in the outgoing packet's Next-Header chain; `--stop` controls which header the chain is truncated at (useful for testing how intermediate devices/stacks handle a deliberately incomplete or reordered extension-header chain).
- As noted in §6.8, extension headers and fragmentation cannot both be requested on the same packet — `build_packet()` rejects that combination outright.

6.13 Fragmentation — full mechanics (`-f`, `--frag`, `--mtu`)
Fragmentation is genuinely two-phase in this codebase: `build_packet()` (§6.8) only computes a *fragment step size* and marks the packet as "will be fragmented" (setting the More-Fragments bit and, for IPv6, emitting a Fragment extension header on the un-split packet); the actual splitting into wire-ready fragments happens afterward, in `send_tcp_packets()`, as a batch operation over every fragmented packet in the current send batch.

**Step-size computation** (in `build_packet()`):
- IPv4, explicit `-f <size>`: the requested size is rounded down to the nearest even number (minimum 2) — note this deliberately allows sub-8-byte steps, which RFC 791 doesn't (offsets are defined in 8-byte units); sizes below 8 are accepted anyway as an explicit "experimental/malformed" mode for evasion testing, distinct from the MTU-derived path below which is always RFC-compliant.
- IPv4, `--mtu <size>`: step = `(mtu - 20)` rounded down to a multiple of 8 (minimum 8) — always 8-byte-aligned, since this path is meant to model a real link MTU rather than deliberately probe malformed offsets.
- IPv6, either `-f` or `--mtu`: **always** rounded to a multiple of 8 (minimum 8) — IPv6's 13-bit fragment offset field is hard-defined by RFC 8200 to be in 8-byte units with no experimental-sub-8 escape hatch, so both `-f` and `--mtu` behave identically here (unlike the IPv4 path, which treats `-f` and `--mtu` differently).

**Actual splitting** (in `send_tcp_packets()`, scan.cpp ~L2477-2645), per fragmented packet:
- Walks the packet's data region in `step`-sized chunks (`data_off` advancing by the fragment step each iteration) until the whole payload is covered, computing each fragment's own IP header (v4) or Fragment extension header (v6) — offset field in 8-byte units, More-Fragments bit set on every fragment except the last, and (v4 only) a fresh IP header checksum per fragment since each fragment carries the same source IP header but a different `ip_off`/`ip_len`.
- Each fragment gets its own buffer from the shared `PacketBufferPool`; the *original* unfragmented buffer is released back to the pool immediately once splitting starts, since "the fragments own the data now" — if buffer acquisition fails partway through splitting one packet, every fragment already produced for *that specific packet* (identified by scanning backward through the fragment list for matching `orig_pkt_idx`) is released again and the whole packet is abandoned, rather than leaking partial fragments or aborting the entire batch.
- **`--frag ofo,lap[,N],zof` — the three adversarial reordering modes**, applied per-packet after normal splitting, to that packet's fragment group only:
  - **`lap` (overlap)**: while splitting, once past the first fragment, each subsequent fragment's *source data* is read starting `N` bytes earlier than its nominal offset would suggest (`frag_overlap_bytes`, default 8, must itself be a multiple of 8 between 8-65520) — meaning consecutive fragments genuinely overlap in the bytes they carry, exercising a receiver's overlap-reassembly policy (first-fragment-wins vs. last-fragment-wins vs. reject-on-overlap, the classic teardrop-style ambiguity).
  - **`zof` (zero-offset-fragment-last)**: after all fragments for a packet are built in normal order, `std::rotate` moves the *first* fragment (offset 0 — the one carrying the actual TCP header) to the *end* of that packet's fragment group, so it arrives last on the wire instead of first.
  - **`ofo` (out-of-order)**: after building, `std::shuffle`s that packet's entire fragment group into a random order using the scan's own `std::mt19937` — every fragment still gets sent, just not in ascending-offset order.
  - `ofo` and `zof` are mutually exclusive (validated at CLI-parse time in main.cpp); `lap` can be combined with either.
- **Sending the fragments**: all fragments across the whole batch are collected into one `std::vector<BatchFrag>` first, then pipelined through the send io_uring ring together — a sliding `WINDOW` (randomized 256-1024, capped at the ring's actual capacity minus 1) of in-flight SQEs is maintained, refilled as CQEs come back, with completions drained in batches via `io_uring_peek_batch_cqe` rather than one at a time. This means a scan sending 1000 fragmented packets doesn't fragment-then-send-then-fragment-then-send serially — every fragment from every packet in the batch competes for ring slots together, which is both more throughput-efficient and (relevant if you're using `ofo`/ `zof` for evasion testing) means fragments from *different* original packets can genuinely interleave on the wire, not just fragments within one packet.

---

7 — Host discovery subsystem (-sn / -sn6 / -Pn)

Implemented in icmp_ping.hpp, all as `inline` functions built directly on io_uring (kept in a header so each translation unit that needs it gets its own instantiation with no link-time dependency).

- `icmp_ping_sweep(ips, timeout_ms)` — IPv4 ICMP echo sweep. Opens a raw (falling back to `SOCK_DGRAM`) ICMP socket, PID-binds the ICMP identifier (so concurrent unrelated pings on the host don't cross-contaminate results), sends one echo request per host via a single io_uring ring, and classifies every host by whichever ICMP response type/code it gets back — not just Echo Reply: Destination Unreachable (with all RFC-defined sub-codes: net/host/protocol/port unreachable, admin-prohibited variants, precedence violation, etc.), Time Exceeded, Redirect (type 5/code 0 → `NoRoute`), and a security-parameters-index-bad response (type 40) are all individually classified rather than lumped into a single "no response."
- `icmp6_ping_sweep(ips, timeout_ms)` — the IPv6 analogue, using an `ICMP6_FILTER` kernel-side filter so only the response types shiv actually cares about (Echo Reply, Dest Unreachable, Time Exceeded, Packet Too Big) reach userspace at all, and relying on the kernel to fill the ICMPv6 checksum via `IPV6_CHECKSUM` (the pseudo-header needs the chosen source address, which the kernel picks at send time).
- `ndp_*` sweep — IPv6 Neighbor Solicitation/Advertisement based discovery for on-link targets, an alternative to ICMP echo that works even when ICMP is filtered but ARP/NDP isn't.
- `tcp_syn_probe_sweep(ips, local_ip, timeout_ms)` — a raw TCP SYN "ping" fallback against a small fixed port set (22, 80, 443, 21, 445, 3389): any SYN-ACK or RST response (matched by a PID-derived source port + initial sequence number to reject off-path spoofing) marks the host alive, without needing ICMP to get through at all.

All three sweep families share the same shape: a single `UringGuard`-wrapped ring (`IORING_SETUP_SINGLE_ISSUER`), heap-allocated per-host `SendCtx`/`Recv*Ctx` arrays (`alignas(64)` to avoid false sharing / cache-line tearing under concurrent kernel DMA), a fixed pool of always-re-armed receive slots, and a bounded CQE-drain loop that exits either when every host has been classified or the sweep's overall timeout elapses — followed by a best-effort cancel-and-drain of any still-outstanding receive slots before the ring is torn down.

`-Pn` skips discovery entirely and treats every target as up (useful when ICMP/SYN discovery is filtered but the actual scan ports aren't).

---

8 — Service & version detection subsystem (-sV)

This is the largest addition since the original release and spans three files: probe.h/probe.cpp (the matching engine, closely modeled on nmap's `nmap-service-probes` format and matching semantics), control.cpp (response capture: the actual network probing, HTTP/TLS handling, redirect-following, response fingerprinting), and async_io.h/async_io.cpp (the epoll Reactor described in §6.2).

8.1 The matching engine (probe.h / probe.cpp)
- `AllProbes::loadFromFile()` parses an nmap-service-probes-format file into `ServiceProbe` objects, each carrying zero or more `ServiceProbeMatch` entries (a `match`/`softmatch` line: service name, a PCRE2 regex, and optional `p/`, `v/`, `i/`, `h/`, `o/`, `d/`, `cpe:/` version-template substitutions).
- Matching is staged like nmap's: a NULL probe (for TCP, tried first, no port filter) → MATCHINGPROBES (probes whose declared ports include this port, looked up via a `portIndex_` built once at load time) → NONMATCHINGPROBES (every other probe whose rarity is within the requested `--intensity`, or — once any soft match exists — whose declared service name is plausible given the current best guess).
- Each `ServiceProbeMatch` compiles its regex lazily (double-checked-locked, `std::once`-style) and additionally extracts a literal prefix from patterns anchored with `^` so a byte-for-byte prefix check can reject an obvious non-match before ever touching PCRE2 — regexes are further promoted to PCRE2's JIT compiler only after being hit more than `kJitAfterHits` (2) times, so one-off probes stay cheap to interpret while hot probes get compiled. PCRE2's allocator is backed by a 64MB static arena (`g_pcre2_arena`) with a `malloc` fallback if the arena is exhausted, to keep steady-state matching allocation-free.
- A hard match ends the search immediately; a soft match keeps searching (in case a later probe produces a hard match) but narrows subsequent NONMATCHINGPROBES attempts to services plausible given the soft match, unless `--intensity 9` is set (which disables that narrowing and tries everything).
- If nothing matches, the raw response is folded into a wrapped, line-length-capped "service fingerprint" string (nmap's SF: format) for manual inspection.

8.2 Response capture (control.cpp)
- `capture_tcp()` / `capture_ssl()` / `capture_udp()` wrap `async_io::run_blocking()` to perform the actual network probe. Both TCP and TLS capture default their connect-timeout to `min(3, timeout_sec)` when not explicitly set via `--connect-timeout`.
- HTTP-aware logic: if a probe's payload looks like an HTTP GET and the response is a redirect (3xx), the redirect is followed (over plain TCP or TLS, mirroring the original transport) and a fingerprint is recorded for each hop; if the response is a 4xx that looks like a TLS-on-plaintext-port mismatch, a same-port "SSL twin" fingerprint attempt is made automatically, followed by a same-port plain-HTTP retry with a proper `Host:` header if the SSL attempt also fails.
- `--host <value>` overrides both the outgoing `Host:` header and, if `--tls-sni` wasn't separately set, the TLS SNI value — letting you probe a service by IP while presenting the virtual-host name it actually expects.
- `--save <file>` writes the final raw probe response to disk for offline inspection.
- Verbose mode (`--verbose`, scoped to `-sV` only — distinct from any top-level debug flags) prints a full staged trace: which probe was tried, why it was chosen, the transport used, a hex+ASCII preview of the response, and (for TLS) the negotiated cert subject/issuer/SANs/fingerprint.

8.3 Options summary (see §12 for the full CLI reference) — timeout/connect-timeout, intensity (1-9), UDP vs TCP probing, forcing raw/HTTP/HTTPS probing and skipping the others, TLS verification with CA file/path and client cert/key, custom SNI/Host override, and response save-to-file.

---

9 — Traceroute subsystem (--traceroute)

Implemented in traceroute.cpp, independent of the io_uring scan/discovery engines — it uses plain blocking-ish `sendto`/`recvfrom` with `poll()` for per-probe timeouts, since a traceroute's TTL-incrementing nature doesn't benefit from the same batched-completion model as a port scan.

- IPv4 (`run_traceroute`) and IPv6 (`run_traceroute6`, selected with `-6`) both send `probes_per_hop` ICMP echo requests per TTL value (up to `max_hops`), matching replies back to the specific probe via the ICMP identifier/sequence number, and stop early once the destination itself replies or an unreachable is received.
- RFC 4884 ICMP extension parsing: when an intermediate router includes MPLS label-stack information in its Time-Exceeded/Unreachable reply, `parse_mpls_extensions()` decodes each 4-byte label-stack entry (20-bit label, 3-bit EXP/CoS, bottom-of-stack flag, 8-bit TTL) and attaches it to the hop.
- Enrichment per hop (skipped for link-local IPv6 addresses): reverse DNS via the shared PTR cache, and best-effort GeoIP/ASN/ISP lookup against `ip-api.com` (a small in-process cache avoids repeat lookups for hops that recur across many traceroutes, e.g. shared upstream routers).
- `print_traceroute_results()` renders a fixed-width colored table (hop / IP / hostname / per-probe RTTs / ASN / location), marking the destination and any explicit "unreachable" hop.

---

10 — Network-namespace traffic isolation (--split)

Implemented in netns_split.cpp / netns_split.hpp, using raw netlink (`AF_NETLINK`/`NETLINK_ROUTE`) rather than shelling out to `ip`, plus one `fork`+`execvp` of `iptables` for the RST-blocking guard described in §6.7.

- Purpose: run the scan's traffic through an isolated macvlan interface inside a fresh network namespace, so the scan gets its own IP/route/ARP state instead of sharing the host's default namespace (useful for avoiding interference between the scanner's raw packets and the host's own TCP stack, and for giving the scan a distinct source IP/MAC).
- Config precedence: explicit `--split-ip[6]`/`--split-gw[6]`/`--split-mac`/`--split-iface` CLI flags override the corresponding field from `/usr/share/shiv/shiv_split.conf` (or a custom path), which is a simple `KEY="value"` shell-style config (see shiv_split.conf) parsed by a small hand-rolled reader that supports `#` comments and quoted values.
- Dual-stack: the IPv4 pair (address+gateway) and the IPv6 pair are independent — you can configure one or both, but a half-filled pair (address with no gateway or vice versa) is rejected at startup with a clear error.
- Sequence: validate config (reject unusable addresses — unspecified/broadcast/multicast/loopback — on either side) → resolve or auto-detect the base interface (default-route interface via `/proc/net/route` if `--split-iface` isn't given) → delete any leftover `shivmv0` device from a previous run → create a new macvlan (bridge mode) device over the base interface via `RTM_NEWLINK` → `unshare(CLONE_NEWNET)` to enter a fresh net namespace → move the macvlan device into it (`IFLA_NET_NS_PID`) → bring up loopback and (if requested) set a custom MAC → assign the configured IPv4/IPv6 address(es) and default route(s) inside the new namespace.
- Everything below the `unshare()` call is fatal-on-error (returns false with a descriptive message) — there is no rollback of the netns/macvlan creation itself if a later step fails, since the process is about to exit anyway in that case.

---

11 — Anomaly analysis (--debug ttl / --debug wsn)

Implemented in anomaly_analysis.cpp / anomaly_analysis.hpp, called from scan.cpp's response-processing path when the corresponding debug flag is set.

- Uses robust statistics rather than plain mean/stddev, since scan responses often contain genuine outliers (a NAT/load-balancer hop, a spoofed reply) that would otherwise skew a naive average: median and MAD (median absolute deviation, scaled by 1.4826 to be a consistent estimator of stddev under normality) feed a robust z-score (`|x - median| / (1.4826*MAD)`), computed only once at least a minimum history size exists.
- `display_ttl_analysis()` compares the sent vs. received TTL (i.e., the inferred hop distance) across responding hosts and flags outliers — e.g., a reply whose implied hop-count is wildly inconsistent with the rest of a CIDR sweep, which can indicate route asymmetry, a transparent proxy, or a spoofed/injected reply.
- `display_wsn_analysis()` looks at TCP window-size behavior (window-scale option presence/value) across ports on the same host, using a normalized Shannon-entropy measure (`entropy_norm`) over the observed value distribution to flag hosts whose window-scaling behavior is unusually inconsistent between ports (which real single-stack hosts rarely exhibit, since the whole box normally runs one kernel TCP implementation).
- These are advisory heuristics for a human reviewing scan output, not hard pass/fail classifiers — no other part of the tool changes behavior based on their output.

---

12 — CLI / Options (complete list and semantics)

Target input:
- `<IP/CIDR/domain>` — positional; supports comma-separated tokens and CIDR expansion.
- `-iL <file>` — read IPs/domains from file (comments supported; domain names are resolved).

Scan type flags:
- `--syn-scan`, `-sS` → SYN (default)
- `--fin-scan`, `-sF` → FIN
- `--ack-scan`, `-sA` → ACK
- `--null-scan`, `-sN` → NULL
- `--xmas-scan`, `-sX` → XMAS
- `--window-scan`, `-sW` → WINDOW (ACK-scan variant read via RST window size)
- `--maimon-scan`, `-sM` → MAIMON (FIN+ACK)
- `--cwr-scan`, `-sCW` → CWR
- `--ece-scan`, `-sE` → ECE
- `--urg-scan`, `-sUG` → URG
- `--psh-scan`, `-sPH` → PSH
- `--hanuman-scan`, `-sH` → HANUMAN (CWR|PSH|URG)
- `--kakabhusundi-scan`, `-sK` → KAKABHUSUNDI (ECE|URG|CWR)
- `--ganesh-scan`, `-sG` → GANESH (SYN|ECE)
- `--ram-scan`, `-sR` → RAM (SYN|CWR|PSH)
- `--garud-scan`, `-sD` → GARUD (SYN|URG|CWR)
- `--jatayu-scan`, `-sJ` → JATAYU (SYN|CWR)

Host discovery:
- `-sn` — ICMPv4 discovery sweep before scanning.
- `-sn6` — ICMPv6/NDP discovery sweep before scanning.
- `-Pn` — skip discovery, treat every target as up.
- `--traceroute` — run a traceroute to each target (in addition to/instead of scanning, see main output).
- `-6` — use the IPv6 code path for `--traceroute`.

Service/version detection:
- `-sV` — enable version detection on open ports.
- `--sv-timeout <sec>` — response/read timeout once connected (default 3).
- `--connect-timeout <sec>` — TCP connect timeout (falls back to `min(3, --sv-timeout)` if unset — see §8.2 for the caveat that this default does not literally equal `--sv-timeout`).
- `--intensity <1-9>` — probe rarity ceiling for the NONMATCHINGPROBES stage.
- `--udp` — probe UDP instead of TCP.
- `--force-raw` — banner-grab only, skip HTTP/TLS probes.
- `--force-http` — force an HTTP GET probe (mutually exclusive with `--force-https`).
- `--force-https` — force an HTTPS GET probe (TLS).
- `--tls-verify` — enforce TLS certificate + hostname validation.
- `--tls-ca <file>` — CA bundle (PEM).
- `--tls-ca-path <dir>` — directory of hashed CA certs.
- `--tls-cert <file>` / `--tls-key <file>` — client certificate/key (mTLS).
- `--tls-sni <name>` — override the TLS SNI hostname.
- `--host <value>` — override the HTTP `Host:` header (and SNI, if `--tls-sni` wasn't set).
- `--save <file>` — save the raw probe response to disk.
- `--verbose` — verbose version-detection diagnostics (scoped to `-sV`).

Port input:
- `-p <port|list|range>` — e.g. `-p 22`, `-p 22,80`, `-p 1-1024`.
- `--exclude-ports <portspec>` — exclude ports from scanning.
- Default: `ports.txt`.

Batch & io_uring concurrency:
- `-b <scan_batch/main_batch>` or `-b <n>` — batching size.
- `--send-uring <depth>` / `--rcv-uring <depth>` — io_uring queue depths. Allowed set: 2,4,6,8,16,32,64,128,256,512,1024,2048,4096.
- `--sqpoll` — force a kernel-side SQPOLL thread for the send ring (removes the submit-side syscall).
- `--port-timeout <min>-<max>` — per-port adaptive timeout floor/ceiling (accepts `ms`/`s` suffixes; hard-capped at 30000ms).
- `--set-rtt <value>` — seed the initial RTT estimate used before adaptive learning kicks in (accepts `ms`/`s` suffixes, 1–10000ms).
- `--rate <spec>` — rate-limiting window/packet-count configuration.
- `--jitter [spec]` — randomized inter-send jitter.
- `--batch-delay [spec]` — delay between macro-batches.
- `--bandwidth <spec>` — bandwidth-limiter configuration.

Network / packet control:
- `-S <ip>` — source IP override.
- `-g <spec>` — source-port configuration (fixed port or per-stage range; see `parse_gsport_config`).
- `--sport-range <spec>` — source-port range, either one range for all stages or `N:MIN-MAX` per stage.
- `--retry-sport <port>` — fixed source port used specifically for retries.
- `--interface <name>` — network interface to use.
- `--ttl <value>` — IP TTL (0-259).
- `--ip-tos <value>` — IP ToS byte (reports the decoded DSCP/ECN back to the user).
- `--dscp <value>` — DSCP value (alternative to setting the whole ToS byte). Accepts either a raw number or a standard symbolic class name, case-insensitive (`BE`/`CS0`, `CS1`-`CS7`, `AF11`-`AF43`, `EF`, `VA`), resolved via a small lookup table before falling back to numeric parsing.
- `--ip-flags <hex>` — IP fragment flags in hex (e.g. `0x4000` for DF).
- `--ip-id <mode>` — IP ID generation mode (random/incremental/fixed — see `parse_ip_id_mode`).
- `--fixed-ip-id <value>` — deprecated alias for `--ip-id <value>` (fixed mode).
- `--ip-rsa` — set the IP Router Alert option.
- `--ip-security [classification]` — set the (largely historical) IP Security option.
- `--rcvbuf <size>` — SO_RCVBUF size on the receive socket (accepts `k`/`m`/`g` suffixes, 1KB–100MB).

Ethernet-layer control:
- `--src-mac <mac>` / `--dst-mac <mac>` — override source/destination MAC (`aa:bb:cc:dd:ee:ff`).
- `--ether-dst-multicast <name>` — preset multicast destination MAC: `ipv4-all`, `stp`, `lldp`, `all-nodes`.
- `--ether-type <value>` — custom EtherType.
- `--vlan <id>` — single 802.1Q VLAN tag.
- `--vlan-stack <id1,id2>` — double VLAN tag (QinQ).
- `--ether-padding <value|random>` — Ethernet frame padding size, or `random` for a randomized default (16 bytes).

IPv6 extension headers:
- `--hop <spec>` — Hop-by-Hop Options header.
- `--dest <spec>` — Destination Options header.
- `--route <spec>` — Routing header.
- `--ah <spec>` — Authentication Header.
- `--esp <spec>` — ESP header (header-only).
- `--flow <value>` — IPv6 flow label override.
- `--chain <spec>` — control extension-header ordering.
- `--stop <spec>` — where to truncate the extension-header chain.

TCP option controls:
- `--ws <value>` — window scale (0.5–30, note: validated as `< 500` internally then cast to uint8 — treat this as best-effort bounds checking, not a hard guarantee).
- `--mss <value>` — MSS value (≤ 66666 accepted; validation currently only warns rather than rejecting out-of-range values — see known limitations).
- `--t <value>` — TCP timestamp TSval.
- `--tsecr <value>` — TSecr (supports `0x` prefix).
- `--nops <count>` — extra NOP padding (0-300; code auto-aligns to option-length rules).
- `--sack <on|off>` — enable/disable SACK-permitted.
- `--seq-num <value>` — explicit TCP sequence number (0..2^32-1).
- `--tcp-ao [keyid[:rnextkeyid[:maclen]]]` — TCP Authentication Option.
- `--tcp-mtcp` — set the MPTCP-capable flag.

Payload / TFO:
- `--data <string>` — custom payload.
- `--data-length <size>` — random payload of size bytes (max 1000).
- `--inj-tfo-cookie` / `--inject-tfo-cookie <val>` — inject a TFO cookie (`len:N`, `str:S`, `hex:HEX`, or legacy auto-detected forms).
- `--packet-length <N>` — force the total outgoing IPv4 packet to exactly N bytes (40–65535), padding with zero bytes or truncating (rounding a truncation down to a whole TCP option boundary where needed) and recomputing the TCP checksum — see §6.10. IPv4 only.

Checksum controls:
- `--badsum [value]` — invalid TCP checksum: random from a fixed bad-pattern set, or an explicit 16-bit value.
- `--prsum <type>` — one specific, deterministic checksum-corruption transform rather than a random one. Full type list (see §6.9 for what each does): `lower`, `upper`, `bitflip`, `middle`, `swap`, `incremental`, `pattern`, `null`, `msb`, `lsb3`, `rfc1141`, `seq-tied`, `port-tied`, `timestamp-lie`, `ones-complement`, `walking-bit`, `entropy`, `valid-ish`, `carry-break`, `goodbye`. An unrecognized type falls back to `bitflip`'s behavior.

Fragmentation:
- `-f [size]` — classic offset fragmentation. IPv4: rounded down to the nearest even number (min 2) — deliberately allows sub-8-byte steps as an explicit malformed/evasion mode, unlike RFC 791's 8-byte-unit requirement. IPv6: always rounded to a multiple of 8 (min 8), no sub-8 mode — the 13-bit offset field's 8-byte-unit definition is hard in RFC 8200 with no escape hatch.
- `--frag <ofo|lap[,N]|zof>` — three adversarial reordering modes applied to each fragmented packet's fragment group (see §6.13 for the exact mechanism): `ofo` shuffles fragment send order randomly, `zof` moves the first (offset-0) fragment to the end, `lap` makes each fragment after the first re-read `N` bytes (default 8, multiple of 8, 8–65520) earlier than its nominal offset so consecutive fragments genuinely overlap. `ofo` and `zof` are mutually exclusive; `lap` combines with either.
- `--mtu <value>` — derive fragment size from a target MTU (22–65535) instead of an explicit `-f` size: IPv4 uses `(mtu-20)` rounded to a multiple of 8; IPv6 uses `(mtu - ip6_hdr - frag_hdr)` rounded to a multiple of 8. Always RFC-compliant alignment, no sub-8 experimental mode (that's `-f`-only, IPv4-only).
- Extension headers (`--hop`/`--dest`/`--route`/`--ah`/`--esp`) and fragmentation cannot be combined on IPv6 — `build_packet()` rejects the combination.

Scan behavior:
- `-G` — graceful stateful handshake mode (see §6.7).
- Port lists of 9 or fewer auto-enable per-port closed/filtered detail printing.

Debug options:
- `--debug <tokens>` — comma-separated: `recv` (raw packet detail), `rtt`, `wsn` (see §11), `ttl` (see §11), `demux`, `strack`, `send`.

Public DB / enrichment:
- `--trail <api-key>` — SecurityTrails subdomain enumeration (expects a domain positional argument).
- `--enum` — Shodan InternetDB enrichment for each unique target IP.
- DNS: `--dns-servers <spec>` / `--dns-servers-tls <spec>` — custom resolver(s), the latter using DNS-over-TLS (port 853, certificate-verified).

Output:
- `-o <file>` — write results (`.txt`/`.xml`/`.json`/`.csv` inferred from extension).
- `--grep` — grepable console output.

Namespace splitting:
- `--split` — enable split-namespace mode.
- `--split-ip <cidr>` / `--split-gw <ip>` — IPv4 address/gateway (must both be set together).
- `--split-ip6 <cidr>` / `--split-gw6 <ip6>` — IPv6 address/gateway (must both be set together).
- `--split-mac <mac>` — MAC address for the namespace's macvlan device.
- `--split-iface <name>` — base interface (auto-detected from the default route if omitted).

Misc:
- `-h` / `--help` — print help and exit.

Notes:
- Many options validate ranges strictly and `exit(1)` with a message on invalid input; a few (`--mss` above `66666`, `--ws` above its nominal range) currently only print a warning without stopping execution — don't rely on the tool to reject every out-of-spec value.
- The original doc's `-t <threads>` concurrency-tuning option no longer exists: the scan is now driven macro-batch-by-macro-batch (a 5-second pause between batches, not thread-pool parallelism) rather than the earlier N-worker-thread-per-scan model — see §16.

---

13 — Important data structures & their field-level meanings

(Largely unchanged from the original scan.hpp-centric structures — see scan.hpp for exact current field lists; summarized here.)

- `enum class ScanType { SYN, FIN, ACK, NULL_SCAN, XMAS, WINDOW, MAIMON, CWR, ECE, URG, PSH, HANUMAN, KAKABHUSUNDI, GANESH, RAM, GARUD, JATAYU }` — determines TCP flags sent and how responses are interpreted.
- `struct PacketDetails` — parsed per-response detail (flags, seq/ack, window, options, payload, checksum, TTL, etc.) used for debug/anomaly display and stored per-port in `RecPross`.
- `struct RecPross` — aggregated batch result: open/closed/filtered ports, MAC address (if ARP-resolved), per-port `PacketDetails`, learned RTT.
- `struct PortState` — per-port stateful bookkeeping for handshake progress, retries, and adaptive-timeout inputs.
- `struct PacketTask` — everything needed to build one outgoing packet (dest, ports, seq/ack, flags, all the optional TCP/data/checksum/TFO fields above); move-only, queue-friendly.
- `struct VersionDetectOptions` (probe.h) — the full `-sV` option bag described in §8, passed by value into `run_version_probe()`.
- `struct TracerouteOptions` / `TracerouteHop` / `GeoIspInfo` / `MplsLabelEntry` (traceroute.hpp) — per-hop result and enrichment types for §9.
- `struct SplitNsConfig` / `SplitFileConf` (netns_split.hpp) — resolved CLI config vs. raw config-file fields for `--split` (§10).
- `struct IcmpResult` / `SynProbeResult` (icmp_ping.hpp) — per-host discovery classification, including the full set of ICMP unreachable/exceeded sub-states (§7).

---

14 — File-by-file summary (what each file contains & key functions)

- **main.cpp** — CLI parsing (`option_handlers`/`scan_type_map`), target/port enumeration, discovery dispatch, per-batch orchestration (`thread_worker` call, sequential macro-batches with a 5s inter-batch pause), result aggregation and output, the startup banner/mantra typewriter, signal registration, `emergency_cleanup()`/global resource tracking.
- **scan.cpp / scan.hpp** — the core raw-packet scan engine: `PacketBufferPool`, `print_output`, ARP send/receive, `build_packet()` (packet construction, checksum strategies, IPv6 extension headers, exact-length forcing — §6.8-§6.12), `send_tcp_packets()` (batch fragment-splitting/reordering and the io_uring send pipeline — §6.13) / `receive_response()`/`process_response()`, `GlobalSendCtx`/`GlobalRecvCtx` (owning RAII wrappers around the shared send/receive rings — see doc3.txt's RAII section), debug printers (`display_packet_details`, demux/state-transition/WSN/TTL debug dumps), and `worker_thread`.
- **async_io.h / async_io.cpp** — the epoll `Reactor` used exclusively by version detection (§6.2): non-blocking connect, TLS via a cached `SSL_CTX`, staged timeouts, `run_blocking()` bridge, `shared_reactor()` singleton.
- **probe.h / probe.cpp** — the nmap-service-probes-format parser and PCRE2-based matching engine (§8.1): `AllProbes`, `ServiceProbe`, `ServiceProbeMatch`, `ProbeEngine`, `VersionDetectOptions`.
- **control.cpp** — response capture for version detection: `capture_tcp`/`capture_ssl`/`capture_udp`/`capture_mqtt`/`capture_fallback`, HTTP fingerprinting and redirect-following, `TlsCertInfo` extraction, `run_version_probe()` (the entry point called from main.cpp), plus `vlog::` verbose-logging helpers.
- **icmp_ping.hpp** — host-discovery sweep engines (§7): `icmp_ping_sweep`, `icmp6_ping_sweep`, NDP sweep, `tcp_syn_probe_sweep`, all io_uring-based.
- **traceroute.hpp / traceroute.cpp** — IPv4/IPv6 traceroute with MPLS extension parsing and GeoIP enrichment (§9).
- **netns_split.hpp / netns_split.cpp** — `--split` namespace/macvlan setup via raw netlink, plus `RstBlockGuard` for `-G`'s RST-suppression rule (§10).
- **anomaly_analysis.hpp / anomaly_analysis.cpp** — TTL/WSN statistical anomaly scoring (§11).
- **public_db.hpp / public_db.cpp** — `fetch_shodan_info`/`display_shodan_info` (Shodan InternetDB), `fetch_subdomains_from_api`/`fetch_subdomains_from_api_no_jq` (SecurityTrails).
- **utils.hpp / utils.cpp** — checksum (AVX2/SSE2-accelerated with a scalar fallback), port/service-file parsing, interface/MAC/netmask helpers, reverse DNS + PTR cache, route-table lookup, IP-range/provider-name database (`load_ip_range_databases`/`lookup_ip_provider`).
- **setup.sh** — OS-detecting (Debian/Ubuntu/Arch) install script: system deps, liburing + concurrentqueue from source, bundled data files to `/usr/share/shiv/`, project build+install, and a verification pass.
- **shiv_split.conf** — default `--split` config, installed to `/usr/share/shiv/shiv_split.conf`.
- **ports.txt / services / mac-vendors.txt** — bundled default port list, service-name mapping, and OUI→vendor mapping.
- **Makefile** — builds with g++, C++20, `-O3 -march=native -mavx2 -D__AVX2__`, hardening flags (`-fstack-protector-strong -D_FORTIFY_SOURCE=2 -fPIE -pie -Wl,-z,relro,-z,now`), links `-luring -lcurl -lpcre2-8 -lssl -lcrypto -lpthread`; target binary `shiv`.

---

15 — Output formats & enrichment

- Console output: `print_output()` with many message types (host header, per-port results, summaries, timing, RTT/MAC info, debug dumps, down-hosts summary, etc.), Unicode icons and ANSI color.
- Grepable console mode: `--grep`.
- File output (`-o`): `.txt` (human-readable), `.xml`, `.json` (`{"hmap_scan": {...}}`), `.csv` (Port,Protocol,Service,Status).
- Shodan InternetDB: `fetch_shodan_info()`/`display_shodan_info()` — ASN, org, country, city, CPEs, hostnames, tags, vulnerabilities, all nlohmann::json-parsed.
- SecurityTrails: `fetch_subdomains_from_api()` (jq-style parsing via nlohmann::json directly, no external jq dependency despite the naming) and `fetch_subdomains_from_api_no_jq()` (adds an explicit domain-format regex validation on both the query domain and each returned subdomain).
- Version-detection result line: `ScanResult::summary()` — `port/proto [ (ssl) ] state  service product version (extrainfo)  hostname=...  os=...  cpe=...`, plus a truncated fingerprint block when nothing matched.
- Traceroute: a dedicated fixed-width colored hop table (§9).

---

16 — Concurrency, thread & process model

This has changed materially from the tool's earlier design and is worth calling out explicitly:
- **Raw scan path**: driven macro-batch by macro-batch from `main()` — each batch calls `thread_worker` once (not once per N parallel worker threads); a fixed 5-second sleep separates batches (skipped after the last one or if `terminate_flag` is set). Within a batch, concurrency comes from io_uring batching/depth, not from spawning multiple OS worker threads per host.
- **Discovery sweeps** (icmp_ping.hpp) and the **ARP resolution path** each run on their own io_uring ring, synchronously from the calling thread's point of view (they block until the sweep's own deadline or full classification, then return).
- **Version detection**: the `async_io::Reactor` is genuinely multi-threaded — it spawns `num_threads` (auto-detected from `hardware_concurrency()`, clamped 2–8, unless configured) worker threads up front at construction, each servicing one `EpollShard`; `run_blocking()` calls from many logical "connections" can be in flight concurrently across those shards even though each individual call site blocks its own caller.
- Global resource tracking (`global_raw_sockets`, `global_uring_rings`, `global_worker_threads`, guarded by `global_resources_mutex`) still exists for `emergency_cleanup()`'s benefit.
- `cout_mutex`/`g_stdout_mu` serialize console output across whichever threads are printing concurrently (batch loop vs. Reactor-driven version-detection printing).

---

17 — Error handling, signals & emergency cleanup

- Signals registered: SIGINT, SIGSEGV, SIGABRT, SIGTERM, SIGFPE, SIGBUS, SIGILL, SIGSYS, SIGPIPE, SIGXCPU, SIGXFSZ.
- SIGINT sets `terminate_flag` for cooperative shutdown (checked throughout the io_uring loops, the Reactor's `OneShotSignal::wait_interruptible`, and the Shodan-enrichment loop).
- Other fatal signals trigger `emergency_cleanup()` (closes tracked sockets/rings, attempts to join/detach tracked threads) before re-raising the default handler.
- `read_ports_from_file`/`read_services_from_file`/IP-range file loading all use `mmap` with RAII guard structs to guarantee `munmap`/`close` on every return path.

---

18 — Performance tuning (all knobs & recommendations)

- `--send-uring` / `--rcv-uring`: io_uring depths, {2,4,6,8,16,32,64,128,256,512,1024,2048,4096}. Larger improves throughput but increases memory.
- `--sqpoll`: removes the submit-side syscall at the cost of a dedicated kernel polling thread — most useful on a scan issuing a very high send rate continuously; not worth it for small/bursty scans.
- `-b`: batch size — larger batches mean more parallel packet generation per step, at the cost of more outstanding state to track.
- `--port-timeout` / `--set-rtt`: bound and seed the adaptive per-port timeout; tighten the floor on known-fast local networks, widen it for high-latency/WAN targets.
- `--rcvbuf`: raise this if you're scanning at a high packet rate and seeing dropped replies (check for kernel-side drops via `/proc/net/netstat` / `ss -s`).
- `-sV`'s `--sv-timeout`/`--connect-timeout`: the async_io Reactor's adaptive-connect-timeout logic (§6.2) means these mostly matter as an initial/ceiling value once a shard has enough RTT samples — don't assume every connection actually waits the full configured timeout.
- `--jitter`/`--rate`/`--bandwidth`/`--batch-delay`: politeness/stealth knobs that trade scan speed for a less bursty traffic pattern.

Practical steps:
1. Start with default uring depths; only raise `--send-uring`/`--rcv-uring` once you've confirmed the network path (not the local host) is the bottleneck.
2. Watch for dropped receives before assuming a target is actually filtered — raise `--rcvbuf` first.
3. For `-sV` on many hosts, watch out for `--intensity` above the default: intensity 9 disables the soft-match service-name narrowing and will try every non-matching probe against every port, which is dramatically slower.

---

19 — Testing, debugging & capture tips

- Capture packets: `sudo tcpdump -i <iface> -w capture.pcap host <target_ip>`; Wireshark for TCP-option/TLS analysis.
- `--debug recv` (raw packet detail), `--debug demux`/`--debug strack` (packet routing / state-transition tracing), `--debug rtt`, `--debug ttl`/`--debug wsn` (§11), `--debug send`.
- `-sV --verbose` for a full staged trace of the version-detection attempt on a specific port.
- Common troubleshooting:
  - `io_uring_queue_init`/`io_uring_queue_init_params` failure → check liburing version and kernel support (especially for `IORING_SETUP_SINGLE_ISSUER`, a newer flag).
  - Socket creation failure → confirm CAP_NET_RAW or root.
  - No discovery replies but the target is genuinely up → try `-Pn` to bypass discovery, or check whether ICMP specifically (vs. the scanned protocol) is being filtered.
  - `--split` failing at `unshare()` → confirm CAP_SYS_ADMIN; failing at the netlink calls → confirm CAP_NET_ADMIN and that the base interface (auto-detected or `--split-iface`) actually exists.

---

20 — Security, legal & operational considerations

- Legal: scanning without authorization is potentially illegal and unethical, regardless of which subsystem you're using (raw scan, discovery, traceroute, or version detection).
- Operational impact: aggressive scanning (especially at high `--send-uring` depth with no `--jitter`/`--rate`) can saturate networks, trigger IDS/IPS, and generate audit-log noise on targets.
- `-G`'s RST-blocking `iptables` rule is **system-wide** for the duration of the scan: it affects every process on the host, not just shiv, and can cause unrelated applications' TCP connections to hang if they happen to need to send an RST while the rule is active. Use on a dedicated scanning host/isolated network, and note that `RstBlockGuard`'s destructor removes the rule on any exit path (including signals that reach `emergency_cleanup`) — but a `SIGKILL` (which cannot be caught) will leave the rule in place; check `iptables -L OUTPUT` after any crash and clean up manually if needed.
- Malformed packets and checksum/fragmentation manipulations can crash buggy stacks — use on lab networks first.
- Avoid scanning cloud providers without permission — many have strict scanning policies; the bundled IP-range database (§14/§15) can help you recognize when a target actually belongs to a major cloud/CDN provider before you scan it.

---

21 — Known limitations & recommended future work

Limitations:
- A few numeric CLI options (`--mss` above 66666, `--ws` above its nominal range) currently warn but do not reject out-of-range input — don't rely on validation alone.
- `--connect-timeout`'s stated default ("same as `--sv-timeout`") does not match the actual fallback logic (`min(3, timeout_sec)`) in `capture_tcp`/`capture_ssl` — worth fixing so the help text and behavior agree.
- `TlsCertInfo::print()` currently builds its formatted output but the function that would emit it to the stream is not wired up to actually write anything — verbose TLS-cert output is effectively a no-op right now.
- No automated retries across batches for failed host resolution beyond immediate exits.
- SecurityTrails/Shodan integrations have limited handling for API rate limiting.
- The macro-batch model (§16) has a fixed 5-second inter-batch pause with no CLI knob to tune or disable it.

Recommended future work:
- Add an optional pcap-export/dry-run mode for validating crafted packets without sending them.
- Add a CLI knob for the inter-batch pause (or make it adaptive to batch size).
- Fix the `--connect-timeout` default mismatch and the dead `TlsCertInfo::print()` path.
- Add unit/integration tests and CI.
- Consider an optional privilege-drop path (drop root/CAP_NET_RAW after socket setup) to reduce the attack surface of running as root throughout the whole scan.

---

22 — Appendix: example commands & workflows

1. Basic SYN scan:
   `sudo ./shiv 192.168.1.71 -p 22,80`
2. CIDR scan with larger io_uring depths:
   `sudo ./shiv 10.0.0.0/24 --send-uring 256 --rcv-uring 128`
3. Discover live hosts first, then scan:
   `sudo ./shiv 10.0.0.0/24 -sn -p 1-1024`
4. Version-detect open ports with TLS verification:
   `sudo ./shiv example.com -p 443 -sV --tls-verify --tls-sni example.com`
5. Force an HTTP probe and save the raw response:
   `sudo ./shiv 203.0.113.5 -p 8080 -sV --force-http --save resp.bin`
6. IPv6 traceroute:
   `sudo ./shiv 2001:db8::1 --traceroute -6`
7. Run the scan inside an isolated namespace:
   `sudo ./shiv 192.168.1.71 -p 22,80 --split --split-ip 192.168.2.50/24 --split-gw 192.168.2.1`
8. Graceful handshake with RST-blocking:
   `sudo ./shiv 198.51.100.12 -p 22 -G`
9. Inject a TFO cookie (string form):
   `sudo ./shiv 203.0.113.5 -p 80 --inj-tfo-cookie str:hacker`
10. SecurityTrails subdomain enumeration:
    `sudo ./shiv example.com -p 22 --trail <api-key>`

---

23 — Feature → Implementation mapping (quick reference)

- io_uring raw scan send/recv → scan.cpp: `send_tcp_packets()`, `receive_response()`, `send_arp_request()`, `receive_arp_reply()`
- io_uring host discovery → icmp_ping.hpp: `icmp_ping_sweep`, `icmp6_ping_sweep`, NDP sweep, `tcp_syn_probe_sweep`
- epoll Reactor (version detection transport) → async_io.h/async_io.cpp: `Reactor`, `run_blocking()`, `shared_reactor()`
- Version-detection matching engine → probe.h/probe.cpp: `AllProbes`, `ServiceProbe`, `ServiceProbeMatch`, `ProbeEngine`
- Version-detection response capture → control.cpp: `capture_tcp`/`capture_ssl`/`capture_udp`/`capture_mqtt`, `run_version_probe()`
- PacketBufferPool → scan.cpp
- ARP resolution → scan.cpp: `send_arp_request`/`receive_arp_reply`
- Packet building & options → scan.cpp
- IPv6 extension headers → main.cpp: `parse_hop_option`/`parse_dest_option`/`parse_route_option`/`parse_ah_option`/`parse_esp_option`/`parse_flow_option`/`parse_chain_option`/`parse_stop_option`
- Traceroute → traceroute.hpp/traceroute.cpp
- Namespace splitting → netns_split.hpp/netns_split.cpp
- Anomaly analysis → anomaly_analysis.hpp/anomaly_analysis.cpp
- CLI parsing & orchestration → main.cpp
- Ports parsing → utils.cpp: `parse_ports()`, `read_ports_from_file()`
- Services mapping → utils.cpp: `read_services_from_file()`
- IP-range/provider lookup → utils.cpp: `load_ip_range_databases()`/`lookup_ip_provider()`
- Shodan/SecurityTrails → public_db.cpp

---

24 — Appendix: port-state determination reference

## Reference: TCP 3-way handshake (normal)
```
Client                      Server
  | --- SYN (connect) --->   |
  |                          |
  | <--- SYN/ACK (reply) --- |
  |                          |
  | --- ACK (complete) --->  |
  |                          |
(connected)
```

- **open** — SYN/ACK received in response to a SYN. Typical scan: `-sS`. The scanner sends an RST after the SYN/ACK to avoid completing the handshake (unless `-G` is set, in which case it completes the handshake and closes gracefully — see §6.7).
- **closed** — RST received in response to a probe. The port exists but isn't accepting connections.
- **filtered** — no response after retries; a firewall/filter is likely dropping the probe.
- **unfiltered** — seen on ACK scans (`-sA`): the target responds with an RST to an unsolicited ACK, proving the host is reachable without indicating whether the port is open or closed.
- **confused** — inconsistent/unexpected responses, most often on XMAS/NULL/FIN scans, where OS/firewall behavior toward unusual flag combinations varies widely.

Practical guidance:
- Default SYN scan (`-sS`) for fast, reliable open/closed detection.
- If a port comes back **filtered**, an ACK scan (`-sA`) can tell you whether the host is reachable at all (unfiltered) versus genuinely dropping the specific probe.
- **confused** results from XMAS/NULL/FIN warrant cross-checking with SYN/ACK and, where relevant, a longer timeout.
- With `-sV` layered on top, an `open` port additionally gets a service/product/version guess (or a fingerprint block if nothing in the probe database matched) — see §8 and §24's summary-line format in §15.