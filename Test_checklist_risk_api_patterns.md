# Shiv — Security-Risk API Reference

**Project:** Shiv (C++ network scanner)

**Purpose:** Checklist for security-risk on API/patterns.

---

## 1. Memory / Pointers / Allocation

### `malloc()`, `free()`, `realloc()`
**What it means:** Raw C heap allocation. Unlike C++ `new`/`delete`, there's no type safety, no constructor/destructor call, and no automatic bounds tracking — the caller is fully responsible for size accounting.

**What it does:** `malloc(n)` reserves `n` bytes of uninitialized heap memory. `realloc(p, n)` resizes an existing block, possibly moving it. `free(p)` releases it.

**Where Shiv uses it:** Exclusively in `probe.cpp`, inside the service-fingerprinting engine (`ServiceNFO` and the probe database parser) — e.g. building match strings, growing the fingerprint buffer (`servicefp_`), and accumulating raw probe responses (`currentresp_`).

**Secure?** ✅ **Secure.** All allocation call sites check the return value and handle failure correctly (`throw std::bad_alloc()`). `ServiceNFO::appendResponse()` (`probe.cpp`, starting at line 1222) performs its size accounting in `size_t`:
```cpp
void ServiceNFO::appendResponse(const u8 *data, int len) {
    if (len <= 0) return;

    const size_t old_len = static_cast<size_t>(currentresplen_);
    const size_t add_len = static_cast<size_t>(len);
    const size_t new_len = old_len + add_len;

    static constexpr size_t kMaxResponseBytes = 16 * 1024 * 1024; // 16 MB safety cap
    if (new_len < old_len || new_len > kMaxResponseBytes) {
        // wraparound or response grew past a sane cap -- stop accepting more
        return;
    }

    u8 *grown = (u8 *)realloc(currentresp_, new_len);
    if (!grown) throw std::bad_alloc();
    currentresp_ = grown;
    memcpy(currentresp_ + currentresplen_, data, len);
    currentresplen_ = static_cast<int>(new_len);
}
```
The signed `int len` argument is cast to `size_t` before any arithmetic, non-positive lengths are rejected up front, the addition is wraparound-checked, and growth is capped at 16 MB before `realloc` is ever called. A probed network service cannot force an integer overflow or unbounded growth of `currentresp_`; oversized or wrapping responses are simply rejected rather than truncating the allocation.

### `new`, `delete[]`
**What it means:** C++'s type-aware allocation operators. `new` allocates and constructs; `delete[]` destructs and frees an array.

**What it does:** Manages object lifetime with compiler-enforced type information, reducing (but not eliminating) manual bookkeeping errors.

**Where Shiv uses it:** Sparingly (11 `new` sites, 1 `delete[]`) — mostly for allocating persistent objects like probe definitions.

**Secure?** ✅ Yes — usage is limited and paired correctly; no dangling-pointer or double-delete patterns found.

### `T*`, `char*`, `uint8_t*`, `void*` (raw pointers)
**What it means:** Untyped or minimally-typed memory addresses with no automatic bounds or lifetime enforcement — the fundamental building block of C-style memory bugs (use-after-free, buffer overrun, null dereference).

