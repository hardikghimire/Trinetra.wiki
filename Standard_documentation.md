# Shiv: Feature Documentation

Shiv is a C++ raw-socket network scanner built around a custom `io_uring` send/receive
engine, a full Ethernet/IP/TCP/UDP/IPv6 header-manipulation stack, an async HTTP/TLS
service-fingerprinting subsystem, passive and active LAN analysis tools, and a
Linux-namespace traffic-isolation mode. This document is an implementation-grounded
reference for every feature area in the codebase, organized to match the project's
feature map. Flag names, defaults, and value ranges are taken from the option table in
`parser.cpp`, the help text in `handler.cpp`'s `print_full_help()`, and the structures in
`scan.hpp` / `scan.cpp`, not paraphrased from memory.

> **Revision note.** This revision replaces the previous documentation. Sections 1–42 keep
> their original numbers (so existing cross-references still work) and were updated in
> place; sections 43–59 are new. The [Changelog](#changelog-since-the-previous-documentation)
> near the end lists every feature that was added, changed, or removed, and the
> [Resolved Inconsistencies](#resolved-inconsistencies-and-remaining-notes) section lists the help-text/parser
> disagreements that were found and how each was resolved.

---

## Table of Contents

1. [Port state determination](#1-port-state-determination-open--closed--filtered--unfiltered--confused)
2. [Target specification & parsing](#2-target-specification--parsing)
3. [DNS resolution](#3-dns-resolution)
4. [Reverse DNS (PTR) lookup with cache](#4-reverse-dns-ptr-lookup-with-cache)
5. [Public database enrichment (`--enum shodan`, `--enum trail:<key>`)](#5-public-database-enrichment)
6. [Service / version detection (`-sV`)](#6-service--version-detection)
7. [IPv6 dual-stack packet support](#7-ipv6-dual-stack-packet-support)
8. [IPv6 extension-header manipulation](#8-ipv6-extension-header-manipulation)
9. [Scan-type / flag-combination engine](#9-scan-type--flag-combination-engine)
10. [TCP option manipulation](#10-tcp-option-manipulation)
11. [IP header field control](#11-ip-header-field-control)
12. [Custom payload & packet-size control](#12-custom-payload--packet-size-control)
13. [Checksum manipulation](#13-checksum-manipulation)
14. [IP fragmentation & reassembly evasion](#14-ip-fragmentation--reassembly-evasion)
15. [Custom Ethernet/VLAN framing](#15-custom-ethernetvlan-framing)
16. [Per-attempt source-port control](#16-per-attempt-source-port-control)
17. [Host discovery](#17-host-discovery)
18. [Port-state classification & response processing](#18-port-state-classification--response-processing)
19. [Network-namespace isolation (`--split`)](#19-network-namespace-isolation)
20. [State-machine scan (full 4-way handshake)](#20-state-machine-scan-full-4-way-handshake)
21. [Traceroute](#21-traceroute)
22. [Anomaly / OS-fingerprint analysis](#22-anomaly--os-fingerprint-analysis)
23. [Debug/diagnostics subsystem](#23-debugdiagnostics-subsystem)
24. [io_uring ring management](#24-io_uring-ring-management)
25. [BPF packet filtering](#25-bpf-packet-filtering)
26. [RTT measurement & adaptive timeout](#26-rtt-measurement--adaptive-timeout)
27. [Rate limiting (pacing)](#27-rate-limiting-pacing)
28. [Bandwidth throttling](#28-bandwidth-throttling)
29. [Buffer pool & concurrency](#29-buffer-pool--concurrency)
30. [Multi-threaded scan orchestration](#30-multi-threaded-scan-orchestration)
31. [Scan duration & CPU-time accounting](#31-scan-duration--cpu-time-accounting)
32. [RAII-based resource management / scoped cleanup](#32-raii-based-resource-management--scoped-cleanup)
33. [Signal handling & emergency cleanup](#33-signal-handling--emergency-cleanup)
34. [Route/interface introspection (Netlink) & `--interface`](#34-routeinterface-introspection-netlink----interface-binding)
35. [Static ARP entry management & batched ARP resolution](#35-static-arp-entry-management--batched-arp-resolution)
36. [Local network diagnostics](#36-local-network-diagnostics)
37. [Cloud/CDN/Tor IP-range provider lookup](#37-cloudcdntor-ip-range-provider-lookup)
38. [Output & result saving](#38-output--result-saving)
39. [Port/service list parsing](#39-portservice-list-parsing)
40. [MAC vendor lookup](#40-mac-vendor-lookup)
41. [DNS enumeration (`--enum dns`)](#41-dns-enumeration---enum-dns)
42. [Send-path packet-loss / drop detection](#42-send-path-packet-loss--drop-detection)
43. [Receive-path architecture & RX-loss detection](#43-receive-path-architecture--rx-loss-detection)
44. [UDP scan (`-sU`)](#44-udp-scan--su)
45. [Adaptive retry budget](#45-adaptive-retry-budget)
46. [Completion-time pacing (`-T`, `--deadline-retry`)](#46-completion-time-pacing--t---deadline-retry)
47. [Pre-scan capacity check (Precheck)](#47-pre-scan-capacity-check-precheck)
48. [Passive OS detection (`--os-detect`)](#48-passive-os-detection---os-detect)
49. [Firewalk (`--firewalk`)](#49-firewalk---firewalk)
50. [IPv6 NDP toolkit](#50-ipv6-ndp-toolkit)
51. [Passive discovery (`--netradar`)](#51-passive-discovery---netradar)
52. [LAN analysis (`--dualstack`, `--l2-watch`, `--l2-baseline`)](#52-lan-analysis---dualstack---l2-watch---l2-baseline)
53. [Discovery database queries (`--cn`, `--org`, `--country`, `--owner`, `--ip`, `--range`, `--asn`)](#53-discovery-database-queries)
54. [SSL/TLS enumeration (`--enum ssl`)](#54-ssltls-enumeration---enum-ssl)
55. [Server mode (`--server`)](#55-server-mode---server)
56. [Result reporting: reasons, conclusions & option attribution](#56-result-reporting-reasons-conclusions--option-attribution)
57. [Built-in help system](#57-built-in-help-system)
58. [Command-line grammar & validation rules](#58-command-line-grammar--validation-rules)
59. [Engine internals and safeguards](#59-engine-internals-and-safeguards)
- [Changelog since the previous documentation](#changelog-since-the-previous-documentation)
- [Resolved inconsistencies and remaining notes](#resolved-inconsistencies-and-remaining-notes)
- [Appendix A: Complete option index](#appendix-a-complete-option-index)

---

## 1. Port state determination: open / closed / filtered / unfiltered / confused

Every probed port carries a `PortState` struct (`scan.hpp`) through its attempt lifecycle,
and `process_response()` (`scan.cpp`) resolves each incoming packet into one of the
outcomes below, written once into `state.reported_state` (`PortState::PortReportedState
{ None, Open, Closed, Filtered, OpenFiltered }`) and gated by `state.final_state_determined`
so a port is never re-classified after its first definitive answer. `OpenFiltered` is the
UDP-specific "no answer" state (printed as **confused**, see §44).

- **Open**: for `SYN` (and its `RAM`/`JATAYU`/`GARUD`/`GANESH`/`KAKABHUSUNDI` aliases), a
  combined `SYN|ACK` reply with no prior established connection sets
  `PortReportedState::Open` and queues the ACK (plus, on a non-fast scan, a follow-up
  FIN/ACK) to close out the handshake. For `WINDOW` scans, a returned RST with a nonzero
  TCP window size (`window_size > 0`) is read as *open* rather than closed. For `UDP`
  scans a validated protocol reply or any UDP data reply from the target means open (§44).

- **Closed**: for `SYN`-family scans, a bare RST reply sets `PortReportedState::Closed`.
  For `FIN`, `NULL_SCAN`, `XMAS`, and `MAIMON` (and the other RST-expecting flag scans, §9),
  a RST reply likewise means *closed*: the inverse convention from SYN-family scans.
  For `WINDOW` scans, a RST with a zero window size is read as *closed*. For `UDP`, an
  ICMP/ICMPv6 *port unreachable* is *closed*.

- **Filtered**: assigned when a port's full retry budget is exhausted with no response
  at all (`state.reported_state == PortReportedState::None` at retry-exhaustion time),
  pushed into `result.filtered_ports`. Also assigned directly, bypassing the retry wait,
  when an incoming ICMP unreachable carries an administratively-prohibited code recognised
  by `IcmpFilterReason` (`NetAdminProhibited`, `HostAdminProhibited`, `CommAdminProhibited`):
  `result.icmp_filter_reasons` records which specific reason applied to that port.

- **Unfiltered**: the `ACK` scan's only positive signal: any RST reply (regardless of
  window size) sets `PortReportedState::Open` internally but is printed with the literal
  state label `"unfiltered"`, since a bare ACK probe's RST only proves the port is
  reachable through any intervening filter.

- **Confused**: a display-only relabeling of a *no-response* outcome, used when the
  summary line would otherwise say "filtered" for a scan type whose own probe is expected to
  draw a RST (`PacketTask::expects_rst_response(scan_type)` true), and for UDP ports that
  neither answered nor produced an ICMP error (open|filtered). For those cases silence is
  the more ambiguous outcome, so the rolled-up "N ports confused (no response)" summary
  substitutes `"confused"` in place of `"filtered"`.

```cpp
// scan.cpp: retry-exhaustion path (abridged)
if (state.reported_state == PortState::PortReportedState::None) {
    result.filtered_ports.push_back(port);
    state.reported_state = PortState::PortReportedState::Filtered;
}
state.final_state_determined = true;
```

Extra states can be listed on demand with `--state` (see §38.4). Open ports are always
shown. See §9 for how each `ScanType`'s `expects_rst`/`analyzes_window` flags drive this
dispatch, and §18 for the fuller port-state-classification subsystem.

---

## 2. Target specification & parsing

Targets are supplied as the positional argument(s) and are normalized through
`process_ip_string()` (`handler.cpp`) into a flat `std::vector<std::string>` of IPs before
any socket is opened. Every positional argument is also appended to
`config.target_spec_display` (used in headers and `--grep` output).

- **Single host / domain**: a bare IP or hostname. Hostnames are resolved via `resolve_domain_to_ip()`.
- **Comma-separated target list**: `shiv 10.0.0.1,10.0.0.2,example.com -p 80`.
  Help text: *"`<IP>` can be a single IP, comma-separated IPs, CIDR notation, or any combination."*
- **CIDR expansion**: `10.0.0.0/24` is expanded to every host address in the block by
  `process_ip_string()`/`expand_cidr()` before scanning begins.
- **Target-list file with domain resolution**: `-iL <ips.txt>` (`config.ip_file`) reads one
  target per line via `read_ips_from_file()`; each line goes through the same
  normalization/resolution path as CLI targets.
- **Address-family preference**: `-4` / `-6` force IPv4-only / IPv6-only when resolving
  *domain* targets (the scan fails rather than falling back to the other family). Both flags
  are pre-scanned before the main parse loop so they apply regardless of their position
  on the command line (`g_target_ip_pref`). `-6` additionally sets `traceroute_ip_version = 6`.
- **Source address**: `-S <ip>` sets the source IP used for probes.
- **Port exclusion**: `--exclude-ports <spec>` removes ports from the scan (same format as `-p`, §39).

```
shiv 192.168.1.1 -p 80
shiv 192.168.1.1,192.168.1.5,example.com -p 1-100
shiv 10.0.0.0/24 -p 1-1000
shiv -iL targets.txt -p 22,80,443
shiv example.com -6 -p 443
```

---

## 3. DNS resolution

- **System resolver**: the default path. `resolve_domain_to_ip()` falls through to the OS
  resolver when no custom servers are configured (`custom_dns_configured()` returns false).
- **Custom resolvers**: `--dns-servers <server,server,...>`: 1–10 comma-separated IPv4/IPv6
  resolver addresses, validated with `get_ip_version()` at parse time and stored in the global
  `g_dns_servers` vector (a dedicated pre-pass, `parse_dns_server_overrides()`, reads these
  before the main parse). When set, both forward resolution and PTR lookups route through
  the custom path instead of the system resolver. Hostnames are strictly validated
  (`dns_name_is_valid()`) before being encoded into a query.
- **DNS-over-TLS**: `--dns-servers-tls <server,server,...>` (same 1–10 count/validation rules,
  stored in `g_dns_tls_servers`). Queries go to port **853** with certificate verification.
  The DoT path is `poll()`-driven with an overall deadline (`dot_expired()`,
  `dot_wait_fd()`, `dot_wait_ssl()`), so it is not subject to `FD_SETSIZE` limits.
  `resolve_ptr_via_configured_dns()` prefers `g_dns_tls_servers` over `g_dns_servers` when both are set.

---

## 4. Reverse DNS (PTR) lookup with cache

Reverse lookups run through `resolve_ip_to_domain()` and `resolve_ptr_via_configured_dns()`
(`control.cpp`/`handler.cpp`), with an in-memory PTR cache checked first:

```cpp
if (ptr_cache_lookup(ip, cached)) return cached;
bool ok = resolve_ptr_via_configured_dns(ip, domain);
ptr_cache_store(ip, ok ? domain : "");
```

A miss is cached too (empty string), so repeated PTR misses for the same host during a scan
don't repeat the DNS round-trip. Resolution honors whichever resolver tier is active:
custom DNS-over-TLS servers first, then plain custom DNS servers, then the system resolver.
Used both for target-hostname annotation in output and by traceroute's per-hop reverse DNS.

---

## 5. Public database enrichment

Implemented in `public_db.cpp`/`public_db.hpp`, both gated behind `libcurl` + `nlohmann::json`.
Both features are now **modules of the `--enum` option** (comma-separated, any order; see §54
for the full module list). The old stand-alone `--trail <key>` flag no longer exists.

- **Shodan InternetDB**: `--enum shodan` sets `config.use_shodan_enum`. `fetch_shodan_info(ip)`
  queries Shodan's free InternetDB endpoint per target and `display_shodan_info()` renders the
  JSON (open ports, hostnames, vulns, tags) to the terminal. Can be combined with an active scan
  or run standalone.
- **SecurityTrails subdomain enumeration**: `--enum trail:<api-key>` sets `config.use_trial_api`,
  `config.trial_api_key`, and `config.expect_domain_for_trial = true` (the target is expected to be
  a domain, not a bare IP). `fetch_subdomains_from_api()` / `fetch_subdomains_from_api_no_jq()`
  pull the subdomain list for the domain and feed the results back into the target list.
  A bare `trail` with no key is rejected.

```
shiv abc.com --enum trail:<api-key>               # subdomain enumeration only
shiv abc.com -sS -Pn --enum shodan,dns            # scan, then Shodan + DNS enum
shiv abc.com --enum shodan,trail:<api-key>,dns    # multiple modules, any order
```

Module tokens are validated: control characters are rejected and an unknown module aborts with
`--enum: unknown module '...'`. (Output of untrusted tokens is passed through `sanitize_echo()`.)

---

## 6. Service / version detection

The largest single subsystem (`control.cpp`, `probe.cpp`, `async_io.cpp`), enabled with `-sV`.
Every flag below is a no-op unless `-sV` is also given (the help text states this explicitly).

### 6.1 Core flags

| Flag | Behavior |
|---|---|
| `-sV` | Enable service/version detection on open ports |
| `--sv-read-timeout <sec>` | **Response/read timeout**: how long to wait for a banner or reply after the connection is made (default 3, minimum 1). Replaces `--sv-timeout`, which still works as a deprecated alias |
| `--sv-connect-timeout <sec>` | **Connect timeout**: TCP connect and TLS handshake (default 0 = `min(3, --sv-read-timeout)`; not used for UDP) |
| `--intensity <0-9>` | **Probe intensity**: only probes whose rarity is at or below this value are tried (default **4**) |
| `--udp` | **UDP probing**: probe UDP instead of TCP (see §6.7) |
| `--force-raw` | **Banner-grab-only mode**: skip HTTP/TLS probes entirely |
| `--force-http` | **Forced HTTP probing**: plaintext HTTP GET regardless of port (clears `--force-https`) |
| `--force-https` | **Forced HTTPS probing**: TLS + HTTP GET regardless of port (clears `--force-http`) |
| `--verbose` | Verbose version-detection diagnostics (which probes were tried, what matched). Also makes `--os-detect` print its detailed breakdown (§48) |
| `--save <file>` | Save version-detection results to a file |

Open ports are probed concurrently: probes are launched with `std::async` in groups of at most
16 (`kMaxConcurrentProbes`), and each probe's exceptions are caught and reported as
`[version-probe] <ip>:<port> threw: ... -- skipping` rather than aborting the scan. Output
starts with a `PORT  VERSION` header.

#### 6.1.1 What each timeout controls

- **`--sv-read-timeout`** applies after the connection is up. It sets the socket read/write timeout, the wait for the first byte,
  and the idle gap while reading a response (about half of it, at least 2 s). The overall read of one response is capped at roughly
  three times the value. It is a **floor**: the effective read time is the larger of this value and the longest wait that the matching
  probes ask for (verbose mode prints `read=…s (probe-derived)` when the probes raised it). For UDP it is the reply wait.
- **`--sv-connect-timeout`** applies before and during the handshake: the TCP connect, the TLS handshake (including the TLS-negotiation
  check, limited to 1–5 s) and the initial reachability check. With the default of 0 it is `min(3, --sv-read-timeout)`.
- **`--intensity`** is a rarity cutoff: a probe with rarity above the value is skipped. The default is 4, so rarer probes (5–9)
  are not tried unless you raise it (for example `--intensity 7` for the previous behavior, `--intensity 9` for every probe).

### 6.2 TCP probing

Default path: a `capture_tcp()` connect-and-read banner grab (`connect_with_timeout()` +
`set_io_timeouts()`), used when the port doesn't look like TLS/HTTP and `--force-*` isn't
set. `decide_method(port, probe_file_info, force_udp)` chooses TCP vs UDP vs a
protocol-specific capture routine (there's also a dedicated `capture_mqtt()` path).

### 6.3 TLS verification, custom CA, mutual TLS, SNI override

- `--tls-verify`: enforce certificate validation (off by default; `capture_ssl_permissive()` is
  used otherwise so scanning self-signed/misconfigured hosts still yields a fingerprint).
- `--tls-ca <file>` / `--tls-ca-path <dir>`: PEM bundle or hashed CA directory for verification.
- `--tls-cert <file>` / `--tls-key <file>`: client certificate/key for mutual TLS.
- `--tls-sni <name>`: override the SNI hostname sent in the ClientHello.
- `--host <value>`: **HTTP Host-header override**, independent of SNI.

### 6.4 TLS certificate extraction

`extract_tls_cert_info()` pulls subject/issuer (`x509_name_to_str`), validity window
(`asn1_time_to_str`), Subject Alternative Names (`extract_sans`), and serial/fingerprint
(`hex_encode`) out of the peer certificate via OpenSSL's `X509`/`ASN1_TIME` APIs. For a
dedicated, deeper certificate/chain analysis see `--enum ssl` (§54).

### 6.5 HTTP response parsing

`control.cpp` parses raw HTTP responses without a full HTTP client:
- Status line and status code (`extract_status_line`, `extract_status_code`)
- Header lookup by name (`extract_header`)
- Page `<title>` extraction (`extract_title`)
- Redirect chains (`is_redirect`, `extract_location`, `follow_redirects_fp`, including SPA
  client-side redirect detection via `extract_spa_locations`/`has_spa_redirect`)
- Body decompression (`decompress_body`) so gzip/deflate-encoded bodies are still fingerprintable
- Asset/manifest link discovery (`extract_asset_paths`, `scan_link_rel_manifest`) and
  interesting-path heuristics (`path_looks_interesting`, `basename_looks_interesting`) used
  to pull a second asset for deeper fingerprinting

### 6.6 Signature matching (two-stage)

1. **Base nmap-style probe/response signature matching**: the `AllProbes`/`probe.cpp`
   database stores probe strings and regex-style match rules (nmap-services-probes style),
   matched against the raw banner/response.
2. **Dynamic platform signature matching (second-stage classification)**: after the base
   match, `platform_signatures()` / `PlatformSignatureSet` runs a secondary pass over the
   assembled `HttpFingerprint` (headers, title, body signals, cookies, asset paths) to classify
   the underlying platform/framework (CMS, WAF/filter, router GUI, application products).
   `make_http_fingerprint()` builds this struct and `merge_http_fingerprints()` combines signals
   gathered from the base page and any followed asset/redirect. The platform rules live in an
   external `signatures.conf` (`[platform.*]` blocks plus a `[terms]` section scanned in a single
   pass by `termscan.hpp`); its location is held in the global `g_signature_conf_path` and set
   through `load_signature_config(path)`.

### 6.7 UDP version probing

`--udp` makes version detection probe UDP. When the scan type is **not** `-sU` but `--udp` is given
with `-sV`, Shiv probes UDP on *every* scanned port (there is no open-port list to start from).
With `-sU -sV`, only ports that came back open are probed. For UDP replies, a structural binary
decoder (`binproto.hpp`: RPC, SNMP, NTP, DNS) is applied inside `probe.cpp`'s `matchResponse()` so
services such as rpcbind (UDP 111) can be identified from the reply structure instead of a regex.

---

## 7. IPv6 dual-stack packet support

The packet-build and send/receive paths are dual-stack throughout rather than IPv6 being
bolted on:
- `PacketTask` carries **both** `sockaddr_in dest` and `sockaddr_in6 dest6`, selected by an
  `is_ipv6` flag, with matching constructors for each address family.
- `send_tcp_packets()` accepts a second, optional IPv6 socket/source-address pair
  (`int sock6 = -1, const uint8_t* src_ip6 = nullptr`) alongside the IPv4 socket, so a single
  batch-send call can carry a mix of v4 and v6 targets. A v6 task with no v6 socket is counted
  under the `NoSocket` loss checkpoint (§42).
- `pseudo_hdr` (IPv4) and `pseudo_hdr6` (IPv6, RFC 2460 §9.1 layout) are distinct structs used
  for checksum computation over each address family's pseudo-header.
- `GlobalRecvCtx` owns **four** raw receive sockets: `tcp_sock`, `icmp_sock`, `tcp6_sock`,
  `icmpv6_sock` (§43). `SlotMeta` / `SlotMeta6` mirror each other for the io_uring receive path,
  and `IPv6Key`/`IPv6KeyHash` give the receive-side demux table a raw 16-byte-address key type.
- Host discovery, ARP/NDP resolution, traceroute (`run_traceroute` / `run_traceroute6`), and
  `-sn`/`-sn6` all have explicit IPv6 counterparts rather than a shared code path that assumes v4.
- `--atomic-frag` sends an IPv6 atomic fragment (§14).

---

## 8. IPv6 extension-header manipulation

IPv6-only header controls, all parsed through dedicated functions in `parser.cpp` into a shared
`Ipv6ExtHeaderOptions` struct (`scan.hpp`). Constants are defined against RFC 8200 §5.2 and the
IANA option-type registry.

| Flag | Header | Values |
|---|---|---|
| `--hop <opt>[:<val>]` | **Hop-by-Hop Options** | `alert:0\|1`, `jumbo:N`, `pad:N`, `unknown:N` |
| `--dest <opt>[:<val>]` | **Destination Options** | `home[:<addr>]`, `tunnel:N`, `pad:N`, `malformed`, `unknown:N` |
| `--route <spec>` | **Routing header** | `0:N` (Type0, N segments, deprecated per RFC 5095), `2` (Type2/MIPv6), `srh:N` (Segment Routing, RFC 8754), or a bare N for an intentionally invalid type |
| `--ah <mode>` | **Authentication Header** | `yes`, `badspi`, `noicv`, `badlen`, `seq0` |
| `--esp <mode>` | **ESP header** | `yes`, `badpad`, `badspi`, `noiv`, `bad` |
| `--flow <value>` | **Flow Label** | `0`–`1048575` (20-bit field), `rand`, or `inc` (increment per packet) |
| `--chain <opt>[:<val>]` | **Chain ordering/duplication** | `rand`, `reverse`, `custom:AH,ESP,HBH` (tokens `HBH\|DEST\|ROUTE\|AH\|ESP`, each at most once), `dup:hop\|dest\|route\|ah[:N]` (N = 2–8; ESP cannot be duplicated), `unknown:N` (0–255). (`split` is reserved but not implemented, see below) |
| `--stop <position>[:<val>]` | **Early chain termination** | `first`, `hop`, `dest[:N]`, `route`, `all`: inserts Next-Header = 59 ("No Next Header", RFC 8200 §5.7) at the given position |
| `--atomic-frag` | **Atomic fragment** | see §14 |

Implementation limits enforced at parse time: segment count capped at `IP6_ROUTE_SEG_MAX = 16`,
chain duplication capped at `IP6_CHAIN_DUP_MAX = 8`, Hop-by-Hop and Destination padding capped at
256 bytes each, and every constructed extension header bounded by `IP6_EXT_HDR_CAP = 320` bytes.

`--chain split` is **reserved but not implemented**. The parser rejects it immediately with
`--chain split is not implemented (needs extension-header-aware IPv6 fragmentation)`. (Before this fix the parser
accepted it and `main.cpp` aborted later; the `main.cpp` check remains as a safety net.)

After a scan, the per-host report explains how the chosen IPv6 options probably affected the
result (e.g. `--ah`, `--esp`, `--route` are "usually dropped"; `--dest malformed`, `--ah badlen`,
`--esp bad`, and `--stop` are "ignored/nothing to answer"). See §56.

---

## 9. Scan-type / flag-combination engine

Every scan type maps to a `ScanType` enum value (`SYN, FIN, ACK, NULL_SCAN, XMAS, WINDOW, MAIMON,
CWR, ECE, URG, PSH, HANUMAN, KAKABHUSUNDI, GANESH, RAM, GARUD, JATAYU, UDP`) and a
`{name, flags, expects_rst, analyzes_window}` entry in `PacketTask::ScanInfo::get_scan_map()`
(`scan.hpp`), which drives both packet construction and response classification.

### 9.1 Standard scan types

| Flag | Long alias | Scan | TCP flags set |
|---|---|---|---|
| `-sS` | `--syn-scan` | SYN (default) | `SYN` |
| `-sU` | `--udp-scan` | **UDP** (see §44) | *(UDP datagram)* |
| `-sF` | `--fin-scan` | FIN | `FIN` |
| `-sA` | `--ack-scan` | ACK | `ACK` |
| `-sN` | `--null-scan` | NULL | *(none)* |
| `-sX` | `--xmas-scan` | XMAS | `FIN, PSH, URG` |
| `-sW` | `--window-scan` | WINDOW | `ACK` (classified by returned window size, `analyzes_window = true`) |
| `-sM` | `--maimon-scan` | MAIMON | `FIN, ACK` |

### 9.2 Additional flag-based scan types

| Flag | Long alias | Scan | TCP flags set |
|---|---|---|---|
| `-sCW` | `--cwr-scan` | CWR | `CWR` |
| `-sE` | `--ece-scan` | ECE | `ECE` |
| `-sUG` | `--urg-scan` | URG | `URG` |
| `-sPH` | `--psh-scan` | PSH | `PSH` |

### 9.3 Custom named scan combinations

| Flag | Long alias | Scan | TCP flags set |
|---|---|---|---|
| `-sH` | `--hanuman-scan` | HANUMAN | `CWR, PSH, URG` |
| `-sK` | `--kakabhusundi-scan` | KAKABHUSUNDI | `ECE, SYN, CWR` |
| `-sG` | `--ganesh-scan` | GANESH | `SYN, ECE` |
| `-sR` | `--ram-scan` | RAM | `SYN, CWR, PSH` |
| `-sD` | `--garud-scan` | GARUD | `SYN, URG, CWR` |
| `-sJ` | `--jatayu-scan` | JATAYU | `SYN, CWR` |

`get_rst_expecting_scans()` collects the scan types whose *silence* is ambiguous and whose RST means
**closed**: `FIN, NULL, XMAS, MAIMON, CWR, ECE, URG, PSH, HANUMAN, KAKABHUSUNDI`.
KAKABHUSUNDI contains SYN but is registered as RST-expecting; GANESH/RAM/GARUD/JATAYU behave like SYN
variants for classification. These flags drive the port-state classifier in §18.

**Rules.** The last scan-type flag on the command line wins, with one exception: `-sU` cannot be
combined with any TCP scan type (`-sU (UDP) cannot be combined with a TCP scan type`).

---

## 10. TCP option manipulation

| Flag | Option | Default | Range/Notes |
|---|---|---|---|
| `--mss <value>` | **Maximum Segment Size** | 1460 | 0–65535 |
| `--ws <value>` | **Window Scale** | 7 | 0–255 |
| `--sack <on\|off>` | **SACK permitted** | on | accepts `on/1/yes/true` or `off/0/no/false` |
| `--t <value>` | **Timestamp option (TSval): manual override** | auto-generated per target | 0–4294967295 |
| `--tsecr <value>` | **Timestamp echo-reply (TSecr)** | 0 | decimal or `0x`-prefixed hex |
| `--nops <count>` | **NOP padding** | 0 | 0–300; reported as ignored for UDP scans |
| `--inj-tfo-cookie <val>` | **TCP Fast Open cookie injection** | n/a | see below |
| `--tcp-ao [kid[:rnext[:maclen]]]` | **TCP Authentication Option** (kind 29) | `1:1:12` | optional, e.g. `--tcp-ao 1:1:16` |
| `--tcp-mtcp` | **Multipath TCP capability** | off | adds an MP_CAPABLE option (kind 30) |
| `--win-size <value>` | TCP window size | 65535 | 0–65535 |
| `--seq-num <value>` | TCP sequence number | random | plain integer 0–4294967295 |

(`--inject-tfo-cookie` is accepted as a long alias of `--inj-tfo-cookie`.)

### 10.1 Automatic TSval generation (default, no `--t` given)

When `--t` is not supplied, TSval is not a fixed value. It is generated per target and kept
internally consistent for the life of that target's scan:

- **`shared_tsval_offset`**: one random 32-bit offset (`rng()`) is drawn once per target
  (`scan.cpp`, alongside `shared_rtt_tracker`) and reused across every port, every batch, and every
  retry against that target. It has no relationship to the machine's real boot time/uptime, so it
  cannot be used to fingerprint or de-anonymize the scanning host.
- **Real-time increment**: `generate_tcp_tsval()` adds real elapsed milliseconds (`steady_clock`)
  on top of a process-wide random base, so the TSval advances at a genuine ~1000 Hz rate matching
  real OS TCP stacks.
- Net effect: outgoing TSvals to a given target look like a single real host's clock without
  revealing the actual system uptime.

Passing `--t <value>` bypasses this and freezes the wire TSval to the literal value for every packet
(useful for deliberate non-standard/evasion testing, not representative of a real stack).

### 10.2 TFO cookie injection

`--inj-tfo-cookie` supports three explicit sub-forms plus legacy auto-detection:

- `len:N`: random cookie of N bytes (1–253).
- `str:S`: literal string cookie `S`.
- `hex:H`: hex-encoded cookie `0xH`.
- Bare values are auto-classified for backward compatibility: `0x…` is legacy hex; an all-digit value
  ≤ 253 is a random length; a larger all-digit value is a numeric cookie; anything else is a literal string.

**Odd length is valid, even length is a deliberate test.** The packet builder writes the option as kind 34,
length `3 + N`, then a 1-byte marker (`0xF9`), then your cookie. The cookie that goes on the wire is therefore
the marker plus your bytes, and RFC 7413 requires an *even* on-wire cookie of 4–16 bytes. So an **odd** length
gives a valid option, and an **even** length gives an intentionally invalid one (a TCP-stack confusion test).
Cookies are always sent as given: the parser no longer changes the length, and for an even length (in any
sub-form) it prints `[WARNING] … is EVEN: wire cookie will be odd-length (invalid TFO). Sent as-is.`

`estimate_packet_wire_bytes()` (`scan.hpp`) accounts for every one of these options when computing the
real on-wire packet size (word-aligned, capped at 40 bytes of TCP options), which feeds
`--packet-length`'s truncation/padding logic (§12) and the Precheck fragment estimate (§47).
For UDP scans the TCP-only options (`--tcp-ao`, `--tcp-mtcp`, `--inj-tfo-cookie`) are not applied.

---

## 11. IP header field control

| Flag | Field | Default | Notes |
|---|---|---|---|
| `--ttl <value>` | **TTL** | 64 | 0–255. With `--firewalk` it is the *first hop to probe* (§49) |
| `--dscp <value\|name>` | **DSCP/TOS field (DSCP half)** | BE (0) | numeric (`0`–`63`) or named: `BE`, `CS1`–`CS7`, `AF11`–`AF43`, `EF`, `VA` |
| `--ip-tos <hex>` | **Raw IP TOS byte (DSCP+ECN combined)** | n/a | hex (`0xB8`) or decimal; ECN sub-field: `00`=Non-ECT, `01`=ECT(1), `10`=ECT(0), `11`=CE. On parse Shiv prints the decoded `TOS / DSCP / ECN` |
| `--ip-id <mode\|N>` | **IP-ID generation strategy** | `random` | `random`, `sequential`, `zero`, `iprofile`, `time`, or a number 0–65535 (decimal or `0x…`) which selects a fixed ID |
| `--ip-rsa` | **IP Router Alert option** | off | RFC 2113 |
| `--ip-security <0xNN>` | **IP Security Option (IPSO)** | `0x01` | RFC 1108 |
| `--ip-flags <hex>` | **IP fragment flags** | `0x4000` | `0x4000`=DF, `0x2000`=MF, `0x0000`=none; a "fake claim": sets the flags field independent of actual fragmentation. Setting the reserved bit (`0x8000`) is reported as "usually dropped" |

`IpIdMode` is a first-class enum (`RANDOM`, `SEQUENTIAL`, `ZERO`, `FIXED`, `IPROFILE`, `TIME`)
consumed directly by the packet builder: `iprofile` derives a distinct, stable ID sequence per
destination IP; `time` derives the ID from microsecond timestamp bits.

`--fixed-ip-id <value>` still works but prints `[deprecated] --fixed-ip-id; use --ip-id <value> instead`.
The earlier `constant` keyword is gone: pass the number itself.

---

## 12. Custom payload & packet-size control

- **Custom payload injection**: `--data <data>` sets `config.custom_data` / `use_custom_data = true`.
  The argument is decoded by `decode_data_arg()` and accepts either plain text
  (alphabetic, numeric or alphanumeric, with escapes `\xHH \n \r \t \0 \\`) or a hex payload written
  as `0x48656c6c6f`. The decoded payload must be non-empty and at most **1000 bytes**. It is sent
  verbatim as TCP payload (and as UDP payload, overriding the built-in UDP probe for that port, §44).
- **Random payload generation**: `--data-length <size>` (0–1000 bytes) generates that many random
  payload bytes (`generate_random_data = true`). `--data` and `--data-length` are mutually exclusive;
  whichever is given last clears the other.
- **On-wire packet-length pinning**: `--packet-length <N>` (40–65535 bytes) via
  `PacketLengthConfig`/`parse_packet_length()`:
  - `N` > natural size: pads with null bytes as TCP payload (an honest, larger length).
  - `N` < natural size: truncates from the tail (payload first, then TCP options); the TCP data-offset
    field is recalculated so the packet stays well-formed.
  - `N` == natural size: no-op.
  - Floor is 40 bytes (bare IP+TCP header). Linux always rewrites the IP Total Length field on
    `IP_HDRINCL` sockets, so there is **no** "fake length" mode; only the actual wire size can change.

---

## 13. Checksum manipulation

- **Full invalid checksum**: `--badsum` (bare, auto-generates an invalid value) or `--badsum <value>`
  (hex or decimal, 0x0000–0xFFFF, e.g. `--badsum 0xffff`) forces a deliberately wrong TCP checksum.
- **Partial/varied corruption strategies**: `--prsum <strategy>` selects one of 20 corruption modes:
  `lower`, `upper`, `bitflip`, `middle`, `swap`, `incremental`, `pattern`, `rfc1141`, `seq-tied`,
  `port-tied`, `carry-break`, `valid-ish`, `null`, `msb`, `lsb3`, `goodbye`, `timestamp-lie`,
  `ones-complement`, `walking-bit`, `entropy`. Each corrupts the checksum in a distinct, reproducible
  way (`seq-tied`/`port-tied` derive the value from the packet's own sequence number or port;
  `ones-complement` and `carry-break` target checksum-algorithm edge cases).

A scan using `--badsum`/`--prsum` is reported afterwards with the note "bad checksum, target ignores
it" for the ports that stayed silent (§56).

---

## 14. IP fragmentation & reassembly evasion

- **IP fragmentation**: `-f <size>` enables fragmentation (`config.use_fragmentation`). The size must be an
  **even** number from 2 to 65528. Multiples of 8 are RFC 791 valid. For IPv4 any other even size is used as
  given and produces malformed fragments (evasion testing only), and the parser prints a `[WARN]` for values
  below 8 and for values above 8 that are not multiples of 8. For IPv6 the size is always rounded **down to a
  multiple of 8** (minimum 8), because the fragment offset is counted in 8-byte units.
- **Fragment variations**: `--frag <tokens>`, a comma-separated list of any of:
  - `ofo`: send fragments in a shuffled, non-sequential order.
  - `zof`: send the zero-offset (first) fragment last.
  - `lap`: send overlapping fragments. An optional number may follow (`--frag lap 16`) to set the overlap
    size: a multiple of 8 from 8 to 65520 (default 8).
  - `zof` and `ofo` cannot be combined; duplicate tokens are rejected; an empty argument prints the
    list of valid tokens. `--frag` implies fragmentation.
- **MTU constraint**: `--mtu <value>` (22–65535) caps fragment size to a simulated path MTU. The payload
  size (`value − 20`) must be even; an odd payload is rounded down automatically with an `[INFO]` line.
  Implies fragmentation.
- **IPv6 atomic fragment**: `--atomic-frag` sends one complete IPv6 datagram carrying a Fragment header
  with offset 0 / M=0 (RFC 6946), testing whether the target treats it as already complete or wrongly
  queues it. It cannot be combined with `-f`/`--mtu`.

After the scan, fragmentation options used are listed in the per-host report as "also used" so the
user knows to rescan without them for comparison (§56). Overlapping fragments (`--frag lap`) are
reported as "usually discarded by the target".

---

## 15. Custom Ethernet/VLAN framing

All controlled by `EthArpOptions` (`scan.hpp`), applied to the raw Ethernet frames Shiv constructs
(ARP resolution frames, and NDP frames when `--ndp-eth` is used, §50):

| Flag | Feature | Default |
|---|---|---|
| `--src-mac <mac>` | **Source MAC spoofing** | interface's real MAC |
| `--dst-mac <mac>` | **Destination MAC override**: skips ARP entirely and uses this MAC | ARP-resolved |
| `--ether-type <val>` | **Custom EtherType** for the ARP frame (hex or decimal) | `0x0806` |
| `--vlan <id>` | **Single 802.1Q VLAN tag** | none; 1–4094 |
| `--vlan-stack <id1,id2>` | **Double-tagged QinQ** | none |
| `--ether-dst-multicast <type>` | **Multicast destination framing** | none; `type` ∈ `{ipv4-all, stp, lldp, all-nodes}` → `01:00:5e:00:00:01`, `01:80:c2:00:00:00`, `01:80:c2:00:00:0e`, `33:33:00:00:00:01` |
| `--ether-padding <size\|random>` | **Ethernet frame padding** | 0; `random` pads with random content |

MAC addresses are validated with `parse_mac()` (`aa:bb:cc:dd:ee:ff`); malformed values are rejected at
startup.

**How `--dst-mac` reaches the TCP/UDP probes.** The probes themselves travel over an `AF_INET`/`AF_INET6`
raw socket where the kernel chooses the L2 address. To make a destination-MAC override take effect for
them, Shiv pins the supplied MAC as a **static ARP entry** (`set_static_arp_entry`, §35) for each
same-subnet target and removes it again at the end of the scan. If the pin fails (needs `root` /
`CAP_NET_ADMIN`) a `[--dst-mac]` warning is printed saying traffic may still use the kernel's real ARP
resolution.

---

## 16. Per-attempt source-port control

Two independent mechanisms, both indexed by *attempt number* (0 = initial send, 1–5 = retries 1
through 5), backed by `SportRangeConfig`/`GsportConfig` (`scan.hpp`) and parsed by
`parse_gsport_config()`/`parse_sport_range_config()` (`parser.cpp`):

- **Fixed source port per retry attempt**: `-g <port>` or `-g N:<port>[,N:<port>...]`. A bare `<port>`
  sets the fixed source port for the *initial* send only (default 443); `N:<port>` fixes a single numbered
  attempt (a single number, not a range). Example: `-g 0:443,1:22,2:8080,3:53,4:21,5:110`.
- **Source-port range per retry attempt**: `--sport-range <min>-<max>` or
  `--sport-range N:<min>-<max>[,N:<min>-<max>...]`. A bare range applies to all six send attempts (min
  must be < max); `N:<min>-<max>` overrides just attempt N, and any attempt not covered keeps its default
  web-port fallback (`RETRY_WEB_SPORTS = {n/a, 80, 8080, 8000, 8443, 9443}` for attempts 1–5). An explicit
  `--sport-range` entry for an attempt overrides that attempt's fixed default.

`PortState` remembers up to six used source ports with the attempt that used each
(`used_src_ports`, `record_src_port()`), so a late reply to an earlier attempt is still accepted and
credited to the right attempt (`accepts_src_port()`, `attempt_for_src_port()`).

`fast_uniform_port()` does the uniform-random port selection using Lemire's bias-corrected 64-bit
multiply rejection sampling rather than modulo.

For `--firewalk`, source-port policy is controlled separately with `--fw-sport` (§49).

---

## 17. Host discovery

| Flag | Mode |
|---|---|
| `-sn` | **ICMP echo discovery**: discover alive hosts (IPv4) without a port scan |
| `-sn6` | **ICMPv6 echo discovery**: IPv6 equivalent |
| `-Pn` | **Skip-discovery mode**: skip the target ping probe and scan every listed target unconditionally |

`perform_sn_discovery()` (`handler.cpp`) drives host discovery and also populates a MAC cache
(`std::unordered_map<uint32_t, std::string>` for IPv4, an optional string-keyed map for IPv6) as a side
effect on the local subnet, feeding both **ARP-based discovery** (on-link IPv4 targets,
`arp_handler.cpp`'s `send_arp_request`/`receive_arp_reply`) and **NDP-based discovery** (on-link IPv6
targets, ICMPv6 neighbor solicitation, §50). Off-link targets fall back to ICMP/ICMPv6 echo.

```
shiv -sn 192.168.1.0/24                 # discover alive hosts only
shiv -sn -sS -Pn 192.168.1.0/24         # discover, then scan only what responded
```

`-sn`/`-sn6` can be combined with `--dualstack` (§52) and, for IPv6, with the NDP options
(`--rs`, `--ndp-pin`, …, §50).

---

## 18. Port-state classification & response processing

Every port's outcome is tracked in a `PortState` struct (`scan.hpp`) through its full attempt lifecycle
(`retry_count`, `retries_cap`, `used_src_ports[6]`, `rtt_measured`, `ewma_rtt`,
`final_state_determined`) and reported via `PortReportedState { None, Open, Closed, Filtered, OpenFiltered }`.

- **Classification**: driven by each `ScanType`'s `expects_rst`/`analyzes_window` flags (§9). A RST reply
  means *closed* for RST-expecting scan types but is the *positive* signal for SYN-style scans; no reply
  after full retry exhaustion means *filtered* (TCP) or *confused/open|filtered* (UDP); a zero vs. nonzero
  window is the open/closed signal for WINDOW scans. "Unfiltered" arises from ACK scans.
- **ICMP reason detection**: `IcmpFilterReason` enumerates the ICMP/ICMPv6 outcomes that explain a result:
  - *Reported as the port's reason (with a human hint)*: `NetAdminProhibited` (type 3 code 9, "ACL/router
    policy blocks subnet"), `HostAdminProhibited` (3/10, "host firewall/ACL denies this IP"),
    `CommAdminProhibited` (3/13, "iptables REJECT / firewall policy"), `NetUnreachable`, `HostUnreachable`,
    `PortUnreachable` ("firewall REJECT / NAT / router answering for the port"), `AddrUnreachable`,
    `TosNetUnreachable`, `TosHostUnreachable`, `PrecedenceCutoff`, `BeyondScope`.
  - *Scan-aborting fatal codes*: `ProtoUnreachable`, `SrcRouteFailed`, `NetUnknown`, `HostUnknown`,
    `SrcHostIsolated`, `HostPrecViolation`, `NoRoute` (sets `RecPross::aborted_fatal`).
  - *Non-fatal warnings*: `FragNeeded`, `TtlExpired`, `FragReassemblyTimeout`, `BadSpi`, `ParamProblem`.
  `RecPross::icmp_filter_reasons` maps each affected port to an `IcmpFilterInfo` (reason, **which router
  replied**, ICMP type and code). `icmp_warnings` accumulates the non-fatal ones for the end-of-scan
  summary; a cap (`icmp_warnings_dropped`) suppresses floods. ICMPv6 Destination-Unreachable codes are
  mapped into the same reasons.
- **Receive-side demux validation**: each incoming packet is validated against four independent checks
  (right port, right source port, right ACK/seq token, not a stale RST), each counted in
  `DemuxDebugCounters` (§23).

---

## 19. Network-namespace isolation

Implemented in `netns_split.cpp`/`netns_split.hpp`, activated with `--split`.

- **Namespace + macvlan device creation**: `--split` runs the entire scan inside an isolated network
  namespace bridged off a physical interface via a macvlan device (default device name `shivmv0`).
  At least one of `--split-ip`/`--split-ip6` (with matching gateway) is required; set both for dual-stack.

  | Flag | Purpose |
  |---|---|
  | `--split-ip <ip/prefix>` | IPv4 address for the namespace |
  | `--split-gw <ip>` | IPv4 gateway for the namespace |
  | `--split-ip6 <ip/prefix>` | IPv6 address for the namespace |
  | `--split-gw6 <ip>` | IPv6 gateway for the namespace |
  | `--split-mac <mac>` | MAC address for the namespace's macvlan device |
  | `--split-iface <iface>` | physical interface to bridge off (default: `--interface` or auto-detect) |
  | `--split-config <file.conf>` | read the namespace identity from this file and perform the scan |

- **Automated outbound-RST blocking**: `block_outbound_rst()`/`unblock_outbound_rst()` install and tear
  down a firewall rule suppressing the kernel's own automatic RSTs for raw-socket traffic inside the
  namespace (otherwise the real TCP stack would kill connections Shiv is deliberately half-opening).
  Managed by `RstBlockGuard`, a RAII scope guard that blocks on construction and unblocks on destruction
  (including early return or exception).
- **Persisted split-namespace configuration loading**: `load_split_conf()` reads a standing configuration
  (`SplitFileConf`) so a namespace identity (MAC/IPv4/IPv6/gateways) can be defined once and reused. The
  default path is `/usr/share/shiv/shiv_split.conf` (`kDefaultSplitConfPath`); `--split-config` selects a
  different file. CLI `--split-*` values still override the file's values when both are present.

---

## 20. State-machine scan (full 4-way handshake)

`-G` performs a genuine **4-way handshake** state-machine scan (`config.graceful_scan = true`, disables
`fast_scan`) rather than a raw-flag half-open probe: SYN → SYN/ACK → ACK → (application-appropriate)
FIN/ACK teardown, executed **inside the split namespace** so the kernel's own TCP stack doesn't interfere
with Shiv's handshake tracking (the outbound-RST-blocking guard from §19 applies). This gives definitive
open/closed answers at the cost of being noisier and slower than a SYN scan.

---
## 21. Traceroute

`--traceroute` (`traceroute.cpp`/`traceroute.hpp`), driven by `run_traceroute()` /
`run_traceroute6()` and a `TracerouteOptions` struct (`max_hops` default 30,
`probes_per_hop` default 3, `timeout_ms` default 1000 per probe).

- **TTL-ramp hop probing** — sends probes with increasing TTL (1..`max_hops`) until the destination responds or the hop ceiling is hit.

- **Per-hop RTT over multiple probes** — each `TracerouteHop` stores a
  `std::vector<TracerouteProbe>` (one `{responded, rtt_ms}` entry per probe at that
  TTL), so multiple RTT samples per hop are retained, not just an average.

- **Reverse-DNS per hop** — `resolve_dns = true` by default, reusing the shared PTR cache from §4.

- **MPLS label-stack decoding** — `MplsLabelEntry {label (20-bit), exp (3-bit CoS), bos,
  ttl}` decodes RFC 4950 ICMP extensions when a hop's response includes an MPLS label
  stack.

- **GeoIP/ASN/ISP enrichment** — `GeoIspInfo {asn, isp, org, country, region, city, lat, lon}` per hop, gated by `resolve_geoip = true`.

- **Destination/unreachable detection** — `TracerouteHop::is_destination` and
  `::unreachable` distinguish "reached the target" from "got an ICMP Destination
  Unreachable en route," with an empty `ip` field meaning every probe at that TTL simply
  timed out.

`print_traceroute_results()` renders the hop table including geo/ASN annotations.

---

## 22. Anomaly / OS-fingerprint analysis

`anomaly_analysis.cpp`/`anomaly_analysis.hpp` runs lightweight statistical fingerprinting
over the RTT/TTL/window data already collected during a scan (median, quantile, and MAD
helper functions back this: `median_of`, `quantile`, `mad_of`, plus a `sigmoid`/`clamp01`
scoring pair).

- **TTL-based initial-TTL & hop-distance inference** — `display_ttl_analysis()` takes
  the TTL Shiv sent, the TTL actually received back, and infers the target's likely
  original TTL (rounding up to common stack defaults: 64/128/255) and therefore the
  approximate hop distance to the target: a classic passive OS-fingerprinting signal,
  surfaced without needing a full traceroute.

- **Window-Size-Negotiation inconsistency detection** — `display_wsn_analysis()`
  compares the window scale Shiv advertised against the window behavior observed across
  a target's responding ports (via the `PacketDetails` map) and flags statistically
  inconsistent negotiation patterns: useful for spotting load-balanced backends,
  middleboxes rewriting TCP options, or spoofed/anomalous replies.

---

## 23. Debug/diagnostics subsystem

`--debug <mode>[,<mode>...]` (`debug.cpp`/`debug.hpp`), comma-separated, multiple modes at
once:

| Token | Output |
|---|---|
| `recv` | **Packet-level detail**: full detail of received packets |
| `send` | **Packet-level detail**: full detail of sent packets |
| `rtt` | **RTT calculation tracing**: `print_rtt_debug()` |
| `wsn` | **WSN anomaly tracing**: window-size-negotiation anomaly detection output |
| `ttl` | **TTL / hop-distance tracing**: TTL and target hop distance (the help text misspells this token as `tll`; the parser accepts `ttl`) |
| `demux` | **Receive-side demux decision tracing**: `print_demux_debug()`: live matched/dropped/reply decisions, *why* a reply was rejected, plus a per-batch summary (backed by `DemuxDebugEntry`/`DemuxDebugCounters`, §18) |
| `strack` | **State-transition tracing**: `print_strack_debug()`: shows which retry attempt resolved each port (a port marked filtered on the initial SYN may still resolve on a later retry), backed by `StrackEntry`/`StrackCounters` |
| `timing` | **Pacing summary**: with `-T`, prints the final rate / jitter / batch-delay / bandwidth values after the scan (§46) |

Invalid tokens are rejected at parse time with the full valid-token list echoed back.

---


## 24. io_uring ring management

- **Send ring**: `GlobalSendCtx` (`scan.hpp`) owns the send-side `io_uring` ring(s) and raw send sockets
  (IPv4 and IPv6), shared by all worker threads. `--send-uring <depth>` sets the depth
  (allowed: 2, 4, 6, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096; **default auto = 2048**).
- **Receive ring**: `GlobalRecvCtx` owns the receive ring. `--rcv-uring <depth>` accepts the same
  set of values; the default is **auto = dynamic**, sized from the scan.
- **TX error-queue rings**: separate rings (`errq_ring_v4` / `errq_ring_v6`) harvest kernel TX timestamps
  from the socket error queue (§26) so draining them never competes with the send ring.
- **SQPOLL (kernel-thread submission)**: `--sqpoll` force-enables SQPOLL, which reduces
  `io_uring_enter` syscalls. It is **auto-enabled** when adaptive pacing sees at least
  `--sqpoll-threshold` probes (default 300000) **counted per host batch**: the volume is
  hosts × ports in the batch, and the check is "greater than or equal". Auto-enabling applies only when rate
  and batch-delay are in their adaptive modes (explicit fixed pacing does not trigger it).
  Fallback: if SQPOLL cannot be set up, the ring is created without it and the scan continues.
- **Idle-ring registry**: rings are registered so idle workers can share a poller instead of each
  starting their own kernel thread.
- **Capacity vs. ring depth**: the Precheck (§47) validates the chosen send depth, batch size and buffer
  pool against each other before the scan starts and reports/fixes mismatches.

---

## 25. BPF packet filtering

Every raw receive socket gets a classic-BPF filter attached (`SO_ATTACH_FILTER`) so the kernel
discards irrelevant traffic before it reaches Shiv. The filters are per socket and per address family:

| Socket | What the filter passes |
|---|---|
| **TCP (IPv4)**, TCP scan types | Packets whose TCP flags have `SYN+ACK` both set (mask `0x12`), **or** that carry `RST` or `FIN` (mask `0x05` tested on the flag byte). Everything else is dropped in the kernel |
| **UDP mode (`-sU`)** | A source-IP filter: with **64 or fewer IPv4 targets**, only datagrams whose source address matches one of the targets are passed; with more targets no per-IP filter is attached |
| **ICMP (IPv4)** | ICMP types **3** (destination unreachable), **11** (time exceeded), **12** (parameter problem) and **40** (SPI error, used for the `BadSpi` reason) |
| **TCP6 / ICMPv6** | Equivalent per-family filters for the IPv6 sockets |

The IPv4 TCP filter locates the TCP header by reading the IP header length (IHL) with a
`BPF_MSH` instruction, so it works for packets that carry IP options. Because the first
filter stage already narrows traffic to reply-shaped packets, the later demux checks (§18) see mostly
relevant packets. The receive sockets additionally enable `SO_TIMESTAMP` (kernel RX timestamps,
§26) and `SO_RXQ_OVFL` (kernel drop counter, surfaced as `RxKernelDrop`, §43).

---
## 26. RTT measurement & adaptive timeout

`RTTTracker` (`scan.hpp`) plus the global `CongestionTuneConfig` (`g_cong_tune`) implement
a TCP-like adaptive-retransmission model:

- **Per-port raw RTT sampling (kernel software timestamping, TX + RX)** — RTT is the
  difference between a kernel-supplied *receive* timestamp and a kernel-supplied *send*
  timestamp, not a pair of userspace `syn_sent_time`-style clock reads (`syn_sent_time`
  itself is only used to stamp follow-up ACK/FIN packets and retry bookkeeping, not the
  RTT calculation):
  - **TX** — the send socket enables `SO_TIMESTAMPING` with `SOF_TIMESTAMPING_TX_SOFTWARE
    | SOF_TIMESTAMPING_SOFTWARE | SOF_TIMESTAMPING_OPT_ID` (`GlobalSendCtx` setup,
    `scan.cpp`). The timestamp isn't read at send-call time; it's harvested
    asynchronously afterward from the socket's error queue
    (`drain_tx_errqueue()`: `MSG_ERRQUEUE` + `SCM_TIMESTAMPING`, reading the software
    slot `scm_timestamping::ts[0]`) and cached per-port in `tx_ts_table`/
    `tx_ts_precise`. Only `SOF_TIMESTAMPING_SOFTWARE` is requested — `RAW_HARDWARE`/
    `TX_HARDWARE` are not — so this is a kernel-stack timestamp taken close to the
    actual wire send, not NIC hardware timestamping.
  - **RX** — the receive socket enables the plain (non-`TIMESTAMPING`) `SO_TIMESTAMP`
    option; the resulting `SCM_TIMESTAMP` ancillary data is read per packet into
    `pkt.kernel_rx_us`. Same category (kernel software timestamp, not hardware).
  - **Sample computation** — when a SYN|ACK/RST reply arrives, if no precise kernel TX
    timestamp has landed yet for that port, one last non-blocking drain of the TX error
    queue is attempted before giving up on a sample for that reply
    (`tx_ts_precise[didx]` gate). If a precise TX timestamp *is* available, RTT is
    `kernel_rx_us − kernel_tx_us`; if the kernel RX timestamp specifically is missing,
    the RX side alone falls back to userspace `std::chrono::steady_clock::now()`. A
    reply with no precise TX timestamp available contributes no RTT sample at all for
    that attempt — the port state is still resolved, just without updating
    `PortState::rtt_measured`/`ewma_rtt`.

- **Per-target smoothed RTO estimation** — an EWMA of RTT (`ewma_rtt`) feeds a
  Jacobson/Karels-style RTO formula: `base_rtt + n × rttvar`, where `n` is `--rto-mult`
  (default 4). Extra fixed padding is added per retry stage: `--rto-pad1` (default 40ms,
  1st retry) and `--rto-pad2` (default 100ms, 2nd+ retry).

- **Congestion-aware retry-delay tuning** — a live congestion ratio
  (`g_congestion_ratio`, tracked globally) scales retry delay between a floor and
  ceiling:
  - `--retry-delay-min` (default 3ms) / `--retry-delay-max` (default 700ms): the delay
    band.
  - `--retry-delay-floor-div` (default 4): divisor applied to the learned RTT timeout to
    derive the delay floor.
  - `--cong-curve` (default 2.0): exponent shaping how aggressively delay ramps toward
    the ceiling as congestion rises.
  - `--cong-alpha-up` (default 0.5) / `--cong-alpha-down` (default 0.1): asymmetric EMA
    smoothing weights: congestion is tracked to rise quickly but recover cautiously.

- **RTT seeding** — `--set-rtt <ms|s>` (default 290ms) seeds the initial RTT estimate
  before any real samples exist, so the very first batch of probes doesn't use an
  arbitrarily long or short timeout.

---


**Updates in this revision**

- `--port-timeout <min>-<max>` sets the give-up timeout band for a port (default **5ms–700ms**, upper bound 30000ms,
  durations accept `ms`/`s`), e.g. `--port-timeout 10ms-500ms`.
- `--set-rtt` accepts `ms` or `s` values between 1 and 10000 ms (e.g. `150ms`, `0.5s`).
- `--rto-pad2` is the padding for the 2nd retry and **escalates by +50% of its value per retry stage beyond that**.
- `--cong-curve` is validated (0–1000), `--cong-alpha-up/down` take 0.01–1.0, `--rto-mult` 1–64, padding values 0–10000 ms,
  `--retry-delay-floor-div` 1–1,000,000.
- A dispatch-jitter floor (60 ms) prevents retries from firing in lock-step.
- The number of retries a port gets is no longer a fixed congestion-driven value: see the rescue-based budget in §45.
- With `-T`, retry delays are also bounded by the deadline reserve (§46).

---
## 27. Rate limiting (pacing)

`RateConfig`/`RateLimiterState` (`scan.hpp`), parsed by `parse_rate_config()`.

- **Fixed packet rate** — `--rate TIME:MIN-MAX`, e.g. `--rate 500ms:300-500` (send 300–500 packets per 500ms window). `TIME` units: `ms`, `s`, `m`.

- **Randomized rate range** — the `MIN-MAX` component of `--rate` itself randomizes the per-window packet count.

- **Adaptive/dynamic rate bounds** — when `--rate` is *not* explicitly set, Shiv runs in its default adaptive mode, tunable via:
  - `--rate-dyn-window <dur>` (default 200ms): adaptive window size.
  - `--rate-dyn-min <n>` (default 20): floor packets/window under heavy congestion.
  - `--rate-dyn-max <n>` (default 150): ceiling packets/window once congestion is detected. The rate is **unlimited until the first retry-congestion signal appears**.
  Combining `--rate-dyn-*` with an explicit `--rate` is **rejected at startup**: they're
  mutually exclusive pacing modes.

- **Per-packet jitter** — `--jitter [TIME]`: adds delay between individual packets. No
  argument → random 0.9ms–7ms per packet; `TIME` accepts `50ms`, `2s`, `1m` for a fixed
  delay.

- **Inter-batch delay** — `--batch-delay [TIME | MIN-MAX]`: delay between batch
  executions (default batch count: 14). No argument → random 10ms–60ms; a single value
  fixes the delay; a `MIN-MAX` range randomizes within it (e.g. `--batch-delay
  20ms-30ms`). Adaptive variant: `--batch-delay-dyn-min` (default 0) /
  `--batch-delay-dyn-max` (default 800ms), mutually exclusive with an explicit
  `--batch-delay` for the same reason as the rate-dyn/rate pairing above.

---

## 28. Bandwidth throttling

`BandwidthConfig`/`BandwidthLimiterState` (`scan.hpp`), parsed by `parse_bandwidth_config()`.

- **Fixed byte-rate cap** — `--bandwidth TIME:BYTES`, e.g. `--bandwidth 1s:500000`
  (500000 bytes/sec, raw number) or with size suffixes: `1s:500K` (500×1024 B/s),
  `500ms:2M` (2×1024² bytes per 500ms window), `1s:1G` (1×1024³ B/s).

- **Randomized bandwidth range** — `BYTES` may be a `MIN-MAX` range, e.g. `--bandwidth 1s:9000-10000` (randomized 9000–10000 bytes/sec per window).

`BandwidthLimiterState::actual_bytes_sent` is tracked atomically against a
per-window `window_target_bytes`, so the limiter reserves bytes ahead of a send rather
than measuring purely after the fact.

---

## 29. Buffer pool & concurrency

`PacketBufferPool` (`scan.hpp`) supplies packet-construction scratch buffers without
per-packet heap allocation:

- **Thread-local packet buffer pool** — `thread_local` `slab`/`slab_start`/`slab_end`
  plus a `thread_local moodycamel::ConcurrentQueue<char*> buffer_queue` give every
  worker thread its own arena, avoiding cross-thread contention on the hot path.

- **Lock-free concurrent queue** — buffers are handed out/returned via `moodycamel`'s
  `ConcurrentQueue`/`BlockingConcurrentQueue` (`concurrentqueue.h`,
  `blockingconcurrentqueue.h`), not a mutex-guarded free-list.

- **Bulk-dequeue batching** — buffers are acquired/released in the batch sizes the send
  path already operates in, rather than one queue operation per packet.

- **Pool over-allocation tuning** — `--buf-peak <float>` (default 1.3, range 1.0–20.0)
  controls `CongestionTuneConfig::buf_peak_factor`, the over-allocation headroom factor
  the pool sizes itself to (`get_max_buffer_count()`), so short bursts above the steady
  send rate don't stall on an empty pool.

---


**Updates in this revision**

- `--buf-peak <float>` (1.0–20.0, default **1.3**) sets the peak over-allocation factor of the buffer pool; the pool has a hard
  limit of **65536 buffers**.
- The Precheck (§47) can grow the pool (when the slab fits comfortably in memory) or lower the batch size automatically.
- `--rcvbuf <size>` (1 KB – 100 MB; suffix `k`, `m`, `g` or plain bytes; default auto) sets the receive socket buffer. If the kernel
  clamps the request below `net.core.rmem_max`, Shiv warns that the limit should be raised.
- `--batch-settle <us>` (0–5,000,000, default **500**) is the minimum wait for receive-ring completions to coalesce before they are processed (§43).
- Exhausting the pool is reported as the `BufferPool` incident checkpoint (§42).

---
## 30. Multi-threaded scan orchestration

- **Per-host worker-thread pool** — `thread_worker()` (`handler.hpp`/`handler.cpp`) is
  the per-thread entry point; each worker owns a slice of `(ips, hostnames, ports)` plus
  a reference to the shared `PacketBufferPool`, io_uring send/receive sockets, and every
  scan-configuration struct described elsewhere in this document (TCP/IP/fragmentation/
  pacing/version-detection options are all threaded through a single call signature).

- **Port batching** — `-b <size>` (default 500, range 1–65535) sets the max port batch
  size; the full port list is split into batches of at most this size, evenly
  distributed (auto-handles uneven remainders, so actual batch sizes may be slightly
  smaller than the requested max rather than one oversized final batch). An explicitly
  passed `-b` value greater than the total number of ports being scanned is rejected at
  startup rather than silently clamped.

`global_worker_threads` (tracked via `track_worker_thread()`) keeps every spawned thread
visible to the emergency-cleanup path (§33) so a signal during a multi-threaded scan can
still join/stop every thread rather than orphaning them.

---


**Updates in this revision**

- `-b <size>` (1–65535, default **500**) is the maximum port batch size; ports are split evenly into batches of at most that size.
- The Precheck (§47) validates the batch size against the send ring, buffer pool, memory and per-target receive queue before the first packet is sent.
- Receive work is shared: one reader thread demultiplexes packets into per-target queues for all workers (§43).

---
## 31. Scan duration & CPU-time accounting

- **Wall-clock scan duration** — measured around the scan's outer loop and reported via
  `PrintOutputType::SCAN_TIMING` / `OVERALL_COMPLETION` in the summary output.

- **Process CPU time** — sampled with `getrusage(RUSAGE_SELF, &ru)` at multiple
  checkpoints (function entry/exit, per IPv6-path boundary, per-SYN-phase boundary) so
  CPU time can be attributed to specific phases of the scan rather than only reported in
  aggregate; surfaced via `PrintOutputType::CPU_TIME`.

- **Per-host packets-sent count** — every successful `send_tcp_packets()` call adds its
  return value to a thread-local `local_packets_sent` atomic (`scan.cpp`); each port
  batch's total lands in `RecPross::packets_sent`, and multi-batch scans accumulate it
  into the overall `result.packets_sent` the same way `learned_rtt_ms` and the loss
  counters (§42) are folded across batches. Printed as `Packets sent   : <n>` directly
  beneath the per-host reason/warning block, so the on-wire attempt volume for a host is
  visible next to *why* a port was scored the way it was, not just the final state.

---

## 32. RAII-based resource management / scoped cleanup

`RAIIManager` (`scan.hpp`) is a generic, thread-safe cleanup registry used throughout the
codebase instead of manual `close()`/`delete[]` calls scattered across error paths:

- **Socket/ring/thread resource guards** — `track_resource()` (arbitrary
  resource+deleter pair), `track_unique_ptr()` (adopts a `std::unique_ptr`'s ownership
  into the manager), and `track_array<T>()` (array-delete variant) all register a
  cleanup closure that runs, in reverse registration order, from `release_all()`.
  `release_all()` is idempotent (`resources_released` atomic flag) and each cleanup
  action's exceptions are individually caught and logged so one failing cleanup can't
  abort the rest. `ScopedRAII` is a thin scope-guard wrapper that calls `release_all()`
  on destruction: the actual RAII-scope idiom applied to `RAIIManager`.

- **RST-block scope guard** — `RstBlockGuard` (§19) is the namespace-specific instance
  of this same pattern: constructing it blocks outbound RSTs, destruction unblocks them,
  covering every exit path (normal return, early return, exception) automatically.

Global resource lists (`global_raw_sockets`, `global_uring_rings`, `global_worker_threads`,
each behind `global_resources_mutex`) are the process-wide counterpart, tracked via
`track_raw_socket()`/`track_uring_ring()`/`track_worker_thread()` so `emergency_cleanup()`
(§33) has a complete inventory even outside any single `RAIIManager` instance's scope.

---


## 33. Signal handling & emergency cleanup

`signal_handler()` and `emergency_cleanup()` (`handler.cpp`) split the work by what is safe to do
inside a signal handler:

- **Graceful interrupt**: `SIGINT`, `SIGTERM` and `SIGHUP` print an interruption message,
  set the shared `terminate_flag`, and let the scan unwind normally: workers stop, the results gathered so
  far are reported, and RAII guards (§32) release rings, sockets, namespaces and firewall rules. Terminal
  echo is restored through `restore_terminal_echo()`, using the `termios` state saved at startup
  (`g_orig_termios` / `g_termios_saved`).
- **Fatal signals** (`SIGSEGV`, `SIGABRT`, `SIGFPE`, `SIGILL`, and any other signal that reaches the
  default branch): the handler does **only async-signal-safe work**: it writes a short crash message,
  restores terminal echo, and calls `_exit()` with a conventional code (139 for SIGSEGV, 134 for SIGABRT,
  136 for SIGFPE, 132 for SIGILL, 1 otherwise). It does **not** call `emergency_cleanup()` from inside
  the handler, because that function uses non-async-signal-safe operations.
- **`emergency_cleanup()`** is the ordinary-context cleanup (static ARP entries, firewall rules, namespace
  state, terminal echo) invoked from normal control flow on the interrupt path.
- `--l2-watch` and `--netradar` finish cleanly on `Ctrl-C` and still print their final report (§51, §52).

> Compared with the previous revision: crash signals no longer route through `emergency_cleanup()`.
> If a fatal crash happens, static ARP entries or firewall rules created by the scan may remain.

---
## 34. Route/interface introspection (Netlink) & `--interface` binding

`get_default_route()`, `autodetect_interface()` (`utils.cpp`), backed by `NETLINK_ROUTE`
sockets rather than shelling out to `ip route`:

- **Default route lookup** — `get_default_route(family, out_iface, out_gateway)` queries
  the kernel's routing table over netlink for the default route for the given address
  family (IPv4 or IPv6), returning both the outbound interface name and gateway address.

- **Interface autodetection** — `autodetect_interface(local_ip)` picks the correct
  outbound interface for a given local/target address when `--interface` isn't
  specified, used throughout target resolution, ARP setup, and `-sn`/`-sn6` discovery.

- **Target-locality assessment** — `assess_target_locality()` (`handler.hpp`) returns a
  `TargetLocality` struct (`onlink`, `same_network_internal`, `via_virtual_interface`,
  `corroborated`, `routed_iface`) combining the netlink route lookup with neighbor-cache
  and conntrack corroboration (`neighbor_cache_has_entry`, `conntrack_has_entry`): with
  a 3-second grace period post-namespace-split (`kConntrackGraceMs`) so a
  freshly-entered `--split` namespace's still-empty conntrack table isn't misread as
  "definitely off-link."

---


### 34.1 `--interface` (interface binding)

`--interface <name>` selects the interface for the scan. The parser checks that it exists (`if_nametoindex`) and is up, then
stores it in a global used by `bind_socket_to_iface()`, which applies `SO_BINDTODEVICE` to the raw send and receive sockets and to
helper sockets such as the local-address probe. So the option governs the scan traffic itself, not only ARP/MAC lookup. If a
socket cannot be bound, a `[GlobalRecv] --interface …` message names the failure. `--interface` is required by `--l2-watch`,
is the default bridge parent of `--split` (§19), and can be used with `--netradar` (§51).

---
## 35. Static ARP entry management & batched ARP resolution

`arp_handler.cpp`/`arp_handler.hpp`:

- **Add static entry** — `set_static_arp_entry(ifname, ip_bytes, mac)` installs a static
  ARP table entry via `ioctl(SIOCSARP)`, used to make `--dst-mac`-style destination-MAC
  overrides stick at the kernel level rather than only at the packet-construction level.

- **Delete static entry** — `delete_static_arp_entry(ifname, ip_bytes)` removes the
  entry afterward, keeping the host's ARP table clean once the scan (or a `--split`
  namespace teardown) completes.

---


### 35.1 Batched ARP resolution and `--dst-mac` pinning

- **Batched ARP**: on-link IPv4 targets are resolved through an `AF_PACKET` ARP socket with its own small `io_uring`
  ring (512 entries), in **groups of 63 targets** per batch. The results fill the MAC cache used by host discovery and by the
  per-host output (§40).
- **`--dst-mac` pinning**: for a same-subnet target, the supplied MAC is installed as a static ARP entry before probing and removed at
  the end; needs `root`/`CAP_NET_ADMIN`. A `[--dst-mac]` warning is printed when the pin fails (§15).

### 35.2 ARP retransmission and internal ARP modes

- Targets that have not answered are re-sent over the same ring in later rounds (`retransmit_arp_requests_uring()`), so a lost frame does not
  leave a host without a MAC.
- The code has an internal ARP operation mode (`ArpOpMode`: REQUEST, REPLY, GRATUITOUS). No command-line option exposes it.

---

## 36. Local network diagnostics

All in `utils.cpp`, reading directly from `/proc` and `/sys` rather than shelling out:

- **Interface health assessment** — `assess_interface_health(ifname, out)` reads
  `/sys/class/net/<if>/speed`, `/duplex`, and `/carrier` to report link speed (Mbps),
  duplex mode, and carrier (link-up) state.

- **Local firewall detection** — `detect_local_firewall_active()` checks
  `/proc/net/ip_tables_names` (iptables rules present) and `/proc/net/nf_tables`
  (nftables rules present) independently, returning both flags.

- **ICMP rate-limit inspection** — `get_icmp_ratelimit(ratelimit_ms, ratemask)` reads
  `/proc/sys/net/ipv4/icmp_ratelimit` and `/icmp_ratemask`; when a nonzero rate limit is
  detected, Shiv surfaces a `[note] local icmp_ratelimit=...` warning since it can
  throttle Shiv's own outbound ICMP-dependent probes (discovery, traceroute).

- **Conntrack table lookups** — `conntrack_has_entry(target_ip)` scans
  `/proc/net/nf_conntrack` for an existing tracked connection to a target, used as
  corroborating evidence for locality assessment (§34) and (implicitly) as a discovery
  signal alongside the ARP/NDP neighbor cache.

---

## 37. Cloud/CDN/Tor IP-range provider lookup

`utils.cpp` maintains sorted IPv4/IPv6 CIDR-range tables (`g_v4_ranges`, `g_v6_ranges`)
loaded from provider-published range files:

- **Target-IP-to-provider matching** — `lookup_ip_provider(ip, out_label)` does a
  binary-search (`std::upper_bound`) lookup against the sorted range tables: O(log n)
  per query rather than a linear CIDR scan: supporting both IPv4 (`uint32_t` address
  space) and IPv6 (`unsigned __int128` address space via `ipv6_to_u128()`).

- **Provider label annotation on the scan report** — a match annotates the target with a
  human-readable label directly in scan output, e.g. `[Cloudflare Inc]`. Providers
  loaded via `load_ip_range_databases()`: **AWS** (parsed from the AWS
  `ip-ranges.json`-style service/region/CIDR format via `load_aws_range_file()`, so AWS
  labels include the specific service and region, e.g. `"EC2 us-east-1"`),
  **Cloudflare**, **Akamai Technologies**, **Microsoft Azure**, **DigitalOcean LLC**,
  **Google LLC**, **Alibaba Cloud**, **Fastly Inc**, **Hetzner Online GmbH**, **The
  Constant Company (Vultr)**, **Zscaler Inc**, **Googlebot Crawler**, **Linode/Akamai
  Connected Cloud**, and **Tor Exit Node**. Range files are scanned line by line via `for_each_line()`
  rather than being read into one large `std::string`, keeping load fast even for large provider range lists.

---


## 38. Output & result saving

### 38.1 Console rendering

`print_output()` / `capture_output()` (`scan.hpp`) route every category of scan output through a single
`PrintOutputType` enum (`PORT_RESULT`, `PORT_RESULT_CUSTOM`, `NOT_SHOWN_MESSAGE`, `SCAN_HEADER`, `SCAN_SUMMARY`,
`HOST_HEADER`, `PORT_TABLE_HEADER`, `HOST_STATUS`, `MAC_ADDRESS`, `SCAN_TIMING`, `MULTI_IP_SEPARATOR`,
`THREAD_SUMMARY`, `OVERALL_HEADER`, `DOWN_HOSTS_SUMMARY`, `OVERALL_COMPLETION`, `INTERRUPTION_MESSAGE`,
`RTT_INFO`, `CPU_TIME`, and more) so console rendering and file/string capture share one formatting path.
`capture_output()` returns the same content `print_output()` would print, which is how the file writer
reuses it (via `TeeBuf` in `handler.hpp`, a thread-safe `streambuf` that mirrors output into a capture buffer).

### 38.2 "Not shown" summaries

When `-p` lists **9 or fewer** ports, every closed/filtered port is printed individually. Otherwise they
are collapsed into a "Not shown" line:

- TCP and UDP use the **same rule**: the "Not shown" line for no-response ports is printed only when **more than 4**
  ports are hidden; closed ports are summarised separately (`N closed tcp ports (reset)` / `N closed udp ports (port-unreachable)`).
- If a host has no open ports and ports were collapsed, a small **sample** of hidden ports (up to 5, well-known service
  ports first) is shown so the output is not empty.
- Labels follow the scan type: *filtered* for most TCP scans, *confused* for RST-expecting scans and for UDP silence (§1).

### 38.3 File output (`-o`)

`-o <file>.txt` sets `config.output_file`; `save_scan_results()` writes the results plus the raw captured log. The
file is created **securely**: mode `0600`, opened with `O_NOFOLLOW`, required to be a regular file (a symlink or
special file is refused), and truncated on open. ANSI colour codes are stripped before writing. For discovery
queries (§53) `-o` writes the list of ranges/ASNs; for `--l2-watch`, `-o` **appends** alerts to a log (§52).

### 38.4 State filter (`--state <list>`)

Open ports are always shown, plus the collapsed summaries above. `--state` lists extra port states:
a comma-separated list of `closed`, `filtered`, `unfiltered`, `confused` (`open|filtered` is accepted as a synonym of `confused`).
For example `--state closed,confused`. `print_state_ports()` prints the matching ports under each host, using the same
state labels as the summaries.

### 38.5 Grepable output (`--grep`)

`--grep` prints a plain, copy-friendly target list at the end of the scan via `print_grepable_output()`,
with an `ip_only` mode for a bare address list versus a fuller per-host line.

### 38.6 Honeypot warning

When a host reports **more than 60 open ports** (for scan types where "open" is a strong signal, i.e. not ACK or WINDOW),
the report adds a warning that the host may be a honeypot or a tarpit, or that a firewall is answering for it.

### 38.7 Per-host reasons and incident reports

See §56 (reasons, conclusions, option attribution) and §42/§43 (incident checkpoints).

---

## 39. Port/service list parsing

`utils.cpp` / `parser.cpp`:

- **`-p` spec or file**: `-p` accepts a comma-separated list, ranges (`start-end`), or a **file** (`ports.txt`: one port per line,
  `#` comments allowed). The argument is treated as a spec when it contains only digits, commas, dashes and spaces,
  otherwise as a file path. **Any invalid entry aborts** parsing (no partial lists). Values are validated against 1–65535,
  de-duplicated and sorted.
- **`--exclude-ports <spec>`** uses the same parser and removes those ports from the final list.
- **Service name mapping**: `read_services_from_file()` loads `/usr/share/shiv/iana_services.txt` (Shiv's own IANA-derived
  copy, not `/etc/services`). The second argument selects the **protocol table**: UDP names for `-sU`, TCP names otherwise.
  Lookups annotate every open port with a service name even when `-sV` is not used (unknown ports show `unknown`).
  *(The previous revision pointed to `/usr/share/shiv/services`.)*
- `--firewalk` has its own default ports (443,80, or 53,123 with `-sU`, §49).

---
## 40. MAC vendor lookup

`load_mac_vendors(filename)` / `get_mac_vendor(mac_address)` (`handler.cpp`), loaded once
at startup from `/usr/share/shiv/mac-vendors.txt` into
`std::unordered_map<std::string, std::string> mac_vendor_map` (pre-sized with `.reserve(35000)`
for the full OUI list). `get_mac_vendor()` extracts the 6-character OUI prefix from a MAC
address string and looks it up directly; results annotate host-discovery and scan output
next to the resolved MAC address (with a special-cased `"ME"` label when the MAC belongs
to Shiv's own scanning host rather than the target).

---

## 41. DNS enumeration (`--enum dns`)

`dns_enum.hpp`/`dns_enum.cpp`. Triggered as one module of the existing `--enum` flag —
`--enum dns` (combinable: `--enum shodan,dns` / `--enum shodan,dns,trail:<key>`) — and
requires a domain-name target rather than a raw IP (`run_dns_enum_step()` in `main.cpp`
bails with a warning if `ip_to_domain_map` is empty). `DnsEnumOptions` has every toggle
default-on, so a bare `--enum dns` runs the full active + passive sweep in one shot; the
two exceptions enabled explicitly by `run_dns_enum_step()` are `ptr_sweep_prefix` (a
whole-/24 PTR sweep, opt-in upstream since it's a couple hundred extra queries per host)
and `google_dork` (enabled only when `GOOGLE_CSE_API_KEY`/`GOOGLE_CSE_CX` are present in
the environment, since it needs credentials that can't be hardcoded).

- **Active phase** — direct queries against the target's resolvers, all fired as one
  concurrent wave through the shared async DNS engine (§41.3) instead of serial round
  trips:
  - Full record-type sweep (A/AAAA/NS/MX/TXT/SOA/CAA/SRV/TLSA/DNSKEY/DS/RRSIG/NSEC/NSEC3/…,
    `DnsRRType`).
  - Zone-transfer (AXFR) attempts against every discovered NS host (`attempt_axfr`,
    `ZoneTransferAttempt` records success/failure/records-pulled/error per NS).
  - Wildcard-aware subdomain brute force (`wordlist_file`, falls back to a built-in
    list), with wildcard detection (`wildcard_dns`/`wildcard_ip_sample`) so
    wildcard-matching hits are filtered unless `skip_wildcard_filter` is set.
  - Wordlist mutation (`mutate_wordlist`, altdns/gotator-style): once real subdomains are
    known from brute force + passive sources, generates env/number/hyphen permutations
    and re-resolves them, capped at `mutation_max_candidates` (default 2000) candidates.
  - DNSSEC presence checking (`DnssecPosture`: DNSKEY/DS/RRSIG presence, key count) plus
    NSEC zone walking (`nsec_walk`, capped at `nsec_walk_max_steps`) to harvest owner
    names from the chain's bitmap gaps.
  - Email-security record collection: SPF, DMARC, BIMI, MTA-STS (both the DNS record and
    the HTTPS-fetched policy body), TLS-RPT, and DKIM selector probing (built-in selector
    list plus `extra_dkim_selectors`) — all captured in `EmailSecurityPosture`.
  - SRV (`query_srv`) and TLSA (`query_tlsa`, tunable `tlsa_ports`, default `{443, 25}`)
    discovery.
  - CNAME-chain subdomain-takeover fingerprinting (`check_takeovers`): each
    `TakeoverFinding` records the CNAME chain, the matched dangling-service pattern (S3,
    GitHub Pages, Heroku, Azure, Netlify, …), and whether an HTTP fingerprint against the
    still-live orphaned endpoint confirmed it (`http_confirmed`/`fingerprint_snippet`).
  - Reverse PTR sweep: every discovered IP (`ptr_sweep_self`) and, when
    `ptr_sweep_prefix` is on, the whole `/24` each IP sits in plus any sibling-ASN
    prefixes found during the passive phase — capped at `ptr_sweep_max_hosts` (default
    256).

- **Passive phase** — no packets sent to the target's own nameservers; pulls from
  third-party datasets to widen the picture beyond what active probing can safely or
  legally reach:
  - crt.sh + Certspotter Certificate Transparency logs (`query_crtsh`/`query_certspotter`).
  - Wayback Machine CDX index, sampled and capped at `wayback_sample_cap` (default 50)
    rather than dumping the full archive (`query_wayback`).
  - RDAP for WHOIS (`query_rdap` → `WhoisRdapInfo`: registrar, created/updated/expires,
    statuses, nameservers).
  - Team Cymru bulk whois for ASN/BGP per resolved IP (`query_asn` → `AsnInfo`), plus
    bgpview.io for same-ASN sibling prefixes (`query_bgp_siblings` → `BgpSiblingPrefix`,
    feeds the prefix PTR sweep above).
  - hackertarget.com, rapiddns.io, and AlienVault OTX passive-DNS aggregators
    (`query_hackertarget`/`query_rapiddns`/`query_otx`), plus urlscan.io
    (`query_urlscan`).
  - Optional Google Custom Search JSON API dorking (`google_dork`, off by default —
    needs a free-tier key+cx from programmablesearchengine.google.com; Shiv does not
    scrape google.com directly, since that violates Google's ToS and gets banned fast).
    Each dork query's outcome is tracked individually in `DorkQueryStatus`
    (`http_status`, `blocked`, `block_reason`, `result_count`) so a 429/CAPTCHA/quota
    problem shows up in the report instead of silently returning zero hits, capped at
    `dork_max_queries_per_run` (default 12) to protect API quota. `extra_dork_templates`
    lets the built-in query set be extended with `{domain}`-substituted templates.
  - Every passive source's pass/fail is tracked generically in
    `PassiveSourceStatus` (`ok`, `rate_limited`, `detail`, `items_found`), so a ban or
    schema change on any one source is visible rather than just contributing zero hosts
    silently.

- **Shared async DNS query engine** — `dns_query_batch()` fires many `(qname, qtype)`
  lookups (`AsyncDnsJob`) concurrently over a small reused socket pool
  (`active_concurrency`, default 300 in-flight) instead of one blocking round trip per
  lookup; it's the engine behind the apex sweep, DNSSEC checks, DKIM selector scan,
  SRV/TLSA discovery, AXFR-NS resolution, PTR sweep, and subdomain brute force (including
  mutated wordlist entries) — replacing what used to be dozens of serial
  `dns_query_generic()` calls. `use_edns0` (default on) advertises a 4096B UDP payload to
  cut TCP fallbacks; brute-force-specific concurrency is tuned separately via
  `brute_concurrency` (default 200).

- **Options, defaults & custom-resolver interaction** — `--dns-servers` /
  `--dns-servers-tls` (handler.hpp's `g_dns_servers`/`g_dns_tls_servers` globals) apply to
  `--enum dns` for server selection, but asymmetrically: `active_server_list()` uses
  `g_dns_servers` when set (falling back to `/etc/resolv.conf`, and then to
  `1.1.1.1`/`8.8.8.8` if that's empty too), while `g_dns_tls_servers` (DoT) is
  deliberately **not** reused — the active phase's generic multi-type queries go out over
  plain UDP/TCP:53 by design, the same as every other DNS enumeration tool; DoT stays
  scoped to normal host resolution. Per-query `timeout_ms`/`retries` (defaults 2000ms/2)
  and separate passive-source tuning (`passive_timeout_ms` default 6000ms,
  `passive_concurrency` default 8 concurrent curl handles) are configured independently.

- **Output & JSON export** — `print_dns_enum_result()` renders a colorized console report
  (same `color::` palette as the rest of Shiv's output) covering every field above;
  `save_dns_enum_result()` writes the full result — including the uncapped host map — to
  JSON when `save_json_file` is set, for downstream tooling rather than console-only
  consumption.

### Additional record types and passive sources

- **SSHFP** records (SSH host-key fingerprints) are collected with the other DNS security records.
- **Email-crypto records**: `OPENPGPKEY` and `SMIMEA`.
- **RIPEstat** is used for ASN lookups and for the holder name of each AS.
- **Stage 2** (`run_dns_enum_two_stage()`): after the first pass, extra passive sources (thc.ip, subdomain.center, domainee) are queried and
  their results are resolved as follow-ups. Each result keeps a discovery-source tag (for example `passive_thc_ip`) that appears in the JSON export.

---

## 42. Send-path packet-loss / drop detection

`RecPross`'s `loss_buffer_pool` / `loss_build_fail` / `loss_kernel_reject` /
`loss_drain_timeout` / `loss_no_socket` / `loss_aborted` fields (`scan.hpp`) track *why*
an intended packet never made it onto the wire, distinguishing send-side drops from the
normal no-reply/RTT-timeout signal already covered in §26 — a port that never got a
probe out isn't the same failure mode as one that got probed and never answered.

- **Loss checkpoints** — six independent atomic counters (`buffer_pool` / `build_fail` /
  `kernel_reject` / `drain_timeout` / `no_socket` / `aborted`, in `TxLossCounters`,
  `scan.hpp`), each incremented at the send path stage where the drop actually happens:
  - **BufferPool** — `pool.acquire()` returns null (the thread-local
    `PacketBufferPool`, §29, is exhausted); the packet is dropped *before* it's even
    built, and every remaining packet in that batch is counted as lost too since the
    batch call aborts (`txloss->buffer_pool.fetch_add(num_packets, ...)`).
  - **Build** — `build_packet()` itself rejects the task; same whole-batch accounting
    as BufferPool (`txloss->build_fail.fetch_add(num_packets, ...)`).
  - **KernelReject** — the underlying `sendmsg()` call fails, read off the CQE
    (`res < 0`) and incremented per failed call rather than per batch.
  - **DrainTimeout** — at batch teardown, in-flight CQEs that never get reaped within
    the wait timeout; the buffers are stranded rather than cleanly freed.
  - **NoSocket** — an IPv6 task arrives with no v6 socket configured (`sock6 < 0`);
    dropped before an SQE is even requested.
  - **Abandoned** — packets still sitting in the local buffer array after the pipeline
    loop exits (`terminate_flag` set mid-scan, or a genuine `io_uring_submit`/`wait`
    error) — a batch-abandonment case, not a full-queue case.

  **SQ (submission-queue) backpressure is not a checkpoint.** When
  `io_uring_get_sqe()` returns null because the send ring is full, the send loop
  explicitly treats this as *not loss* — the packet is retried on the next pass through
  the loop rather than dropped, and no counter is touched. Visibility into it today is
  limited to `[DBG-TX2]`/`[DBG-TX3]` stderr lines under `--debug-send`; there is no
  checkpoint or incident line for it.

  Each counter is a thread-local `std::atomic<uint64_t>` rolled up into
  `result.loss_buffer_pool` / `loss_build_fail` / `loss_kernel_reject` /
  `loss_drain_timeout` / `loss_no_socket` / `loss_aborted` at the end of a port batch
  (copied from the thread-local counters into the batch result), then summed across every batch of a multi-batch scan the same
  way `packets_sent` (§31.3) and `learned_rtt_ms` are.

- **Incident report** — when `tx_loss = loss_buffer_pool + loss_build_fail +
  loss_kernel_reject + loss_drain_timeout + loss_no_socket + loss_aborted` is nonzero
  for a host (or RX-side loss is nonzero — see §43), `handler.cpp` prints an `Incident`
  block beneath the per-host summary, one line per checkpoint that actually saw loss:
```
  Incident
    -> CheckPoint  : BufferPool   | Reason : pool exhausted                | Drops : <n>
    -> CheckPoint  : Build        | Reason : packet build rejected         | Drops : <n>
    -> CheckPoint  : KernelReject | Reason : sendmsg returned error        | Drops : <n>
    -> CheckPoint  : DrainTimeout | Reason : CQE unreaped, buffer stranded | Drops : <n>
    -> CheckPoint  : NoSocket     | Reason : IPv6 task, no v6 socket       | Drops : <n>
    -> CheckPoint  : Abandoned    | Reason : batch aborted / submit error  | Drops : <n>
```
  A zero-loss checkpoint is omitted rather than printed as `0`, so the block only ever
  names the stage(s) that actually dropped something — a scan with no send-path *and*
  no receive-path drops prints no `Incident` block at all.

## 43. Receive-path architecture & RX-loss detection

### 43.1 Architecture

`GlobalRecvCtx` (`scan.hpp`) is created once per scan and shared by every worker:

- **Four raw sockets**: `tcp_sock`, `icmp_sock`, `tcp6_sock`, `icmpv6_sock`, each with its own BPF filter (§25),
  kernel RX timestamps (`SO_TIMESTAMP`) and drop counter (`SO_RXQ_OVFL`). The ICMP socket requests a large buffer
  (via `SO_RCVBUFFORCE` where permitted), because ICMP errors from many targets can burst.
- **One reader thread** drains the `io_uring` receive ring (fixed slot pool, `MAX_LEN` 2048 bytes per frame) and
  demultiplexes each packet by source address (`ip_to_idx` for IPv4, an `IPv6Key` table for IPv6) into a **per-target lock-free queue**
  (`moodycamel::ConcurrentQueue`, capacity `TARGET_QUEUE_CAP` = 2048). Workers pull only their own target's packets, so a slow
  target cannot stall others.
- **ICMP slots**: a small number of dedicated slots receive ICMP/ICMPv6 errors separately from TCP data.
- **Coalescing**: `--batch-settle <us>` (default 500) delays processing slightly so completions arrive in bigger groups, cutting
  wake-ups. `--rcv-uring` and `--rcvbuf` size the ring and socket buffer (§24, §29).

### 43.2 RX loss checkpoints

The receive side keeps its own counters, rolled into `RecPross` per host:

| Checkpoint (as printed) | Meaning | Counter |
|---|---|---|
| `RxKernelDrop` | `SO_RXQ_OVFL`: the socket receive buffer was full, the kernel dropped packets | `rx_kernel_ovfl` |
| `RxCqOverflow` | `io_uring` completion queue overflowed | `rx_cq_overflow` |
| `RxTruncated` | a frame exceeded `MAX_LEN` and was cut | `rx_truncated` |
| `RxSlotStarve` | no free receive slot, re-arm deferred | `rx_slot_starved` |
| `QueueDrop` | the per-target RX queue was full | `rx_queue_drop` |

Other statistics kept per host (not printed as incidents): `rx_enqueued`, `rx_ignored`, `rx_drain_budget_hits`, `rx_queue_hwm`
(queue high-water mark).

These lines are added to the same **`Incident`** block as the send-side checkpoints (§42), for example:

```
  Incident
    -> CheckPoint  : RxKernelDrop | Reason : SO_RXQ_OVFL, recv buffer full | Drops : <n>
    -> CheckPoint  : QueueDrop    | Reason : per-target RX queue full      | Drops : <n>
```

A zero checkpoint is omitted. Typical fixes: raise `--rcvbuf` (and `net.core.rmem_max`), lower `-b`, raise `--rcv-uring`,
or add `--rate`/`--batch-delay` pacing.

---

## 44. UDP scan (`-sU`)

Select with `-sU` (`--udp-scan`). It cannot be combined with TCP scan types. `g_udp_mode` switches the engine's receive filter,
service-name table, probe payloads and state logic.

### 44.1 Probes

Each UDP port gets a **protocol-aware payload** where Shiv knows one; every other port gets an empty datagram. `--data` / `--data-length`
override the built-in payload. The table (`udp_probe_table()` in `scan.cpp`) holds **399 ports**, in these families:

| Family | Ports | Probe |
|---|---|---|
| Core services | 53 | DNS query |
| | 69 | TFTP read request |
| | 123 | NTP client request |
| | 137 | NetBIOS name-status query |
| | 161, 3401 | SNMP get (public community) |
| | 520 | RIP whole-table request |
| | 623 | IPMI/RMCP (ASF) presence ping |
| | 1194 | OpenVPN hard-reset |
| | 1434 | SQL Server Browser |
| | 1900 | SSDP M-SEARCH |
| | 5060 | SIP OPTIONS |
| | 5353 | mDNS `_services._dns-sd._udp.local` query |
| Infrastructure | 67 | DHCP discover |
| | 389 | LDAP search request |
| | 427 | SLP service request |
| | 443 | DTLS 1.0 ClientHello |
| | 500, 4500 | IKE (ISAKMP) main-mode proposal (4500 with the NAT-T zero marker) |
| | 1645, 1812 | RADIUS Access-Request |
| | 1701 | L2TP SCCRQ |
| | 177 | XDMCP query |
| | 5351 | NAT-PMP public-address request |
| Other known services | 7, 80, 626, 3283, 5632, 10080, 27015 | echo, HTTP-over-UDP, serial-number query, Apple Remote Desktop, pcAnywhere, Amanda, Steam A2S |
| | 4666, 4672 | eDonkey/eMule |
| | 27444, 34555 | trinoo `png` probe |
| | 31337 | Back Orifice |
| RPC | 111, 2049, 4045, 17185 | ONC-RPC NULL call (portmapper, NFS, lock manager, and a test program) |
| | about 300 high ports (32768 and up) | ONC-RPC NULL to rpcbind (the dynamic RPC ports) |
| | 135 and 1025-1124 (53 ports) | connectionless DCE/RPC (MS-RPC) header |

**Coverage of the bundled 1001-port UDP list** (`udp_1001_ports.txt`): all 399 table ports are in that list, so **399 ports use a specific probe and
602 use the generic empty datagram**. (Earlier versions of the table also had STUN 3478, CoAP 5683 and memcached 11211 probes; they were removed.)

**Reply validation.** A datagram counts as an answer only if it has the right structure for the probe that was sent (`udp_validate_reply()`):
echoed transaction IDs or cookies, the right message type, and consistent length fields. This covers DNS, NTP, NetBIOS, SNMP, SSDP,
DHCP, TFTP, XDMCP, LDAP, SLP, DTLS, IKE, RIP, IPMI, SQL Browser, RADIUS, L2TP, SIP, NAT-PMP, mDNS, Steam, and both RPC families.
The RPC families are recognised by the shape of the probe, not by port, so every RPC port is covered. Ports without a validator accept any
datagram from the target. Validation is skipped when `--data`, `--data-length` or `--packet-length` is used.
See `shiv_udp_patch_guide.md` for the validation rules per port.

### 44.2 State logic

| Outcome | State |
|---|---|
| Valid protocol reply / UDP data from the target | **open** |
| ICMP *port unreachable* (ICMPv6 type 1 code 4) | **closed** |
| ICMP administratively prohibited (and the other "filter" reasons, §18) | **filtered**, with the router that answered |
| No reply after the retry budget (§45) | **confused** (open\|filtered) |

### 44.3 ICMP-aware reporting

- ICMP errors are matched back to the probe using the quoted header; the ICMP socket (§43) supplies them.
- **ICMP rate-limit detection**: if ICMP answers arrive in a throttled pattern (hosts commonly rate-limit ICMP errors) the report says so, because the remaining silent ports are then probably closed too, not open.
- **All-silent host conclusion**: when every probed UDP port is silent, a per-host conclusion explains whether that looks like
  a firewall drop, a host that is down, or ICMP suppression (§56).

### 44.4 Related

`-sV --udp` probes UDP services after the scan (§6.7). Firewalk supports `-sU` with default ports 53 and 123 (§49).
`--state confused` lists the open|filtered ports (§38.4).

---

## 45. Adaptive retry budget

The retry count per port is no longer fixed. Each port has `retries_cap` between `--retries-min` (default **2**) and
`--retries-max` (default **5**), both in 1–5, with max ≥ min. The cap is derived from observed loss:

- The scan counts **first-try answers** and **rescued answers** (replies that arrived only on a retry). A rescue proves that the first
  packet, or its reply, was lost.
- From those counts Shiv estimates the loss probability *p* and chooses the smallest number of retries *k* such that the chance
  that *all* attempts are lost is about 1%: `k = ceil(ln 0.01 / ln p) - 1`, clamped to `[min, max]`. Counts are periodically halved so
  the estimate follows recent conditions.
- **All-silent targets** do not drive the cap up: silence alone is not evidence of packet loss, so a fully silent host stays near
  `--retries-min` instead of burning the maximum number of packets.
- Retry *delays* are still scaled by the congestion ratio (§26), and under `-T --deadline-retry` retry stages that cannot finish before the
  deadline are skipped (§46).

(The help text contains two overlapping descriptions of `--retries-min/--retries-max`; the one above follows the implementation.)

---

## 46. Completion-time pacing (`-T`, `--deadline-retry`)

`-T <time>` asks Shiv to slow the scan so the port-scan phase takes **about** that long.

- **Format**: a number plus unit `S`, `M` or `H` (case-insensitive; decimals allowed): `10S`, `10M`, `1.5H`. Allowed range **1S – 168H**.
- **Soft and one-way**: it can only make the scan **slower** than the default and never aborts or speeds up a scan that overruns.
  The min/max values are validation limits only.
- **Scope**: sending probes and waiting for replies. `-sV` runs inside the clock but is not planned for; `--traceroute`,
  `--enum` steps and Shodan run afterwards and are **not** counted.
- **Pacer**: a deadline pacer in `scan.hpp` divides the remaining time by the remaining probes to set a per-probe gap, accounting for batch
  overhead and drain time, with a small safety margin and a tail reserved for the last replies/retries (about 2%).
  It layers onto the existing rate/jitter/batch-delay/bandwidth machinery (§27–28).
- **`--deadline-retry`** (needs `-T`): reserves time for retries and skips retry stages that cannot complete before the deadline. This trades
  some filtered-port accuracy for meeting the time.
- **`--debug timing`**: after the scan, prints the final rate, jitter, batch-delay and bandwidth values that the pacer settled on.

```
shiv 10.0.0.0/24 -p 1-1000 -T 10M
shiv 10.0.0.0/24 -p- -T 2H --deadline-retry --debug timing
```

---

## 47. Pre-scan capacity check (Precheck)

Before sending anything, `run_scan_precheck()` (`scan.cpp`) compares the scan's demands with what the machine can supply
and prints a report. Items checked: **Batch** (`-b`), **SendRing** (`--send-uring`), **BufferPool** (`--buf-peak`), **Memory**
(estimated need vs available RAM: warn above 60%, fatal above 95%) and **RxQueue** (batch size against the per-target queue of 2048).

The policy has three modes: `OFF`, `REPORT_ONLY` and `AUTO_FIX` (**the default**; there is no command-line switch for it). With
`AUTO_FIX`, Shiv grows the buffer pool when the slab fits comfortably in memory (within the 65536-buffer hard limit) or lowers the batch
size, and prints what it changed. A request that cannot work (for example a single probe needing more buffers than the pool can ever hold)
is reported as fatal. This prevents the `BufferPool`/`DrainTimeout` losses of §42 at their source.

---

## 48. Passive OS detection (`--os-detect`)

`--os-detect` fingerprints the target OS **without sending extra packets**: it analyses the replies already received during the scan
(typical inputs for passive fingerprinting are TTL, window size, TCP option layout, timestamps and IP-ID behaviour; the exact rules live in `os_detect.cpp`, which was not among the files used for this revision). The detector is a process-wide
object (`g_os_detect`, `os_detect.cpp/.hpp`); its results are printed under each host after the port table. With `--verbose`, the
detailed evidence and score breakdown are included. It complements the active anomaly analysis of §22, and benefits from scan types that elicit
replies (SYN scans). Because it is passive, a host that answers nothing yields no guess.

---

## 49. Firewalk (`--firewalk`)

`--firewalk` finds **where on the path a port is filtered**, by sending probes with increasing TTL and watching which hop stops
forwarding them (`firewalk.cpp`). It works with `-sS`, `-sA` and `-sU`.

| Option | Meaning |
|---|---|
| `--firewalk` | enable; default ports **443,80**, or **53,123** with `-sU`; change with `-p` |
| `--ttl <N>` | first hop to probe (default 1) |
| `--fw-hop <N>` | highest hop to probe/analyse (1–64, default 30) |
| `--fw-gateway <ip\|host\|auto>[,...]` | gateway to check ports against (auto-detected if omitted); one value for all targets, or one per target |
| `--fw-timeout <ms>` | wait per round (100–10000, default 1000) |
| `--fw-retries <N>` | retry rounds for silent hops (0–5, default 2) |
| `--fw-pace <us>` | gap between probes in microseconds (0–100000, default 2000) |
| `--fw-confirm <N>` | slow confirmation probes around a suspected block (0–20, default 5; 0 = off) |
| `--fw-no-controls` | do not add comparison (control) ports: 443/80, or 53/33434 with `-sU` |
| `--fw-no-adaptive` | always wait the full timeout on retry rounds |
| `--fw-sport <fixed\|track\|1024-65535>` | source-port policy (`track` = one source port per target port) |

Control ports help tell "the gateway blocks this port" from "the path is dead", and adaptive waiting shortens retry rounds when
replies already arrived.

---

## 50. IPv6 NDP toolkit

Implemented in `ndp.cpp` / `ndp.hpp` and driven from `handler.cpp`. Several modes run **on their own** and cannot be combined
with a normal scan.

| Option | Behavior |
|---|---|
| `--ndp-multicast` | Echo request to `ff02::1` plus an invalid-option packet so that every host replies (noisy, IDS-visible). Runs alone |
| `--ndp-passive <N>` | Listen N seconds (1–3600) for NS/NA/RA/RS/DAD and send nothing. Runs alone |
| `--rs` | Send a Router Solicitation and parse Router Advertisements: prefixes (L/A flags), M/O flags, lifetime, MTU, DNS, rogue-RA hints. Alone or with `-sn`/`-sn6` |
| `--ndp-guess <prefix/64..120>` | Probe likely addresses: `::1`–`::ff`, embedded IPv4, "wordy" addresses, EUI-64 near known MACs |
| `--ndp-guess-max <n>` | Cap on guessed addresses (default 4096, max 65536) |
| `--ndp-rate <pps>` | NS rate (default 500, max 100000); protects the router's neighbor cache (RFC 6583) |
| `--ndp-fingerprint` | Send variant NS packets (hop limit < 255, zero-length option, missing SLLA, off-link source) and read the responses as a stack hint |
| `--ndp-unicast` | After learning a MAC, send a unicast NS to it (works when multicast is filtered) |
| `--ndp-pin` | With `-sn`/`-sn6`: pin discovered MACs as permanent neighbors until Shiv exits (needs root) |
| `--ndp-eth` | Send NDP via `AF_PACKET`, honoring `--src-mac`, `--vlan`, `--vlan-stack`, `--ether-padding` |
| `--ndp-src <ll\|global\|dad\|addr>` | Source address for NS (needs `--ndp-eth`). `dad` = `::` (a DAD probe; can disturb a host configuring that address) |

---

## 51. Passive discovery (`--netradar`)

`--netradar` watches the wire instead of probing. The interface is put in **promiscuous mode** and Shiv correlates TCP
`SYN`/`SYN-ACK`/`ACK`/`PSH`/`PSH-ACK`/`FIN-ACK` traffic, plus **QUIC** and **DNS** query/response exchanges, to report which hosts have which ports
open. **No packet of Shiv's own is ever sent.** Only traffic crossing the capture NIC is seen: the same LAN segment, a switch mirror/SPAN
port, or an on-path gateway.

- `--time <N>[s|m|h]` (only valid with `--netradar`, and `--l2-watch`): capture for that long, then stop and print one report. A bare number
  means seconds. Without it the capture runs until `Ctrl-C`, and the report still prints once at that point.
- The report is aggregated **by host**, with every open port folded into a single comma-separated cell.
- `--interface <name>` chooses the capture NIC.

```
shiv --netradar
shiv --netradar --time 30s
shiv --netradar --time 5m --interface eth0
```

---

## 52. LAN analysis (`--dualstack`, `--l2-watch`, `--l2-baseline`)

- **`--dualstack`**: groups scanned hosts **by MAC address** and compares open ports between a host's IPv4 and IPv6 addresses, revealing services
  exposed on only one family (a common firewall gap). It needs `-sn`/`-sn6` together with `-sS`, and at least one IPv4 and one IPv6 (link-local)
  target.
  `shiv 192.168.1.10 fd00::10 -sn -sS --dualstack -p 22,80,443 --interface eth0`
- **`--l2-watch`**: a **passive ARP / NDP / Router-Advertisement change detector**; it sends nothing. Needs `--interface`. Runs until
  `Ctrl-C` or `--time`. `-o <file>` **appends alerts to a log**. The process exits with code **2** if a HIGH or CRITICAL alert was raised, which
  makes it usable from scripts and monitors.
- **`--l2-baseline <file>`**: compare against a trusted baseline of IP↔MAC bindings; if the file does not exist, Shiv **learns** and creates it.

```
shiv --l2-watch --interface eth0 --l2-baseline lan.base --time 10m
shiv --l2-watch --interface eth0 --l2-baseline lan.base -o alerts.log
```

### 52.1 `--l2-watch` internals

- **Severities**: INFO, LOW, MEDIUM, HIGH, CRITICAL. The process exits with code 2 when a HIGH or CRITICAL alert was raised.
- **ARP alerts**: someone claims our own address, an IP changes MAC, the gateway MAC changes (CRITICAL), an IP flaps between MACs, and an Ethernet source
  that does not match the ARP sender.
- **Router-advertisement alerts**: a new or rogue router, an RA whose MAC does not match, truncated or malformed RAs, a source link-layer address
  mismatch, router lifetime 0, and changes in hop limit, flags, prefix or MTU.
- **Housekeeping**: alerts are de-duplicated and grouped, CRITICAL alerts are rate-limited, the log has a size budget, and a full binding table is reported.
- **Baseline file (`--l2-baseline`, format v2)**: Shiv refuses a baseline that is world-writable, not a regular file, too large or truncated, or
  that is the same file as the alert log.

---

## 53. Discovery database queries

Standalone queries that need **no target** and no scan (`--cn`, `--org`, `--country`, `--owner`, `--ip`, `--range`, `--asn`, `--ipv4`, `--ipv6`).
Country arguments accept a name (`nepal`, `"south korea"`), an ISO-2 code (`np`) or an ISO-3 code (`npl`), and typos are corrected.

| Category | Options | Result |
|---|---|---|
| **1: ASN / organisation lookup** | `--cn <country>` ; `--org <name>` | `--cn` lists every ASN and org name for a country. `--org` filters (typo-tolerant): with `--cn` it filters that country's list; alone it searches every country |
| **2: IP-range discovery** | `--country <country>` ; `--owner [name]` ; `--ipv4` / `--ipv6` | `--country` fetches a country's public IPv4/IPv6 ranges (RIR / NetworksDB). `--owner` annotates ranges with their owner (one sample address per range, Team Cymru ASN DNS lookup) or filters to one owner/ASN. `--ipv4`/`--ipv6` restrict the family (default both) |
| **3: IP/ASN to domains** | `--ip <ip>` ; `--range <cidr/24>` ; `--asn <ASN>` | `--ip` reverse-looks-up domains hosted on an IPv4 address; `--range` does the same for a /24 (host bits are cleared); `--asn` prints the IPv4/IPv6 routes announced by an ASN (no domain lookups) |

```
shiv --cn nepal
shiv --cn nepal --org "sky broadband"
shiv --country nepal --ipv4 -o np.txt
shiv --country nepal --owner worldlink
shiv --ip 103.48.88.33
shiv --range 103.48.88.0/24
shiv --asn AS45353 --ipv6
```

The ranges produced by `--country ... -o file` can be fed straight back with `-iL`.

---

## 54. SSL/TLS enumeration (`--enum ssl`)

`--enum ssl` (`ssl_enum.cpp` / `ssl_enum.hpp`) performs a dedicated TLS review of each target, using `poll()`-driven asynchronous
handshakes so many hosts and ports are handled concurrently. It reports: the certificate **chain**, **SANs**, **key strength**, **expiry**,
**OCSP / Certificate Transparency** information and **SNI variance** (whether the server answers differently for different SNI names), and
can export JSON. It is the in-depth counterpart to the lightweight certificate extraction used by `-sV` (§6.4).

`--enum` modules can be combined, in any order: `shodan`, `ssl`, `dns`, `trail:<key>` (§5, §41, §54).

---

## 55. Server mode (`--server`)

`--server` starts Shiv as a **LAN control-panel server** (`server.cpp` / `server.hpp`): open the printed `https://` link in a browser to run scans
remotely.

| Option | Meaning |
|---|---|
| `--server-port <port>` | public HTTPS port clients connect to (default **8443**) |
| `--server-token <token>` | use a fixed auth token instead of a random one. Length 16–128, restricted character set; not allowed with `--count` |
| `--count <2-15>` | generate that many independent links, each with its own port (consecutive from `--server-port`) and its own random token |

- **TLS** is terminated by **stunnel**, set up by `setup.sh` and started by Shiv. `start_stunnel()` only reports success after a real `connect()` to the
  port succeeds (not merely because `systemctl` returned 0), writes `sslVersionMin = TLSv1.2` into its config, and prints the failure
  log (`journalctl` for the unit, or the manual launch log) when it does not come up.
- Commands received from the browser are split with `tokenize_command_line()`, and `command_requests_nested_server()` rejects a request that would start
  another server from inside the panel.

```
shiv --server
shiv --server --server-port 9443
shiv --server --count 5          # five links on ports 8443-8447
```

---

## 56. Result reporting: reasons, conclusions & option attribution

After each host's port table, `handler.cpp` builds a short report that explains **why** the result looks as it does:

- **Reasons**: ICMP / ICMPv6 outcomes are turned into plain-language lines with a hint, e.g. *"net admin prohibited: ACL/router policy blocks the
  subnet"*, *"host admin prohibited"*, *"communication admin prohibited: iptables REJECT / firewall policy"*, *"port unreachable: firewall REJECT / NAT / router
  answering for the port"* (§18), including **which router** replied.
- **Warnings**: non-fatal ICMP conditions (fragmentation needed, TTL expired, reassembly timeout, bad SPI, parameter problem) are summarised once;
  floods are capped.
- **Conclusions**: for UDP, a conclusion line summarises all-silent hosts and ICMP rate limiting (§44.3).
- **Option attribution**: options that change what the target sees (IPv6 extension headers, bad checksums, fragmentation, IP flags, TTL, DSCP/TOS)
  are listed with a guess of their effect, such as *"usually dropped"*, *"target ignores it"*, *"usually discarded"*, and a note that
  the same scan should be repeated without them for comparison.
- **Incidents**: send-side and receive-side loss checkpoints (§42, §43).
- **Honeypot warning** for hosts with more than 60 open ports (§38.6).

---

## 57. Built-in help system

`shiv --help` prints a **numbered list of topics only**; `shiv --help <N>` prints one topic, `shiv --help all` prints everything. An unknown number prints
`No help topic N (valid: 1-25)`. Text lives in `print_full_help()` (`handler.cpp`). Topics:

| # | Topic | # | Topic |
|---|---|---|---|
| 1 | Scan Modes | 14 | Firewalk Options |
| 2 | TCP Headers | 15 | Multi Host Specification |
| 3 | IP Headers | 16 | State Machine Scan |
| 4 | IPv6 Options | 17 | Enumeration Options |
| 5 | Linux Namespace Options | 18 | Passive Discovery Options |
| 6 | Version Detection Options | 19 | Discovery Options |
| 7 | TCP Options Control | 20 | Filtered State Tackle Controller / Performance Options |
| 8 | Packet Segments / Fragmentation | 21 | Pace Control |
| 9 | Payload Options | 22 | Buffer Management |
| 10 | Ethernet / ARP Options | 23 | Debug Options |
| 11 | IPv6 NDP Options | 24 | Server Options |
| 12 | Host Discovery | 25 | LAN Options |
| 13 | Miscellaneous Options | | |

---

## 58. Command-line grammar & validation rules

- **Positional targets** are everything that is not an option or an option's value; options may appear in any order. For scan-type flags, the last one given wins.
- **Pre-scanned flags**: `-4`/`-6` and `--dns-servers[-tls]` are read before the main loop, so position does not matter.
- **Unknown options** and options missing a required value abort with an error.
- **Mutually exclusive / dependent options** (enforced by the parser, or stated in the help text where the check lives in `main.cpp`):
  - `-sU` cannot be combined with a TCP scan type.
  - `--data` and `--data-length` replace each other (last wins).
  - `--frag`: `zof` with `ofo` is rejected; duplicate tokens are rejected.
  - `--atomic-frag` cannot be combined with `-f` / `--mtu`.
  - `--rate-dyn-*` cannot be combined with an explicit `--rate`; `--batch-delay-dyn-*` cannot be combined with an explicit `--batch-delay`.
  - `--retries-max` must be ≥ `--retries-min`; both are 1–5.
  - `--time` is only valid with `--netradar` (and `--l2-watch`).
  - `--l2-watch` requires `--interface`; `--dualstack` requires `-sn`/`-sn6` with `-sS`; `--ndp-src` requires `--ndp-eth`.
  - `--ndp-passive` and `--ndp-multicast` run on their own.
  - `--split` requires `--split-ip` and/or `--split-ip6` with the matching gateway.
  - `--server-token` is not allowed with `--count`; `--count` is 2–15.
  - `--firewalk` supports `-sS`, `-sA`, `-sU`.
  - `-T` accepts 1S–168H; `--deadline-retry` needs `-T`.
- In server mode (§55) the browser's command is tokenized and parsed by the same `parse_command_line()` rules.

---

---

## 59. Engine internals and safeguards

Behavior that is built into the engine and has no command-line option of its own.

### 59.1 Startup checks
- **Banner**: OS name, kernel version, an io_uring support check (kernel 5.1 or newer), and the async-I/O and queue libraries in use.
- **Network check**: before options are parsed, Shiv opens a UDP socket toward 8.8.8.8:53. If that fails it prints that the network seems down and
  exits. `--l2-watch` skips the check.

### 59.2 Network-disconnect abort
During a scan, a send that fails with `ENETDOWN` or `ENONET`, or 8 `ENETUNREACH` failures in a row, stops the scan with
`[!] Network disconnected`, instead of reporting every remaining port as filtered. The flag is reset between hosts.

### 59.3 Receive-side timing and validation
- **Clock bridging**: the offset between the steady clock and the system clock is calibrated (best of 8 samples) so kernel receive timestamps
  can be used for RTT (§26).
- **ICMP quote validation**: the ICMPv4 checksum is verified, and for ICMPv6 the quoted layer-4 header is located, before an ICMP error is
  trusted (§18).
- **Duration estimate**: `estimate_scan_duration_ms()` estimates scan time from the rate, jitter, batch-delay and RTT settings (§46).

### 59.4 Shared async I/O (`async_io.cpp`)
Version detection and enumeration use one process-wide reactor with a configurable thread count, non-blocking connects, a cache of OpenSSL contexts
keyed by the TLS settings, and a TLS handshake trace that feeds the diagnosis below.

### 59.5 Version-detection internals (`control.cpp`)
- **TLS failure diagnosis**: `tls_diagnose()` names the TLS alert, the handshake step that failed, and a hint. Findings are collected per host and port
  as version notes and printed together.
- **Reachability pre-check**: a TCP connect followed by one HTTP GET, to tell a closed port from a filtered one.
- **HTTP fallback ladder**: the "400 SSL twin" fingerprint (a plain-HTTP 400-class answer on a TLS port), a retry from source port 443, invalid-method probes,
  WebSocket upgrade confirmation, and SPA redirect following.
- **Redirect safety**: redirects to internal or private addresses are not followed.
- **Body decoding limits**: chunked decoding, inflate with a size cap, and zstd with a window cap (only when built with zstd support).
- **Header extraction**: `Report-To` groups and Cross-Origin-Opener-Policy reporting headers are collected along with all other headers.

### 59.6 Low-level utilities (`utils.cpp`)
- **SIMD checksums**: AVX2 and SSE2 versions of the Internet checksum, chosen at run time.
- **Interface kind**: interfaces are classified as physical or virtual (via `/sys/class/net/<if>/device`), which feeds the locality logic of §34.

---

## Changelog since the previous documentation

### Added
- **Scan engine**: `-sU` UDP scan with protocol probes, `confused` (open|filtered) state, ICMP-aware UDP reporting (§44); `--state` (§38.4);
  rescue-based adaptive retry budget with `--retries-min/--retries-max` (§45); `-T`, `--deadline-retry`, `--debug timing` (§46);
  pre-scan Precheck (§47); four-socket receive architecture with reader thread and per-target queues, new RX incident checkpoints (§43);
  `--port-timeout`, `--rcvbuf`, `--batch-settle`, `--cong-curve`, `--sqpoll`, `--sqpoll-threshold`, `--buf-peak`, `--intensity`, `--save`, `--sv-connect-timeout`.
- **Packet crafting**: `--atomic-frag` (§14), `--chain split` (reserved, rejected as not implemented), `--ip-tos`, `--ip-id` numeric values, `--tsecr`, `--tcp-ao`, `--tcp-mtcp`,
  `--inj-tfo-cookie len:/str:/hex:`, `--frag` token lists with `lap` size, `-f` sizes below 8 (experimental).
- **Analysis tools**: `--os-detect` (§48), `--firewalk` + `--fw-*` (§49), NDP toolkit (§50), `--netradar` + `--time` (§51), `--dualstack`,
  `--l2-watch`, `--l2-baseline` (§52), discovery queries (§53), `--enum ssl` (§54), `--server` (§55).
- **Usability**: numbered help (`--help`, `--help N`, `--help all`) (§57); `-4` / `-6`; `--exclude-ports`; `-p <file>`; `--split-config`;
  `--interface` socket binding (§34.1); batched ARP and `--dst-mac` pinning (§35.1); reason/conclusion/option-attribution reporting (§56); honeypot warning.

### Changed
- `--enum` is a module list (`shodan`, `ssl`, `dns`, `trail:<key>`).
- Value ranges: `--ttl` 0–255; `--mss` 0–65535; `--ws` 0–255; `--win-size` 0–65535; `--t` 0–4294967295.
- `--ip-id`: numeric value replaces the `constant` keyword; `--fixed-ip-id` is deprecated.
- `--send-uring` default is auto (2048); SQPOLL threshold is counted **per host batch**; `--rate-dyn-max` applies once congestion is seen.
- Services file: `/usr/share/shiv/iana_services.txt` (TCP/UDP aware).
- BPF filtering is per socket and per family (§25).
- Fatal-signal handling no longer calls `emergency_cleanup()` (§33).
- `-o` output is written with mode 0600, no symlinks, ANSI stripped (§38.3).
- "Not shown" summaries behave the same for TCP and UDP (§38.2).

### Added (internals and UDP)
- Engine internals that had no option of their own are now documented (§59), plus DNS enumeration additions (§41), ARP retransmission (§35.2) and `--l2-watch` internals (§52.1).
- UDP probe table grown to 399 ports with per-protocol reply validation (§44.1). Removed probes: STUN (3478), CoAP (5683), memcached (11211).

### Fixed (help text and parser)
- `-f` help and error messages now describe the real rule (even 2–65528; IPv6 rounds to a multiple of 8) and warn on non-multiples of 8.
- `--debug` help token `tll` corrected to `ttl`.
- `--ip-id` help no longer lists the nonexistent `forged` mode.
- `--inj-tfo-cookie`: help and messages now match the real behavior (odd = valid, even = sent as-is, no auto-padding).
- Duplicate stale `--retries-min/--retries-max` help lines removed; duplicate `--prsum` names removed.
- `--chain split` is rejected at parse time.
- `--intensity`, `--save` and `--sv-connect-timeout` are in the help; `--nops` default shown as 0.
- `--sv-timeout` renamed to `--sv-read-timeout` (the old name still works with a deprecation notice) so it is clearly the response wait and not the connect wait (§6.1.1).
- `--intensity` default changed from 7 to **4** and the value is now validated as 0–9.

### Removed
- `--trail <key>` (use `--enum trail:<key>`).
- The `constant` IP-ID keyword.
- Bare `--enum` meaning "Shodan" (name the module).
- The previous documentation's statement that mmap is used for range and port files (not asserted in this revision).

---

## Resolved inconsistencies and remaining notes

These ten help-text/parser/struct disagreements were found while writing this document. After the fixes described
below, the help text, the parser and this document agree.

| # | Issue | Resolution |
|---|---|---|
| 1 | `-f` help said "multiple of 8", parser accepted any even size | Help and errors now say "even 2–65528"; non-multiples of 8 print a warning; IPv6 rounds down to a multiple of 8 (§14) |
| 2 | `--debug tll` typo | Now `ttl` (§23) |
| 3 | Help listed an IP-ID mode `forged` | Removed; usage is `--ip-id <mode\|0-65535>` (§11) |
| 4 | TFO cookie help said even = test, parser padded to odd, `str:`/`hex:` messages claimed padding | Odd = valid, even = sent as-is with a warning; no padding (§10.2) |
| 5 | `--retries-min/--retries-max` listed twice | Stale duplicate removed (§45) |
| 6 | `--prsum` list repeated names | 20 distinct names (§13) |
| 7 | `--chain split` parsed but unimplemented | Rejected in the parser with a clear message (§8) |
| 8 | `--intensity`, `--save` missing from help | Added (§6.1) |
| 9 | `--nops` default 1 in help, 0 in code | Default is 0, as in the code (§10) |
| 10 | `sv_connect_timeout_sec` had no flag, and `--sv-timeout` was easy to confuse with it | New `--sv-connect-timeout <sec>`; `--sv-timeout` renamed `--sv-read-timeout` (§6.1.1) |

**UDP table issues (`scan.cpp`)**, fixed by the edits in `shiv_udp_patch_guide.md`:

| Issue | Resolution |
|---|---|
| Port 1194's OpenVPN probe was overwritten by the MS-RPC list | 1194 removed from the MS-RPC list |
| Port 34555's trinoo probe was overwritten by the RPC dynamic-port list | 34555 removed from the dynamic list |
| Reply validation covered only 5 ports; every other port accepted any datagram | Validators added for the protocols in §44.1, and RPC validated by probe shape |

**Remaining notes**
- `--intensity` is validated as 0–9 in the parser. Confirm that 9 is the highest rarity in your probe database.
- Fatal signals (`SIGSEGV`, `SIGABRT`, …) exit through `_exit()` without `emergency_cleanup()`, so a crash can leave static ARP entries or firewall rules behind (§33).

---

## Appendix A: Complete option index

| Area | Options | Section |
|---|---|---|
| Scan types | `-sS -sU -sF -sA -sN -sX -sW -sM -sCW -sE -sUG -sPH -sH -sK -sG -sR -sD -sJ -G` | 9, 20, 44 |
| Targets | `<IP/CIDR/domain,...>` `-iL` `-4` `-6` `-S` `-p` `--exclude-ports` | 2, 39 |
| DNS | `--dns-servers` `--dns-servers-tls` | 3 |
| Host discovery | `-sn` `-sn6` `-Pn` | 17 |
| TCP header | `--win-size` `--seq-num` `--mss` `--ws` `--sack` `--t` `--tsecr` `--nops` `--inj-tfo-cookie` `--tcp-ao` `--tcp-mtcp` `-g` `--sport-range` | 10, 16 |
| IP header | `--ttl` `--dscp` `--ip-tos` `--ip-id` `--fixed-ip-id` `--ip-rsa` `--ip-security` `--ip-flags` | 11 |
| Checksums | `--badsum` `--prsum` | 13 |
| Payload / size | `--data` `--data-length` `--packet-length` | 12 |
| Fragmentation | `-f` `--frag` `--mtu` `--atomic-frag` | 14 |
| IPv6 ext. headers | `--hop` `--dest` `--route` `--ah` `--esp` `--flow` `--chain` `--stop` | 8 |
| Ethernet / ARP | `--src-mac` `--dst-mac` `--ether-type` `--vlan` `--vlan-stack` `--ether-dst-multicast` `--ether-padding` | 15 |
| NDP | `--ndp-multicast` `--ndp-passive` `--rs` `--ndp-guess` `--ndp-guess-max` `--ndp-rate` `--ndp-fingerprint` `--ndp-unicast` `--ndp-pin` `--ndp-eth` `--ndp-src` | 50 |
| Namespace | `--split` `--split-config` `--split-ip` `--split-gw` `--split-ip6` `--split-gw6` `--split-mac` `--split-iface` | 19 |
| Version detection | `-sV` `--sv-read-timeout` (`--sv-timeout` deprecated) `--sv-connect-timeout` `--intensity` `--udp` `--force-raw` `--force-http` `--force-https` `--tls-verify` `--tls-ca` `--tls-ca-path` `--tls-cert` `--tls-key` `--tls-sni` `--host` `--verbose` `--save` | 6 |
| Enumeration | `--enum shodan\|ssl\|dns\|trail:<key>` | 5, 41, 54 |
| Firewalk | `--firewalk` `--ttl` `--fw-hop` `--fw-gateway` `--fw-timeout` `--fw-retries` `--fw-pace` `--fw-confirm` `--fw-no-controls` `--fw-no-adaptive` `--fw-sport` | 49 |
| Passive / LAN | `--os-detect` `--netradar` `--time` `--dualstack` `--l2-watch` `--l2-baseline` | 48, 51, 52 |
| Discovery queries | `--cn` `--org` `--country` `--owner` `--ipv4` `--ipv6` `--ip` `--range` `--asn` | 53 |
| Timing / pacing | `-T` `--deadline-retry` `--port-timeout` `--rate` `--jitter` `--batch-delay` `--bandwidth` `--set-rtt` | 26–28, 46 |
| Tuning | `--retry-delay-min/max/floor-div` `--retries-min/max` `--cong-alpha-up/down` `--cong-curve` `--rto-mult` `--rto-pad1/2` `--rate-dyn-window/min/max` `--batch-delay-dyn-min/max` `--buf-peak` `--batch-settle` `--sqpoll-threshold` | 26, 27, 29, 45 |
| Buffers | `--rcv-uring` `--rcvbuf` `--send-uring` `--sqpoll` `-b` | 24, 29, 30 |
| Output | `-o` `--grep` `--state` `--traceroute` `--interface` `--debug recv\|send\|rtt\|wsn\|ttl\|demux\|strack\|timing` | 23, 34, 38 |
| Server | `--server` `--server-port` `--server-token` `--count` | 55 |
| Help | `--help [N\|all]` | 57 |