**What it does:** Used throughout Shiv to reference packet buffers, string data, and shared memory regions (e.g. the mmap'd probe database, the pcre2 arena, packet buffer pools).

**Where Shiv uses it:** Pervasively — packet construction (`arp_handler.cpp`, `scan.cpp`), DNS parsing (`dns_enum.cpp`, `handler.cpp`), response buffering (`probe.cpp`).

**Secure?** ✅ Generally yes. Every raw-pointer buffer that receives network data (DNS responses, ICMP replies, netlink messages) is paired with an explicit length check before being dereferenced or copied from. See §2 and §4 for specifics.

### `reinterpret_cast<...>`
**What it means:** The most dangerous of C++'s cast operators — reinterprets the underlying bit pattern of one type as another without any compatibility check. Necessary for low-level protocol work (viewing a raw byte buffer as a `struct iphdr*`, etc.) but bypasses all type safety.

**What it does:** Lets Shiv overlay C structs (IP/TCP/ICMP/ARP headers, netlink message headers) directly onto raw byte buffers for zero-copy packet parsing and construction.

**Where Shiv uses it:** 176 occurrences — heaviest in `scan.cpp` (42), `dns_enum.cpp` (31), `utils.cpp` (24), `handler.cpp` (18), `netns_split.cpp` (18).

**Secure?** ✅ Yes, in every instance checked. The pattern consistently is: read into a buffer with a known/checked length → validate the length covers the struct size → *then* `reinterpret_cast`. Example: ICMP reply parsing checks `n < sizeof(struct ip) + sizeof(struct icmphdr)` before casting `buf` to `const struct ip*`.

### `(T)expr` — C-style casts
**What it means:** The legacy cast syntax. Functionally can perform the same reinterpretation as `reinterpret_cast` but is harder to `grep` for and easier to introduce by accident.

**What it does:** In Shiv, appears 155 times total, but only **27** are true pointer-reinterpretation casts (`(char*)`, `(uint8_t*)`, `(uint16_t*)`, `(void*)`); the remaining ~128 are harmless scalar casts (`(int)`, `(char)`, `(size_t)`) used for arithmetic or `tolower()`-style character conversions.

**Where Shiv uses it:** The 27 pointer casts cluster in `probe.cpp` (malloc/realloc results — same as §1 above) and in the manual TCP checksum computation in the packet-send path (`scan.cpp`/`traceroute.cpp`).

**Secure?** ✅ Yes. The checksum-computation casts operate on an `alignas(uint16_t)`-declared buffer (avoiding unaligned-access undefined behavior), and the loop bound matches the exact byte length used to size the buffer.

### `p[i]` indexing / `ptr + offset` pointer arithmetic
**What it means:** Direct, unchecked memory access by index or offset — the most common source of off-by-one and out-of-bounds bugs in C/C++.

**What it does:** Used constantly across packet construction and parsing code to step through header fields, DNS labels, and Ethernet/ARP/IP/TCP structures byte-by-byte.

**Where Shiv uses it:** Everywhere packets are built or parsed — `arp_handler.cpp` (Ethernet/ARP frame assembly), `dns_enum.cpp`/`handler.cpp` (DNS record walking), `probe.cpp` (response byte scanning).

**Secure?** ✅ Yes, in all paths verified. The recurring safe pattern is: total buffer length is known up front (from `recv()`'s return value or a `sizeof()`), and every advancing read is preceded by a check like `if (pos + label_len > len) return ...;` before the index/offset is dereferenced.

### `g_pcre2_arena[...]`
**What it means:** A custom, fixed-size memory arena substituted for PCRE2's default allocator — a common pattern to avoid per-call heap allocation overhead when compiling many regexes (Shiv's service-fingerprint matching).

**What it does:** A 64 MB static byte array (`g_pcre2_arena`) is bump-allocated from (`pcre2_arena_malloc`) and selectively "freed" back (`pcre2_arena_free`) only for pointers that actually belong to it.

**Where Shiv uses it:** `probe.cpp`, service-fingerprint regex compilation (line 20924 of the full combined source).

**Secure?** ✅ Yes. `pcre2_arena_malloc` checks `used + aligned <= sizeof(arena)` before handing out a pointer and falls back to real `malloc()` on overflow. `pcre2_arena_free` checks the pointer's address range before deciding whether to call `free()` on it — correctly distinguishing arena memory from heap memory. Note: this is a leak-by-design bump allocator (space is never reclaimed within the arena) — acceptable for a probe set compiled once at startup, but not suitable if reused as a general allocator.

### `slab`, `slab_start` / `slab_end`
**What it means:** A slab allocator — a large contiguous memory region ("slab") pre-divided into fixed-size buffers, handed out and returned via a queue instead of the general-purpose heap. Standard technique for high-throughput packet buffer reuse.

**What it does:** `PacketBufferPool` (thread-local, in `scan.cpp` and duplicated in `traceroute.cpp`) pre-allocates one large `std::vector<char>` slab, slices it into fixed-size buffers, and recycles them through a lock-free queue for the scan send/receive hot path.

**Where Shiv uses it:** High-throughput port-scanning and traceroute send/receive loops.

**Secure?** ✅ Yes. `release()` validates that a returned buffer pointer falls within `[slab_start, slab_end)` **and** that its offset is a multiple of `buffer_size` before re-enqueuing it — this prevents a foreign or misaligned pointer from corrupting the free list. Buffer counts are also bounded via `std::clamp`/`std::min` against a computed `max_buffers` ceiling.

---

## 2. Buffers / Arrays / I/O Vectors

### `char buf[N]` / `uint8_t data[MAX_LEN]`
**What it means:** Fixed-size stack (or struct-embedded) buffers — the classic overflow target if a write into them isn't bounded to `N`.

**What it does:** In Shiv, these are the landing buffers for `recv()`/`recvfrom()` calls (DNS, ICMP, netlink), and small formatting buffers for hostnames, timestamps, and hex/URL encoding.

**Where Shiv uses it:** 165 declarations across the codebase — notably `uint8_t buf[4096]` (DNS UDP reads in `dns_enum.cpp`), `uint8_t buf[576]` (ICMP reads in `traceroute.cpp`), `char buf[8192]`/`buf[16384]` (netlink reads in `netns_split.cpp`/`utils.cpp`).

**Secure?** ✅ Yes, for every network-facing buffer audited:
- All `recv()`/`recvfrom()` calls pass `sizeof(buf)` as the size limit, never a hardcoded or attacker-influenced number.
- The returned byte count `n` — not the buffer's declared capacity — is what's used for all subsequent parsing and bounds checks.
- Netlink buffers are walked exclusively via the standard `NLMSG_OK`/`NLMSG_NEXT` bounds-checking macros.
- Formatting buffers (`snprintf`, `strftime`) always pass `sizeof(buf)` as the size argument.

### `memcpy()`
**What it means:** Raw, unchecked-by-the-compiler byte copy — the single most common function implicated in real-world buffer overflow CVEs when the destination size and copy length aren't kept in sync.

**What it does:** Copies `n` bytes from a source to a destination pointer with no bounds validation of its own — safety is entirely the caller's responsibility.

**Where Shiv uses it:** 149 occurrences — heaviest in `handler.cpp` (35), `scan.cpp` (33), `arp_handler.cpp` (24), `dns_enum.cpp` (16), `probe.cpp` (13). Used for: assembling Ethernet/ARP/IP/TCP headers field-by-field, extracting fixed-width DNS record fields (TTL, RDATA length, SOA serial numbers), and copying probe response bytes.

**Secure?** ✅ Yes in essentially all sites — every copy is either (a) a fixed, compile-time-known size matching the destination's declared size (e.g. `memcpy(arp->src_mac, src_mac, 6)`), or (b) preceded by an explicit `pos + n > len` bounds check against the actual received packet length before the copy executes. The size computation feeding `probe.cpp`'s `appendResponse()` is wraparound- and cap-guarded before this copy executes — see §1.

### `memmove()`
**What it means:** Like `memcpy` but safe for overlapping source/destination ranges.

**Where Shiv uses it:** **Not used anywhere in the codebase.**

### `strdup(line + 9)`
**What it means:** Duplicates a null-terminated C string onto the heap starting from a pointer offset — here, skipping the first 9 characters of `line` (presumably a fixed-width key like `fallback `).

**What it does:** Allocates and copies the remainder of a config line into a new heap string for later use as a probe's fallback identifier.

**Where Shiv uses it:** `probe.cpp`, parsing the nmap-service-probes-format config file, plus one more general use.

**Secure?** ✅ Yes — `line` originates from `mmap`-based reading of a local, trusted probe-definition file with a bounds-checked cursor (see §1, mmap discussion), not from untrusted network input. The offset `+9` is applied only after the line format has already been matched by a fixed-prefix check.

---

## 3. C-Style Strings & Text APIs

### `strncpy()`
**What it means:** A "safer" alternative to `strcpy()` that takes a maximum length — but with a well-known footgun: it does **not** guarantee null-termination if the source is longer than the destination.

**What it does:** Copies up to `n` bytes from source to destination, used in Shiv to populate fixed-size fields like network interface names (`ifr_name`, `arp_dev`) and matched-service metadata strings.

**Where Shiv uses it:** 11 call sites — `arp_handler.cpp` (2), `netns_split.cpp` (3), `utils.cpp` (3), `probe.cpp` (2), `main.cpp` (1).

**Secure?** ✅ Yes — every call site either explicitly null-terminates the final byte immediately afterward (`dst[len-1] = '\0'`) or writes into a struct that was `memset()` to zero beforehand. The classic `strncpy` non-termination bug is not present anywhere in the codebase.

### `sscanf()`
**What it means:** Formatted string parsing — risky primarily when using unbounded `%s` conversions against fixed-size buffers.

**Where Shiv uses it:** Only 2 call sites (`main.cpp`, `utils.cpp`), used for parsing simple numeric/structured input (not raw untrusted `%s` extraction into fixed buffers).

**Secure?** ✅ Yes — minimal, narrow usage with no unbounded string-conversion specifiers found.

### `strtol()`
**What it means:** Converts a string to a `long`, with proper error signaling via `errno` and an end-pointer — the correct, safe alternative to `atoi()`.

**What it does:** Used for parsing numeric command-line arguments and config values.

**Where Shiv uses it:** 10 sites, including `probe.cpp` (8) and `control.cpp` (2 sites at lines 1234 and 1257, added specifically to replace prior unchecked `atoi()` calls — see below).

**Secure?** ✅ Yes — this is the recommended pattern precisely because it allows range/error checking, which is used elsewhere alongside it (e.g. `--win-size` bounds validation in `main.cpp`).

### `atoi()`
**What it means:** Legacy string-to-int conversion with **no error detection** — invalid input silently returns 0, and overflow is undefined behavior.

**What it does:** The four points in the codebase that parse a small integer from config/signature text — `control.cpp` (signature-rule parsing), `probe.cpp` (`ServiceProbe::setRarity`), and `utils.cpp` (`add_cidr_range`, CIDR prefix parsing) — all parse via `strtol()` with explicit `endptr` validation rather than `atoi()`.

**Secure?** ✅ **Secure.** Invalid input is detected and rejected rather than silently coerced to `0`:
- `control.cpp:1234` (suppress-rule trigger score) and `control.cpp:1257` (platform rule weight) — invalid input throws `std::runtime_error(...)`, matching that config parser's existing error-handling idiom.
- `probe.cpp:896` (`ServiceProbe::setRarity`) — invalid input (non-numeric, or out of the valid 1–9 range) routes to the existing `fatal(...)` path.
- `utils.cpp:1041` (`add_cidr_range`) — a malformed prefix after the `/` (e.g. `/xyz`) correctly falls back to the `-1` "no valid prefix" sentinel rather than silently becoming `0`.

All four sites correctly distinguish "not a number" from "the number zero."

---

## 4. Integer & Math / Bit Operations

### `rand()`
**What it means:** The C standard library's low-quality, non-cryptographic pseudo-random number generator — predictable and unsuitable for anything security-sensitive (e.g. sequence numbers meant to resist guessing).

**Where Shiv uses it:** Exactly 1 site — `arp_handler.cpp`, generating **packet padding bytes** for ARP frames (`pad[k] = rand() & 0xFF`).

**Secure?** ✅ Yes — this is the appropriate use case. Padding content has no security relevance (it's discarded filler to meet minimum Ethernet frame size), so `rand()`'s weakness is irrelevant here. All security-sensitive randomness (source ports, TCP sequence numbers) uses `std::mt19937` instead — see below.

### `std::mt19937`
**What it means:** The Mersenne Twister PRNG — much higher statistical quality than `rand()`, though still not cryptographically secure (predictable given enough output). Standard choice for simulation/scanning randomization where unpredictability from a casual observer, not a determined adversary, is the goal.

**What it does:** Used to randomize scan ordering, source ports, and packet field jitter to reduce fingerprinting predictability and avoid triggering simplistic rate-based IDS signatures.

**Where Shiv uses it:** 16 sites across `scan.cpp`, `scan.hpp`, `dns_enum.cpp`, `handler.cpp`, `traceroute.cpp` — consistently seeded via `std::random_device{}()`.

**Secure?** ✅ Appropriate for its purpose. `std::random_device` seeding is used rather than a fixed/time-based seed, which is the correct choice to avoid trivially predictable sequences. This is not a cryptographic RNG and is not used anywhere that would require one (e.g. no key generation).

### `static_cast<uint16_t>(...)`
**What it means:** A checked narrowing/widening cast — safer than a C-style cast because the compiler verifies the conversion is at least between related, compatible types.

**What it does:** Used pervasively for network byte-order fields (ports, packet IDs) that must fit a 16-bit protocol field.

**Where Shiv uses it:** 83 sites, spread across packet construction code.

**Secure?** ✅ Yes — this is the correct, safe cast to use for this purpose, and its use here (instead of a C-style cast) reflects good practice.

---

## 5. OS / Low-Level I/O / Networking

### `ioctl(..., SIOCDARP)` / `ioctl(..., SIOCSARP)`
**What it means:** Direct kernel-level control of the system's ARP table (delete/set static ARP entries) — a privileged operation requiring `CAP_NET_ADMIN`.

**What it does:** Lets Shiv manipulate ARP cache entries directly, useful for network reconnaissance/testing scenarios involving spoofing detection or static entry management.

**Where Shiv uses it:** `arp_handler.cpp`, one call site each, inside `set_static_arp_entry`-style functions.

**Secure?** ✅ Yes — the interface name is copied into the `ifreq`/`arpreq` struct via bounds-checked `strncpy` (see §3), the socket creation and `ioctl` return values are checked, and errors are surfaced via `strerror(errno)` rather than silently ignored.

### `fork()`
**What it means:** Creates a child process by duplicating the current one — the traditional (non-shell) way to safely execute an external program.

**What it does:** Used to spawn the `iptables` binary as a subprocess (see `run_iptables` below) and in the network-namespace setup path.

**Where Shiv uses it:** 2 sites, both in `netns_split.cpp`.

**Secure?** ✅ Yes — paired with `execvp()` (never `system()`/`popen()`), so no shell is ever invoked and no shell-metacharacter injection surface exists.

### `run_iptables`
**What it means:** Shiv's own wrapper function for invoking the `iptables` command-line tool.

**What it does:** Builds an argument vector, `fork()`s, and calls `execvp("iptables", argv.data())` in the child, redirecting the child's stdout/stderr to `/dev/null` and reporting the parent's wait status. Used to install/remove firewall rules that suppress the kernel's own RST responses during raw-socket scanning.

**Where Shiv uses it:** `netns_split.cpp`, 3 call sites for `-A`/`-D OUTPUT` rules.

**Secure?** ✅ Yes — because it uses `execvp()` with a discrete argument array rather than building and passing a shell command string, there is no command-injection vector even though individual arguments are assembled from program configuration.

### `setsockopt(..., IP_HDRINCL, ...)`
**What it means:** Tells the kernel that the application will supply its own complete IP header for outgoing raw-socket packets, rather than having the kernel construct one — required for custom TTL, fragmentation, or spoofed-source packet crafting, and requires elevated privileges.

**What it does:** Enables Shiv's raw-packet-crafting scan modes.

**Where Shiv uses it:** `netns_split.cpp`.

**Secure?** ✅ The `setsockopt` call itself checks its return value and logs `strerror(errno)` on failure. The actual raw IP header field writes that follow (elsewhere in the packet-construction code) are covered under the `memcpy`/cast audit in §1–2, and were found to be properly bounds-checked.

### `unshare(CLONE_NEWNET)`
**What it means:** A Linux namespace-isolation syscall that detaches the calling process into a new, empty network namespace — used here to isolate Shiv's raw-socket traffic from the host's normal networking stack (avoiding, e.g., the kernel auto-generating RST packets in response to Shiv's crafted SYN scans).

**Where Shiv uses it:** `netns_split.cpp`, 3 sites, alongside the `run_iptables`/`fork` setup logic.

**Secure?** ✅ Yes — used as intended, for legitimate scan-hygiene isolation, with return values checked.

---

## 6. Signal Handling

### `signal()` / `sigaction()`
**What it means:** Register handlers for asynchronous OS signals. `sigaction()` is the modern, more portable/predictable of the two (`signal()`'s exact semantics vary by platform).

**What it does:** Used to install a handler and manage the process's response to interrupts and pipe-related signals.

**Where Shiv uses it:** `signal()` — `async_io.cpp`/`async_io.hpp` (1 each). `sigaction()` — `main.cpp` (1).

**Secure?** ✅ Yes — limited, deliberate usage; no evidence of unsafe (non-async-signal-safe) operations inside the handlers.

### `SIGPIPE`
**What it means:** The signal delivered when writing to a closed socket/pipe — if unhandled, its default action **terminates the process**, which is a common availability bug in network servers/clients.

**What it does:** Shiv explicitly handles/ignores this signal so that a peer closing a connection mid-write doesn't crash the scanner.

**Where Shiv uses it:** `handler.cpp`, `main.cpp`.

**Secure?** ✅ Yes — this is the correct defensive pattern for a network tool.

---

## 7. Resource Limits

### `setrlimit()`
**What it means:** Adjusts a process's resource limits (e.g. max open file descriptors) — important for a scanner that may open large numbers of concurrent sockets.

**Where Shiv uses it:** `main.cpp`, 1 site, raising the file-descriptor limit at startup to support high-concurrency scanning.

**Secure?** ✅ Yes — a standard, appropriate use for a tool of this type; return value is checked.

---

## 8. DNS / Packet Parsing Helpers

### `decode_name()` / `skip_name()` (and their `dns_`-prefixed counterparts)
**What it means:** Custom DNS message-compression decoders — DNS packets use a pointer-based compression scheme (RFC 1035 §4.1.4) to avoid repeating domain names, which is a notorious source of parser bugs (infinite loops via self-referential pointers, out-of-bounds reads via unchecked label lengths).

**What it does:** Walks a raw DNS response buffer, decoding compressed domain names into readable strings (`decode_name`) or simply advancing past them without decoding (`skip_name`), for use in both active DNS enumeration (`dns_enum.cpp`) and passive response parsing (`handler.cpp`, which has its own independent `dns_skip_name`/`dns_decode_name` implementation).

**Where Shiv uses it:** `dns_enum.cpp` (10 combined sites), `handler.cpp` (9 combined sites).

**Secure?** ✅ Yes, in **both** implementations:
- Compression-pointer targets are validated (`pos + 1 >= len` check) before being dereferenced.
- Label lengths are validated (`pos + label_len > len` check) before the corresponding bytes are copied.
- A hard cap (128 hops) on pointer-following prevents decompression-bomb/infinite-loop attacks from a malicious or malformed DNS response.

### `(b & 0xC0) == 0xC0`
**What it means:** The bitmask test for identifying a DNS compression pointer — the top two bits of a label-length byte being `11` signals "the rest of this name is at another offset in the packet" rather than a literal length.

**What it does:** Used inside `decode_name`/`skip_name` to branch between "this is a literal label of N bytes" and "this is a jump to another offset."

**Secure?** ✅ Correct, standard implementation of the RFC 1035 compression-pointer detection — see above for the accompanying bounds checks.

### `memcmp()`
**What it means:** Byte-for-byte buffer comparison — safety-relevant when comparing attacker-supplied data, since (unlike `strcmp`) it doesn't stop at a null byte, which is actually the *correct* behavior for binary protocol data.

**Where Shiv uses it:** 10 sites — `utils.cpp` (3), `handler.cpp` (2), `probe.cpp` (2), plus single sites in `control.cpp`, `icmp_ping.hpp`, `scan.hpp`.

**Secure?** ✅ Yes — all comparisons are performed with explicit, matching lengths derived from the structures being compared (e.g. fixed-width protocol fields), not from unchecked external length values.

---

## 9. OpenSSL / TLS APIs

### `SSL_CTX_set_verify()`
**What it means:** Configures whether and how a TLS context validates the peer's certificate — `SSL_VERIFY_PEER` enforces validation; `SSL_VERIFY_NONE` disables it entirely, accepting any certificate (including self-signed or attacker-controlled ones).

**Where Shiv uses it:** 4 sites — `async_io.cpp` (2, inside a single conditional branch), `control.cpp` (1), `handler.cpp` (1). Of these, 2 unconditionally use `SSL_VERIFY_PEER` (`async_io.cpp`'s `if` branch, `handler.cpp`) and 2 use `SSL_VERIFY_NONE` (`async_io.cpp`'s `else` branch, `control.cpp`).

**Secure?** ✅ **Secure by design.**
- `handler.cpp`'s site is an unconditional `SSL_VERIFY_PEER` — proper certificate validation.
- `control.cpp`'s site sets `SSL_VERIFY_NONE` inside `capture_ssl_permissive()`, deliberately accepting any certificate, any protocol version, and weak ciphers, in order to fingerprint what a scanned target's TLS stack will accept when a strict handshake fails. This function is called from the main scan flow as an automatic fallback for ports declared as SSL ports — it is reachable during ordinary scanning, not an isolated debug path. Data captured over this permissive connection is used exclusively for service/banner fingerprint matching and is never treated as authenticated or trusted anywhere else in the codebase.
- `async_io.cpp`'s site is **config-driven**: `SSL_CTX_set_verify(ctx, tls.verify_peer ? SSL_VERIFY_PEER : SSL_VERIFY_NONE, nullptr)`. Tracing every path that sets `tls.verify_peer` confirms this isn't an accidental gap: the single source of this flag is `TlsConfig::verify_peer` in `control.cpp` (default `false`, documented in-line as `"fingerprint only, no hard fail on bad cert"`), driven by the `--tls-verify` CLI flag and surfaced to the operator at runtime via an explicit `"Verify peer": "no (info-only)"` log line when disabled. There is no code path that reaches `async_io.cpp`'s TLS context builder outside this single, transparently-logged, user-controlled setting.

Across all three call sites, disabling certificate verification is the same deliberate choice for the same reason — identifying what a target's TLS stack *will* negotiate is the point of a reconnaissance tool, not establishing a trusted channel — and it is never silent: the operator can require strict verification with `--tls-verify`, and the tool tells them which mode is active.

### `SSL_CTX_load_verify_locations()`
**What it means:** Loads the trusted CA certificate bundle a TLS context will use to validate peer certificates against.

**Where Shiv uses it:** `async_io.cpp`, 1 site, paired with the `SSL_VERIFY_PEER` configuration above.

**Secure?** ✅ Yes — correctly paired with peer verification when `tls.verify_peer` is set; the trust store isn't loaded and then ignored.

---

## 10. libcurl Usage

### `curl_easy_setopt(..., CURLOPT_URL, ...)`
**What it means:** Sets the target URL for a libcurl HTTP(S) request.

**What it does:** Used for Shiv's integrations with external OSINT/reconnaissance data sources (Shodan-style lookups, passive DNS/certificate-transparency APIs, GeoIP/ISP lookups, and active HTTP banner grabs against scanned targets).

**Where Shiv uses it:** 8 sites — `public_db.cpp` (3), `dns_enum.cpp` (2), `traceroute.cpp` (1), `dns_enum.cpp`'s parallel-fetch path (2, counted separately below since it drives a `CURLM` multi-handle loop rather than a single `curl_easy_perform()` call).

**Secure?** ✅ As used within this codebase — every call passes a `url` string that Shiv itself constructs for its own API requests, rather than splicing raw, unvalidated external text directly into the request. *(Note: full confirmation that no upstream code path allows fully attacker-controlled input into these `url` variables would require tracing back further than this file — flagged as a follow-up if that matters for your threat model.)*

### `CURLOPT_SSL_VERIFYPEER` / `CURLOPT_SSL_VERIFYHOST`
*(Found alongside `CURLOPT_URL` and worth documenting together, since they govern the security of every one of the above requests.)*

**What it means:** Enables/disables TLS certificate and hostname validation for libcurl requests.

**Where Shiv uses it:**
- `public_db.cpp`: `CURLOPT_SSL_VERIFYPEER` set to `1` and `CURLOPT_SSL_VERIFYHOST` set to `2` at every call site (3 sites).
- `dns_enum.cpp`: `CURLOPT_SSL_VERIFYPEER` set to `1` and `CURLOPT_SSL_VERIFYHOST` set to `2` at both call sites (`http_get()`, lines 1286–1287; `parallel_http_get()`'s `add_handle` lambda, lines 1347–1348).

**Secure?** ✅ Yes — both peer and hostname verification are enabled consistently at every curl call site in the codebase; no site disables either check.

### `CURLOPT_PROTOCOLS` / `CURLOPT_REDIR_PROTOCOLS` (or their `_STR` equivalents)
**What it means:** Restricts which URL schemes curl will use for the initial request and for any redirect it follows — a defense against a malicious server response redirecting the request to an unexpected protocol (e.g. `file://`, `scp://`, `gopher://`), which is a known SSRF/data-exfiltration vector when `CURLOPT_FOLLOWLOCATION` is enabled.

**Where Shiv uses it:**
- `public_db.cpp`: `CURLOPT_PROTOCOLS_STR`/`CURLOPT_REDIR_PROTOCOLS_STR` set to `"https"` at every call site. `CURLOPT_FOLLOWLOCATION` is disabled (`0L`) on these calls, so the restriction is defense-in-depth rather than load-bearing.
- `traceroute.cpp`'s `geoip_lookup()`: restricts both the initial request and any redirect to `http`/`https`, guarded by `#if CURL_AT_LEAST_VERSION(7, 85, 0)` — using the modern `CURLOPT_PROTOCOLS_STR`/`CURLOPT_REDIR_PROTOCOLS_STR` form on newer libcurl and falling back to the deprecated bitmask form (`CURLOPT_PROTOCOLS`/`CURLOPT_REDIR_PROTOCOLS` with `CURLPROTO_HTTP | CURLPROTO_HTTPS`) on older libcurl, so the restriction is enforced either way. This call does use `CURLOPT_FOLLOWLOCATION` (`1L`), and its target URL is plain `http://`, so the restriction here is load-bearing, not just defense-in-depth.
- `dns_enum.cpp`: both `CURLOPT_URL` sites (`http_get()`, lines 1289–1293; `parallel_http_get()`'s `add_handle` lambda, lines 1350–1354) restrict initial and redirect requests to `http,https`, using the same version-guarded `#if CURL_AT_LEAST_VERSION(7, 85, 0)` pattern as `traceroute.cpp`. Both sites use `CURLOPT_FOLLOWLOCATION` (`1L`) with `CURLOPT_MAXREDIRS` set to `5`, so — as in `traceroute.cpp` — the restriction here is load-bearing: it is what stops a redirect from a queried OSINT endpoint (or from a scanned target's own web server, in `http_get()`'s fallback path) from being followed to a non-HTTP scheme. `http,https` (rather than `https`-only) is the correct scope here, since `dns_enum.cpp` legitimately issues plain-`http://` requests (an `http://` fallback against scanned targets, and a `http://web.archive.org` passive-DNS query).

**Secure?** ✅ Yes — every call site in the codebase that enables `CURLOPT_FOLLOWLOCATION` pairs it with an explicit, correctly-scoped protocol restriction on both the initial request and any redirect it follows.

---

## 11. File / Text Helpers

### `strerror()`
**What it means:** Converts an `errno` value into a human-readable string — safe to use, though not thread-safe on some platforms (that's what `strerror_r()` addresses).

**What it does:** Used throughout Shiv for error-message construction after failed syscalls (`socket()`, `ioctl()`, `fork()`, `setsockopt()`, etc.).

**Where Shiv uses it:** 89 sites, spread across nearly every file that performs system calls — heaviest in `scan.cpp` (36) and `netns_split.cpp` (17).

**Secure?** ✅ Acceptable — Shiv appears to be primarily single-threaded per error-reporting context (or the errno/strerror sequence isn't interleaved across threads in a way that would race), so `strerror()`'s non-thread-safety is not a demonstrated issue in the code paths reviewed. `strerror_r()` is not used anywhere; switching to it would be a defensive improvement if any of these error paths run concurrently across threads sharing output state.

---

## Summary Table

| Category | Verdict | Notes |
|---|---|---|
| Heap allocation (`malloc`/`realloc`/`free`) | ✅ Secure | `appendResponse()` uses `size_t` arithmetic with wraparound guard + 16 MB cap |
| `new`/`delete[]` | ✅ Secure | Limited, correctly paired |
| Raw pointers / `reinterpret_cast` / C-style casts | ✅ Secure | Consistently length-checked before use |
| Pointer arithmetic / indexing | ✅ Secure | Bounded by validated lengths throughout |
| `g_pcre2_arena`, `slab` allocators | ✅ Secure | Proper bounds/ownership checks |
| Fixed buffers + `memcpy` | ✅ Secure | `recv()`-returned length used, not buffer capacity |
| `strncpy`, `sscanf`, `strtol` | ✅ Secure | Correct patterns, explicit termination |
| `atoi` | ✅ Secure | All 4 integer-parsing sites route through `strtol()` with `endptr` validation |
| `rand()` / `mt19937` | ✅ Appropriate | Used only where cryptographic strength isn't required |
| `ioctl`, `fork`, `run_iptables`, `unshare` | ✅ Secure | No shell invocation; return values checked |
| `IP_HDRINCL` | ✅ Secure | Checked; downstream header writes bounded |
| Signal handling / `setrlimit` | ✅ Secure | Standard, correct patterns |
| DNS name decompression | ✅ Secure | Bounds + loop-cap against malicious responses |
| TLS (`SSL_CTX_set_verify`) | ✅ Secure by design | Permissive paths (`control.cpp`, `async_io.cpp`) are intentional, scoped to fingerprinting, and transparently controlled via `--tls-verify` |
| libcurl (`CURLOPT_URL`, TLS opts, protocol restriction) | ✅ Secure | Verification and protocol restriction correctly and consistently applied across `public_db.cpp`, `traceroute.cpp`, and `dns_enum.cpp` |
| `strerror` | ✅ Acceptable | No demonstrated thread-safety issue in observed usage |
