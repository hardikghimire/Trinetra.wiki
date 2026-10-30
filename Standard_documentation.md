# Shiv: Feature Documentation

Shiv is a C++ raw-socket network scanner built around a custom `io_uring` send/receive
engine, a full Ethernet/IP/TCP/IPv6 header-manipulation stack, an async HTTP/TLS
service-fingerprinting subsystem, and a Linux-namespace traffic-isolation mode. This
document is a precise, implementation-grounded reference for every feature area in the
codebase, organized to match the project's feature map 1:1. Flag names, defaults, and
value ranges below are taken directly from `main.cpp`'s option table and `handler.cpp`'s
`print_full_help()`, not paraphrased from memory.

---

## Table of Contents

1. [Port state determination](#1-port-state-determination-open--closed--filtered--unfiltered--confused)
   - [1.1 Open](#1-port-state-determination-open--closed--filtered--unfiltered--confused)
   - [1.2 Closed](#1-port-state-determination-open--closed--filtered--unfiltered--confused)
   - [1.3 Filtered](#1-port-state-determination-open--closed--filtered--unfiltered--confused)
   - [1.4 Unfiltered](#1-port-state-determination-open--closed--filtered--unfiltered--confused)
   - [1.5 Confused](#1-port-state-determination-open--closed--filtered--unfiltered--confused)
2. [Target specification & parsing](#2-target-specification--parsing)
   - [2.1 Single host / domain](#2-target-specification--parsing)
   - [2.2 Comma-separated target list](#2-target-specification--parsing)
   - [2.3 CIDR expansion](#2-target-specification--parsing)
   - [2.4 Target-list file with domain resolution](#2-target-specification--parsing)
3. [DNS resolution](#3-dns-resolution)
   - [3.1 System resolver](#3-dns-resolution)
   - [3.2 Custom resolvers](#3-dns-resolution)
   - [3.3 DNS-over-TLS](#3-dns-resolution)
4. [Reverse DNS (PTR) lookup with cache](#4-reverse-dns-ptr-lookup-with-cache)
5. [Public database enrichment](#5-public-database-enrichment)
   - [5.1 Shodan InternetDB](#5-public-database-enrichment)
   - [5.2 SecurityTrails subdomain enumeration](#5-public-database-enrichment)
6. [Service / version detection](#6-service--version-detection)
   - [6.1 TCP probing](#6-service--version-detection)
   - [6.2 UDP probing](#6-service--version-detection)
   - [6.3 Banner-grab-only mode](#6-service--version-detection)
   - [6.4 Forced HTTP/HTTPS probing](#6-service--version-detection)
   - [6.5 TLS verification, custom CA, mutual TLS, SNI override](#6-service--version-detection)
   - [6.6 HTTP Host-header override](#6-service--version-detection)
   - [6.7 TLS certificate extraction](#6-service--version-detection)
   - [6.8 HTTP response parsing (status, title, redirects, body decompression)](#6-service--version-detection)
   - [6.9 Base nmap-style probe/response signature matching](#6-service--version-detection)
   - [6.10 Dynamic platform signature matching (second-stage classification)](#6-service--version-detection)
7. [IPv6 dual-stack packet support](#7-ipv6-dual-stack-packet-support)
8. [IPv6 extension-header manipulation](#8-ipv6-extension-header-manipulation)
   - [8.1 Hop-by-Hop Options](#8-ipv6-extension-header-manipulation)
   - [8.2 Destination Options](#8-ipv6-extension-header-manipulation)
   - [8.3 Routing header](#8-ipv6-extension-header-manipulation)
   - [8.4 Authentication Header](#8-ipv6-extension-header-manipulation)
   - [8.5 ESP header](#8-ipv6-extension-header-manipulation)
   - [8.6 Flow Label manipulation](#8-ipv6-extension-header-manipulation)
   - [8.7 Extension-header chain ordering/duplication](#8-ipv6-extension-header-manipulation)
   - [8.8 Early chain termination](#8-ipv6-extension-header-manipulation)
9. [TCP scan-type / flag-combination engine](#9-tcp-scan-type--flag-combination-engine)
   - [9.1 Standard scan types: SYN, FIN, ACK, NULL, XMAS, WINDOW, MAIMON](#9-tcp-scan-type--flag-combination-engine)
   - [9.2 Additional flag-based scan types: CWR, ECE, URG, PSH](#9-tcp-scan-type--flag-combination-engine)
   - [9.3 Custom named scan combinations](#9-tcp-scan-type--flag-combination-engine)
10. [TCP option manipulation](#10-tcp-option-manipulation)
   - [10.1 Maximum Segment Size](#10-tcp-option-manipulation)
   - [10.2 Window Scale](#10-tcp-option-manipulation)
   - [10.3 SACK permitted](#10-tcp-option-manipulation)
   - [10.4 Timestamp option](#10-tcp-option-manipulation)
   - [10.5 NOP padding](#10-tcp-option-manipulation)
   - [10.6 TCP Fast Open cookie injection](#10-tcp-option-manipulation)
   - [10.7 TCP Authentication Option](#10-tcp-option-manipulation)
   - [10.8 Multipath TCP capability](#10-tcp-option-manipulation)
11. [IP header field control](#11-ip-header-field-control)
    - [11.1 TTL control](#11-ip-header-field-control)
    - [11.2 DSCP/TOS field control](#11-ip-header-field-control)
    - [11.3 IP-ID generation strategy selection](#11-ip-header-field-control)
    - [11.4 IP Router Alert option](#11-ip-header-field-control)
    - [11.5 IP Security Option (IPSO)](#11-ip-header-field-control)
    - [11.6 IP fragment-flag control](#11-ip-header-field-control)
12. [Custom payload & packet-size control](#12-custom-payload--packet-size-control)
    - [12.1 Custom payload injection](#12-custom-payload--packet-size-control)
    - [12.2 Random payload generation](#12-custom-payload--packet-size-control)
    - [12.3 On-wire packet-length pinning](#12-custom-payload--packet-size-control)
13. [Checksum manipulation](#13-checksum-manipulation)
    - [13.1 Full invalid checksum](#13-checksum-manipulation)
    - [13.2 Partial/varied corruption strategies](#13-checksum-manipulation)
14. [IP fragmentation & reassembly-evasion](#14-ip-fragmentation--reassembly-evasion)
    - [14.1 IP fragmentation](#14-ip-fragmentation--reassembly-evasion)
    - [14.2 Out-of-order fragments](#14-ip-fragmentation--reassembly-evasion)
    - [14.3 Zero-offset-last fragment](#14-ip-fragmentation--reassembly-evasion)
    - [14.4 Overlapping fragments](#14-ip-fragmentation--reassembly-evasion)
    - [14.5 MTU constraint](#14-ip-fragmentation--reassembly-evasion)
15. [Custom Ethernet/VLAN framing](#15-custom-ethernetvlan-framing)
    - [15.1 Source MAC spoofing](#15-custom-ethernetvlan-framing)
    - [15.2 Destination MAC override](#15-custom-ethernetvlan-framing)
    - [15.3 Custom EtherType](#15-custom-ethernetvlan-framing)
    - [15.4 Single 802.1Q VLAN tagging](#15-custom-ethernetvlan-framing)
    - [15.5 Double-tagged QinQ](#15-custom-ethernetvlan-framing)
    - [15.6 Multicast destination framing](#15-custom-ethernetvlan-framing)
    - [15.7 Ethernet frame padding](#15-custom-ethernetvlan-framing)
16. [Per-attempt source-port control](#16-per-attempt-source-port-control)
    - [16.1 Fixed source port per retry attempt](#16-per-attempt-source-port-control)
    - [16.2 Source-port range per retry attempt](#16-per-attempt-source-port-control)
17. [Host discovery](#17-host-discovery)
    - [17.1 ARP-based discovery](#17-host-discovery)
    - [17.2 NDP-based discovery](#17-host-discovery)
    - [17.3 ICMP/ICMPv6 echo discovery](#17-host-discovery)
    - [17.4 Skip-discovery mode](#17-host-discovery)
18. [Port-state classification & response processing](#18-port-state-classification--response-processing)
    - [18.1 Open/closed/filtered/unfiltered/confused classification](#18-port-state-classification--response-processing)
    - [18.2 ICMP admin-prohibited reason detection](#18-port-state-classification--response-processing)
19. [Network-namespace isolation](#19-network-namespace-isolation)
    - [19.1 Namespace + macvlan device creation](#19-network-namespace-isolation)
    - [19.2 Automated outbound-RST blocking](#19-network-namespace-isolation)
    - [19.3 Persisted split-namespace configuration loading](#19-network-namespace-isolation)
20. [State-machine scan (full 4-way handshake)](#20-state-machine-scan-full-4-way-handshake)
21. [Traceroute](#21-traceroute)
    - [21.1 TTL-ramp hop probing](#21-traceroute)
    - [21.2 Per-hop RTT over multiple probes](#21-traceroute)
    - [21.3 Reverse-DNS per hop](#21-traceroute)
    - [21.4 MPLS label-stack decoding](#21-traceroute)
    - [21.5 GeoIP/ASN/ISP enrichment](#21-traceroute)
    - [21.6 Destination/unreachable detection](#21-traceroute)
22. [Anomaly / OS-fingerprint analysis](#22-anomaly--os-fingerprint-analysis)
    - [22.1 TTL-based initial-TTL & hop-distance inference](#22-anomaly--os-fingerprint-analysis)
    - [22.2 Window-Size-Negotiation inconsistency detection](#22-anomaly--os-fingerprint-analysis)
23. [Debug/diagnostics subsystem](#23-debugdiagnostics-subsystem)
    - [23.1 Packet-level detail (send/recv)](#23-debugdiagnostics-subsystem)
    - [23.2 RTT calculation tracing](#23-debugdiagnostics-subsystem)
    - [23.3 WSN/TTL anomaly tracing](#23-debugdiagnostics-subsystem)
    - [23.4 Receive-side demux decision tracing](#23-debugdiagnostics-subsystem)
    - [23.5 State-transition tracing](#23-debugdiagnostics-subsystem)
24. [io_uring ring management](#24-io_uring-ring-management)
    - [24.1 Global registered/fixed-fd send & recv rings](#24-io_uring-ring-management)
    - [24.2 Configurable ring depth](#24-io_uring-ring-management)
    - [24.3 SQPOLL kernel-thread submission with poller-thread sharing](#24-io_uring-ring-management)
    - [24.4 Automatic SQPOLL threshold activation](#24-io_uring-ring-management)
    - [24.5 Fallback send path if io_uring is unavailable](#24-io_uring-ring-management)
25. [BPF packet filtering](#25-bpf-packet-filtering)
26. [RTT measurement & adaptive retry/timeout](#26-rtt-measurement--adaptive-retrytimeout)
    - [26.1 Per-port raw RTT sampling (kernel software timestamping, TX + RX)](#26-rtt-measurement--adaptive-retrytimeout)
    - [26.2 Per-target smoothed RTO estimation](#26-rtt-measurement--adaptive-retrytimeout)
    - [26.3 Congestion-aware retry-delay tuning](#26-rtt-measurement--adaptive-retrytimeout)
    - [26.4 RTT seeding](#26-rtt-measurement--adaptive-retrytimeout)
27. [Rate limiting (pacing)](#27-rate-limiting-pacing)
    - [27.1 Fixed packet rate](#27-rate-limiting-pacing)
    - [27.2 Randomized rate range](#27-rate-limiting-pacing)
    - [27.3 Adaptive/dynamic rate bounds](#27-rate-limiting-pacing)
    - [27.4 Per-packet jitter](#27-rate-limiting-pacing)
    - [27.5 Inter-batch delay](#27-rate-limiting-pacing)
28. [Bandwidth throttling](#28-bandwidth-throttling)
    - [28.1 Fixed byte-rate cap](#28-bandwidth-throttling)
    - [28.2 Randomized bandwidth range](#28-bandwidth-throttling)
29. [Buffer pool & concurrency](#29-buffer-pool--concurrency)
    - [29.1 Thread-local packet buffer pool](#29-buffer-pool--concurrency)
    - [29.2 Lock-free concurrent queue](#29-buffer-pool--concurrency)
    - [29.3 Bulk-dequeue batching](#29-buffer-pool--concurrency)
    - [29.4 Pool over-allocation tuning](#29-buffer-pool--concurrency)
30. [Multi-threaded scan orchestration](#30-multi-threaded-scan-orchestration)
    - [30.1 Per-host worker-thread pool](#30-multi-threaded-scan-orchestration)
    - [30.2 Port batching](#30-multi-threaded-scan-orchestration)
31. [Scan duration & CPU-time accounting](#31-scan-duration--cpu-time-accounting)
    - [31.1 Wall-clock scan duration](#31-scan-duration--cpu-time-accounting)
    - [31.2 Process CPU time](#31-scan-duration--cpu-time-accounting)
    - [31.3 Per-host packets-sent count](#31-scan-duration--cpu-time-accounting)
32. [RAII-based resource management / scoped cleanup](#32-raii-based-resource-management--scoped-cleanup)
    - [32.1 Socket/ring/thread resource guards](#32-raii-based-resource-management--scoped-cleanup)
    - [32.2 RST-block scope guard](#32-raii-based-resource-management--scoped-cleanup)
33. [Signal handling & emergency cleanup](#33-signal-handling--emergency-cleanup)
    - [33.1 Graceful interrupt handling](#33-signal-handling--emergency-cleanup)
    - [33.2 Fatal-signal emergency cleanup](#33-signal-handling--emergency-cleanup)
    - [33.3 Namespace/RST-rule teardown on crash](#33-signal-handling--emergency-cleanup)
34. [Route/interface introspection (Netlink)](#34-routeinterface-introspection-netlink)
    - [34.1 Default route lookup](#34-routeinterface-introspection-netlink)
    - [34.2 Interface autodetection](#34-routeinterface-introspection-netlink)
    - [34.3 Target-locality assessment](#34-routeinterface-introspection-netlink)
35. [Static ARP entry management](#35-static-arp-entry-management)
    - [35.1 Add static entry](#35-static-arp-entry-management)
    - [35.2 Delete static entry](#35-static-arp-entry-management)
36. [Local network diagnostics](#36-local-network-diagnostics)
    - [36.1 Interface health assessment](#36-local-network-diagnostics)
    - [36.2 Local firewall detection](#36-local-network-diagnostics)
    - [36.3 ICMP rate-limit inspection](#36-local-network-diagnostics)
    - [36.4 Conntrack table lookups](#36-local-network-diagnostics)
37. [Cloud/CDN/Tor IP-range provider lookup](#37-cloudcdntor-ip-range-provider-lookup)
    - [37.1 Target-IP-to-provider matching](#37-cloudcdntor-ip-range-provider-lookup)
    - [37.2 Provider label annotation on the scan report](#37-cloudcdntor-ip-range-provider-lookup)
38. [Output & result saving](#38-output--result-saving)
    - [38.1 Console output rendering](#38-output--result-saving)
    - [38.2 File output saving](#38-output--result-saving)
    - [38.3 Grepable target list output](#38-output--result-saving)
39. [Port/service list parsing](#39-portservice-list-parsing)
    - [39.1 Port list/range parsing](#39-portservice-list-parsing)
    - [39.2 Port file parsing](#39-portservice-list-parsing)
    - [39.3 Service name/port/protocol mapping](#39-portservice-list-parsing)
40. [MAC vendor lookup](#40-mac-vendor-lookup)
41. [DNS enumeration (--enum dns)](#41-dns-enumeration---enum-dns)
    - [41.1 Active phase](#41-dns-enumeration---enum-dns)
    - [41.2 Passive phase](#41-dns-enumeration---enum-dns)
    - [41.3 Shared async DNS query engine](#41-dns-enumeration---enum-dns)
    - [41.4 Options, defaults & custom-resolver interaction](#41-dns-enumeration---enum-dns)
    - [41.5 Output & JSON export](#41-dns-enumeration---enum-dns)
42. [Send-path packet-loss / drop detection](#42-send-path-packet-loss--drop-detection)
    - [42.1 Loss checkpoints](#42-send-path-packet-loss--drop-detection)
    - [42.2 Incident report](#42-send-path-packet-loss--drop-detection)

---

## 1. Port state determination: open / closed / filtered / unfiltered / confused

Every probed port carries a `PortState` struct (`scan.hpp`) through its attempt lifecycle,
and `process_response()` (`scan.cpp`) resolves each incoming packet into one of the five
outcomes below, written once into `state.reported_state` (`PortState::PortReportedState
{ None, Open, Closed, Filtered }`) and gated by `state.final_state_determined` so a port is
never re-classified after its first definitive answer.

- **Open** — for `SYN` (and its `RAM`/`JATAYU`/`GARUD`/`GANESH` aliases), a combined
  `SYN|ACK` reply with no prior established connection sets `PortReportedState::Open`
  and queues the ACK (plus, on a non-fast scan, a follow-up FIN/ACK) to close out the
  handshake. For `WINDOW` scans, a returned RST with a nonzero TCP window size
  (`window_size > 0`) is read as *open* rather than closed.

- **Closed** — for `SYN`-family scans, a bare RST reply sets
  `PortReportedState::Closed`. For `FIN`, `NULL_SCAN`, `XMAS`, and `MAIMON`, a RST reply
  likewise means *closed*: the inverse convention from SYN-family scans, where RST is
  the *positive* signal rather than the negative one. For `WINDOW` scans, a RST with a
  zero window size is read as *closed*.

- **Filtered** — assigned when a port's full retry budget is exhausted with no response
  at all (`state.reported_state == PortReportedState::None` at retry-exhaustion time),
  pushed into `result.filtered_ports`. Also assigned directly, bypassing the retry wait,
  when an incoming ICMP unreachable carries an admin-prohibited code recognized by
  `IcmpFilterReason` (`NetAdminProhibited`, `HostAdminProhibited`,
  `CommAdminProhibited`): `result.icmp_filter_reasons` records which specific reason
  applied to that port.

- **Unfiltered** — the `ACK` scan's only positive signal: any RST reply (regardless of
  window size) sets `PortReportedState::Open` internally but is printed with the literal
  state label `"unfiltered"`, since a bare ACK probe's RST only proves the port is
  reachable through any intervening filter: it cannot distinguish open from closed the
  way a SYN reply can.

- **Confused** — a display-only relabeling of a *filtered* (no-response) outcome, used
  specifically when the summary line would otherwise say "filtered" for a scan type
  whose own probe is expected to draw a RST
  (`PacketTask::expects_rst_response(scan_type)` true). For those scan types, silence is
  the more ambiguous outcome, so the rolled-up "N tcp ports ... (no response)" summary
  substitutes `state_desc = "confused"` in place of `"filtered"` rather than implying
  the same clean no-response read a SYN scan would give.

```cpp
// scan.cpp: retry-exhaustion path (abridged)
if (state.reported_state == PortState::PortReportedState::None) {
    result.filtered_ports.push_back(port);
    state.reported_state = PortState::PortReportedState::Filtered;
}
state.final_state_determined = true;
```

See §9 for how each `ScanType`'s `expects_rst`/`analyzes_window` flags drive this dispatch,
and §18 for the fuller port-state-classification subsystem, including `IcmpFilterReason`'s
non-fatal warning codes and the receive-side demux validation checks.

---

## 2. Target specification & parsing

Targets are supplied as the positional argument(s) and are normalized through
`process_ip_string()` (`handler.cpp`) into a flat `std::vector<std::string>` of IPs before
any socket is opened.

- **Single host / domain** — a bare IP or hostname. Hostnames are resolved via `resolve_domain_to_ip()`.

- **Comma-separated target list** — `shiv 10.0.0.1,10.0.0.2,example.com -p 80`. The help
  text documents this explicitly: *"`<IP>` can be a single IP, comma-separated IPs, CIDR
  notation ..., or any combination."*

- **CIDR expansion** — `10.0.0.0/24` is expanded to every host address in the block by
  `process_ip_string()` before scanning begins (each expands into the target vector, not
  scanned lazily).

- **Target-list file with domain resolution** — `-iL <ips.txt>` (`config.ip_file`) reads
  one target per line via `read_ips_from_file()`; each line is passed back through the
  same normalization/resolution path used for CLI targets, so hostnames inside the file
  are resolved the same as a hostname given directly on the command line.

```
shiv 192.168.1.1 -p 80
shiv 192.168.1.1,192.168.1.5,example.com -p 1-100
shiv 10.0.0.0/24 -p 1-1000
shiv -iL targets.txt -p 22,80,443
```

---

## 3. DNS resolution

- **System resolver** — the default path. `resolve_domain_to_ip()` falls through to the
  OS resolver when no custom servers are configured (`custom_dns_configured()` returns
  false).

- **Custom resolvers** — `--dns-servers <server,server,...>`: 1–10 comma-separated
  IPv4/IPv6 resolver addresses, validated with `get_ip_version()` at parse time and
  stored in the global `g_dns_servers` vector. When set, both forward resolution and PTR
  lookups route through `resolve_domain_to_ip`/`resolve_ptr_via_custom_dns` instead of
  the system resolver.

- **DNS-over-TLS** — `--dns-servers-tls <server,server,...>` (same 1–10 count/validation
  rules, stored in `g_dns_tls_servers`). Queries are sent to port **853** with
  certificate verification (`resolve_ptr_via_custom_dns_tls`, `sa->sin_port =
  htons(853)` in the TLS-DNS connection setup). `resolve_ptr_via_configured_dns()`
  prefers `g_dns_tls_servers` over `g_dns_servers` when both are set.

---

## 4. Reverse DNS (PTR) lookup with cache

Reverse lookups run through `resolve_ip_to_domain()` and `resolve_ptr_via_configured_dns()`
(`control.cpp`), with an in-memory PTR cache checked first:

```cpp
if (ptr_cache_lookup(ip, cached)) return cached;
bool ok = resolve_ptr_via_configured_dns(ip, domain);
ptr_cache_store(ip, ok ? domain : "");
```

A miss is cached too (empty string), so repeated PTR misses for the same host during a
scan don't repeat the DNS round-trip. Resolution itself honors whichever resolver tier is
active: custom DNS-over-TLS servers first, then plain custom DNS servers, then the system
resolver. Used both for target-hostname annotation in output and by traceroute's per-hop
reverse-DNS.

---

## 5. Public database enrichment

Implemented in `public_db.cpp`/`public_db.hpp`, both gated behind `libcurl` + `nlohmann::json`.

- **Shodan InternetDB** — `--enum` sets `config.use_shodan_enum`.
  `fetch_shodan_info(ip)` queries Shodan's free InternetDB endpoint per target and
  `display_shodan_info()` renders the JSON (open ports, hostnames, vulns, tags) to the
  terminal. Can be combined with an active scan or run standalone.

- **SecurityTrails subdomain enumeration** — `--trail <api-key>` sets
  `config.use_trial_api`, `config.trial_api_key`, and `config.expect_domain_for_trial =
  true` (the target is expected to be a domain, not a bare IP).
  `fetch_subdomains_from_api()` / `fetch_subdomains_from_api_no_jq()` pull the subdomain
  list for the domain and feed the results back into the target list. ``` shiv abc.com
  --trail <api-key>            # subdomain enumeration only shiv abc.com -sS -Pn --trail
  <api-key>     # enumerate, then scan every subdomain ```

---

## 6. Service / version detection

The largest single subsystem (`control.cpp`, ~5,300 lines), enabled with `-sV`. Every flag
below is a no-op unless `-sV` is also given.

### 6.1 Core probing

| Flag | Behavior |
|---|---|
| `-sV` | Enable service/version detection on open ports |
| `--sv-timeout <sec>` | Read timeout once connected (default: 3) |
| `--udp` | **UDP probing**: probe UDP instead of TCP |
| `--force-raw` | **Banner-grab-only mode**: skip HTTP/TLS probes entirely |
| `--force-http` | **Forced HTTP probing**: force a plaintext HTTP GET regardless of port |
| `--force-https` | **Forced HTTPS probing**: force a TLS+HTTP GET regardless of port |

### 6.2 TCP probing

Default path: a `capture_tcp()` connect-and-read banner grab (`connect_with_timeout()` +
`set_io_timeouts()`), used when the port doesn't look like TLS/HTTP and `--force-*` isn't
set. `MethodDecision decide_method(port, probe_file_info, force_udp)` chooses TCP vs UDP
vs a protocol-specific capture routine (there's also a dedicated `capture_mqtt()` path).

### 6.3 TLS verification, custom CA, mutual TLS, SNI override

- `--tls-verify` — enforce certificate validation (off by default;
  `capture_ssl_permissive()` is used otherwise so scanning self-signed/misconfigured
  hosts still yields a fingerprint).
- `--tls-ca <file>` / `--tls-ca-path <dir>` — PEM bundle or hashed CA directory for verification.
- `--tls-cert <file>` / `--tls-key <file>` — client certificate/key for mutual TLS.
- `--tls-sni <name>` — override the SNI hostname sent in the ClientHello.
- `--host <value>` — **HTTP Host-header override**, independent of SNI.

### 6.4 TLS certificate extraction

`extract_tls_cert_info()` pulls subject/issuer (`x509_name_to_str`), validity window
(`asn1_time_to_str`), Subject Alternative Names (`extract_sans`), and serial/fingerprint
(`hex_encode`) out of the peer certificate via OpenSSL's `X509`/`ASN1_TIME` APIs.

### 6.5 HTTP response parsing

`control.cpp` parses raw HTTP responses without a full HTTP client:
- Status line and status code (`extract_status_line`, `extract_status_code`)
- Header lookup by name (`extract_header`)
- Page `<title>` extraction (`extract_title`)
- Redirect chains (`is_redirect`, `extract_location`, `follow_redirects_fp`, including SPA
  client-side redirect detection via `extract_spa_locations`/`has_spa_redirect`)
- Body decompression (`decompress_body`) so gzip/deflate-encoded bodies are still
  fingerprintable
- Asset/manifest link discovery (`extract_asset_paths`, `scan_link_rel_manifest`) and
  interesting-path heuristics (`path_looks_interesting`, `basename_looks_interesting`) used
  to pull a second asset for deeper fingerprinting

### 6.6 Signature matching (two-stage)

1. **Base nmap-style probe/response signature matching**: the `AllProbes`/`probe.cpp`
   database stores probe strings and regex-style match rules (nmap-services-probes
   style), matched against the raw banner/response.
2. **Dynamic platform signature matching (second-stage classification)**: after the base
   match, `platform_signatures()` / `PlatformSignatureSet` runs a secondary pass over the
   assembled `HttpFingerprint` (headers, title, body signals, cookies, asset paths) to
   classify the underlying platform/framework beyond what the raw banner alone reveals.
   `make_http_fingerprint()` builds this struct and `merge_http_fingerprints()` combines
   signals gathered from the base page and any followed asset/redirect.

`--verbose` prints the intermediate version-detection diagnostics (which probes were tried,
what matched) rather than just the final result line.

---

## 7. IPv6 dual-stack packet support

The packet-build and send/receive paths are dual-stack throughout rather than IPv6 being
bolted on:
- `PacketTask` carries **both** `sockaddr_in dest` and `sockaddr_in6 dest6`, selected by
  an `is_ipv6` flag, with matching constructors for each address family.
- `send_tcp_packets()` accepts a second, optional IPv6 socket/source-address pair
  (`int sock6 = -1, const uint8_t* src_ip6 = nullptr`) alongside the IPv4 socket, so a
  single batch-send call can carry a mix of v4 and v6 targets.
- `pseudo_hdr` (IPv4) and `pseudo_hdr6` (IPv6, RFC 2460 §9.1 layout) are distinct structs
  used for TCP checksum computation over each address family's pseudo-header.
- `SlotMeta` / `SlotMeta6` mirror each other for the io_uring receive path (`sockaddr_in`
  vs `sockaddr_in6`, matching `iovec`/`msghdr`/cmsg buffers), and `IPv6Key`/`IPv6KeyHash`
  give the receive-side demux table a raw 16-byte-address key type for IPv6 flows.
- Host discovery, ARP resolution, traceroute (`run_traceroute` / `run_traceroute6`), and
  `-sn`/`-sn6` all have explicit IPv6 counterparts rather than a shared code path that
  assumes v4.

---

## 8. IPv6 extension-header manipulation

IPv6-only header controls, all parsed through dedicated functions in `parser.cpp` into a
shared `Ipv6ExtHeaderOptions` struct (`scan.hpp`). Constants are defined against RFC 8200
§5.2 and the IANA option-type registry.

| Flag | Header | Values |
|---|---|---|
| `--hop <opt>[:<val>]` | **Hop-by-Hop Options** | `alert:0\|1`, `jumbo:N`, `pad:N`, `unknown:N` |
| `--dest <opt>[:<val>]` | **Destination Options** | `home[:<addr>]`, `tunnel:N`, `pad:N`, `malformed`, `unknown:N` |
| `--route <spec>` | **Routing header** | `0:N` (Type0, N segments, deprecated per RFC 5095), `2` (Type2/MIPv6), `srh:N` (Segment Routing, RFC 8754), or a bare N for an intentionally invalid type |
| `--ah <mode>` | **Authentication Header** | `yes`, `badspi`, `noicv`, `badlen`, `seq0` |
| `--esp <mode>` | **ESP header** | `yes`, `badpad`, `badspi`, `noiv`, `bad` |
| `--flow <value>` | **Flow Label manipulation** | `0`–`1048575` (20-bit field), `rand`, or `inc` (increment per packet) |
| `--chain <opt>[:<val>]` | **Extension-header chain ordering/duplication** | `rand`, `reverse`, `custom:AH,ESP,HBH`, `dup:hop\|dest\|route\|ah[:N]`, `unknown:N` |
| `--stop <position>[:<val>]` | **Early chain termination** | `first`, `hop`, `dest[:N]`, `route`, `all`: inserts Next-Header = 59 ("No Next Header", RFC 8200 §5.7) at the given position |

Implementation limits enforced at parse time: segment count capped at
`IP6_ROUTE_SEG_MAX = 16`, chain duplication capped at `IP6_CHAIN_DUP_MAX = 8`, Hop-by-Hop
and Destination padding capped at 256 bytes each, and every constructed extension header
is bounded by `IP6_EXT_HDR_CAP = 320` bytes per header.

---

## 9. TCP scan-type / flag-combination engine

Every scan type maps to a `ScanType` enum value and a `{name, flags, expects_rst,
analyzes_window}` entry in `PacketTask::ScanInfo::get_scan_map()` (`scan.hpp`), which
drives both packet construction and response classification.

### 9.1 Standard scan types

| Flag | Scan | TCP flags set |
|---|---|---|
| `-sS` | SYN (default) | `SYN` |
| `-sF` | FIN | `FIN` |
| `-sA` | ACK | `ACK` |
| `-sN` | NULL | *(none)* |
| `-sX` | XMAS | `FIN, PSH, URG` |
| `-sW` | WINDOW | `ACK` (classified by returned window size, `analyzes_window = true`) |
| `-sM` | MAIMON | `FIN, ACK` |

### 9.2 Additional flag-based scan types

| Flag | Scan | TCP flags set |
|---|---|---|
| `-sCW` | CWR | `CWR` |
| `-sE` | ECE | `ECE` |
| `-sUG` | URG | `URG` |
| `-sPH` | PSH | `PSH` |

### 9.3 Custom named scan combinations

Non-standard flag combinations exposed as first-class named scans (mythological naming):

| Flag | Scan | TCP flags set |
|---|---|---|
| `-sH` | HANUMAN | `CWR, PSH, URG` |
| `-sK` | KAKABHUSUNDI | `ECE, SYN, CWR` |
| `-sG` | GANESH | `SYN, ECE` |
| `-sR` | RAM | `SYN, CWR, PSH` |
| `-sD` | GARUD | `SYN, URG, CWR` |
| `-sJ` | JATAYU | `SYN, CWR` |

Each scan type additionally declares whether it "expects" a RST as the definitive signal
of a closed port (`expects_rst`): used by the port-state classifier in §18. All ten
non-SYN scan types (FIN, NULL, XMAS, MAIMON, CWR, ECE, URG, PSH, HANUMAN, KAKABHUSUNDI)
are collected in `get_rst_expecting_scans()`; GANESH/RAM/GARUD/JATAYU behave like SYN
variants for classification purposes.

---

## 10. TCP option manipulation

| Flag | Option | Default | Range/Notes |
|---|---|---|---|
| `--mss <value>` | **Maximum Segment Size** | 1460 | 0–66666 |
| `--ws <value>` | **Window Scale** | 7 | 0–500 (internally clamps to a `uint8_t` shift count) |
| `--sack <on\|off>` | **SACK permitted** | on | accepts `on/1/yes/true` or `off/0/no/false` |
| `--t <value>` | **Timestamp option (TSval) — manual override** | auto-generated per target | 0–100000000 |
| `--tsecr <value>` | **Timestamp echo-reply (TSecr)** | 0 | decimal or `0x`-prefixed hex |
| `--nops <count>` | **NOP padding** | 1 | 0–300 |
| `--inj-tfo-cookie <val>` | **TCP Fast Open cookie injection** | — | see below |
| `--tcp-ao [kid:rnext:maclen]` | **TCP Authentication Option** (kind 29) | `1:1:12` | optional `keyid:rnextkeyid:maclen`, e.g. `--tcp-ao 1:1:16` |
| `--tcp-mtcp` | **Multipath TCP capability** | off | adds an MP_CAPABLE option (kind 30) |
| `--win-size <value>` | TCP window size | 65535 | 0–100000 |
| `--seq-num <value>` | TCP sequence number | random | 0–4294967295 |

### 10.1 Automatic TSval generation (default, no `--t` given)

When `--t` is not supplied, TSval is not a fixed value — it is generated per
target and kept internally consistent for the life of that target's scan:

- **`shared_tsval_offset`** — one random 32-bit offset (`rng()`) is drawn once
  per target (`scan.cpp`, alongside `shared_rtt_tracker`) and reused across
  every port, every batch, and every retry against that target. This offset
  has no relationship to the machine's real boot time / uptime, so it cannot
  be used to fingerprint or de-anonymize the scanning host.
- **Real-time increment** — `generate_tcp_tsval()` adds real elapsed
  milliseconds (`steady_clock`) on top of that offset, so the TSval advances
  at a genuine ~1000 Hz rate matching real OS TCP stacks — packets sent
  36ms apart carry TSvals ~36 ticks apart, not unrelated random values.
- Net effect: outgoing TSvals to a given target are indistinguishable from a
  single real host's clock, while never revealing the actual system uptime.

Passing `--t <value>` bypasses this entirely and freezes the wire TSval to
the literal value supplied for every packet — useful for deliberate
non-standard/evasion testing, but not representative of real OS behavior
(a real stack's TSval always advances; a manually fixed `--t` will not).

**TFO cookie injection** (`--inj-tfo-cookie`) supports three explicit sub-forms plus
legacy auto-detection:

- `len:N` — random cookie of N bytes; N is auto-corrected to odd (even lengths are
  incremented by 1) and floored at 5 bytes: the help text notes an *even* length is
  useful as a deliberate TCP-stack-confusion test case.

- `str:S` — literal string cookie `S`.

- `hex:H` — hex-encoded cookie `0xH`.
- Bare numeric/hex/string values are auto-classified for backward compatibility (a
  `0x`-prefixed value is treated as legacy hex; a small plain integer becomes a random
  length; anything else is a literal string).

`estimate_packet_wire_bytes()` (`scan.hpp`) accounts for every one of these options when
computing the real on-wire packet size (word-aligned, capped at 40 bytes of TCP options),
which feeds `--packet-length`'s truncation/padding logic (§12).

---

## 11. IP header field control

| Flag | Field | Default | Notes |
|---|---|---|---|
| `--ttl <value>` | **TTL** | 64 | 0–259 accepted at parse time (values above 255 are rejected further down the pipeline as invalid on the wire, but the parser's ceiling is 259) |
| `--dscp <value\|name>` | **DSCP/TOS field (DSCP half)** | BE (0) | accepts numeric (`0`–`63`) or named classes: `BE`, `CS1`–`CS7`, `AF11`–`AF43`, `EF`, `VA` |
| `--ip-tos <hex>` | **Raw IP TOS byte (DSCP+ECN combined)** | — | full byte, e.g. `0xB8` = EF+Non-ECT, `0x88` = AF41+Non-ECT; ECN sub-field: `00`=Non-ECT, `01`=ECT(1), `10`=ECT(0), `11`=CE |
| `--ip-id <mode>` | **IP-ID generation strategy** | `random` | `random`, `sequential`, `zero`, `constant` (pair with `--ip-id <hex\|dec>` value), `iprofile` (per-destination-IP derived), `time` (µs-timestamp-derived) |
| `--ip-rsa` | **IP Router Alert option** | off | RFC 2113 |
| `--ip-security <0xNN>` | **IP Security Option (IPSO)** | `0x01` | RFC 1108 |
| `--ip-flags <hex>` | IP fragment-flag control | `0x4000` | `0x4000`=DF, `0x2000`=MF, `0x0000`=neither (help text notes this is a "fake claim": it sets the flags field independent of actual fragmentation behavior) |

`IpIdMode` is a first-class enum (`RANDOM`, `SEQUENTIAL`, `ZERO`, `FIXED`, `IPROFILE`,
`TIME`) consumed directly by the packet builder: `iprofile` mode derives a distinct,
stable ID sequence per destination IP (useful for consistent OS-fingerprinting-style
probing), `time` mode derives the ID from microsecond timestamp bits.

---

## 12. Custom payload & packet-size control

- **Custom payload injection** — `--data <string>` sets `config.custom_data` /
  `config.use_custom_data = true`; the string, hex, or number supplied is sent verbatim
  as TCP payload.

- **Random payload generation** — `--data-length <size>` (0–1000 bytes) generates that
  many random payload bytes (`config.generate_random_data = true`); mutually exclusive
  with `--data`.

- **On-wire packet-length pinning** — `--packet-length <N>` (40–65535 bytes) via `PacketLengthConfig`/`parse_packet_length()`. Behavior:
  - `N` > natural size → pads with null bytes as TCP payload (an honest, larger length).
  - `N` < natural size → truncates from the tail (payload first, then TCP options); the
    TCP data-offset field is recalculated automatically so the packet stays well-formed.
  - `N` == natural size → no-op.
  - Floor is 40 bytes (bare IP+TCP header, no options/payload): the docs are explicit
    that Linux always rewrites the IP header's Total Length field to match the real
    packet on `IP_HDRINCL` sockets, so there is **no** "fake length" mode; only the
    actual wire size can change.

---

## 13. Checksum manipulation

- **Full invalid checksum** — `--badsum` (bare, auto-generates an invalid value) or
  `--badsum <hex>` (e.g. `--badsum 0xffff`) forces a deliberately wrong TCP checksum.

- **Partial/varied corruption strategies** — `--prsum <strategy>` selects one of a large
  set of partial-corruption modes rather than a single flip: `lower`, `upper`,
  `bitflip`, `middle`, `swap`, `incremental`, `pattern`, `rfc1141`, `seq-tied`,
  `port-tied`, `carry-break`, `valid-ish`, `null`, `msb`, `lsb3`, `goodbye`,
  `timestamp-lie`, `ones-complement`, `walking-bit`, `entropy`: each corrupts the
  checksum in a distinct, reproducible way (e.g. `seq-tied`/`port-tied` derive the
  corrupted value from the packet's own sequence number or port so it's deterministic
  per-probe, `ones-complement` and `carry-break` specifically target checksum-algorithm
  edge cases).

---

## 14. IP fragmentation & reassembly-evasion

- **IP fragmentation** — `-f <size>` enables fragmentation (`config.use_fragmentation`)
  with a fragment size in the range 8–65528 bytes, **must be a multiple of 8** per RFC
  791.

- **Out-of-order fragments** — `--frag ofo` sends fragments in a shuffled, non-sequential order.

- **Zero-offset-last fragment** — `--frag zof` sends the zero-offset (first) fragment last in the stream, after later-offset fragments.

- **Overlapping fragments** — `--frag lap` sends fragments whose byte ranges overlap, testing target reassembly-conflict handling.

- **MTU constraint** — `--mtu <value>` (valid range 22–65535) caps fragment size to a simulated path MTU.

`--frag` requires one of `ofo`/`lap`/`zof`; an empty/omitted argument is rejected with a
usage error listing the three options.

---

## 15. Custom Ethernet/VLAN framing

All controlled by `EthArpOptions` (`scan.hpp`), applied to the raw Ethernet frame Shiv
constructs for ARP resolution and (where applicable) the outbound packet:

| Flag | Feature | Default |
|---|---|---|
| `--src-mac <mac>` | **Source MAC spoofing** | interface's real MAC |
| `--dst-mac <mac>` | **Destination MAC override**: skips ARP entirely and uses this MAC | ARP-resolved |
| `--ether-type <val>` | **Custom EtherType** for the ARP frame (hex or decimal) | `0x0806` (ARP) |
| `--vlan <id>` | **Single 802.1Q VLAN tagging** | none; id range 1–4094 |
| `--vlan-stack <id1,id2>` | **Double-tagged QinQ** | none |
| `--ether-dst-multicast <type>` | **Multicast destination framing** | none; `type` ∈ `{ipv4-all, stp, lldp, all-nodes}` mapping to `01:00:5e:00:00:01`, `01:80:c2:00:00:00`, `01:80:c2:00:00:0e`, `33:33:00:00:00:01` respectively |
| `--ether-padding <size\|random>` | **Ethernet frame padding** | 0; `random` pads with a randomized-content, fixed 16-byte default length |

MAC addresses are validated with `parse_mac()` and expected in `aa:bb:cc:dd:ee:ff` format;
malformed values are rejected at startup rather than silently ignored.

---

## 16. Per-attempt source-port control

Two independent mechanisms, both indexed by *attempt number* (0 = initial send, 1–5 =
retries 1 through 5), backed by `SportRangeConfig`/`GsportConfig` (`scan.hpp`) and parsed
by `parse_gsport_config()`/`parse_sport_range_config()` (`parser.cpp`):

- **Fixed source port per retry attempt** — `-g <port>` or `-g N:<port>[,N:<port>...]`.
  A bare `<port>` sets the fixed source port for the *initial* send only (default 443);
  `N:<port>` fixes a single numbered attempt. Example: `-g
  0:443,1:22,2:8080,3:53,4:21,5:110`.

- **Source-port range per retry attempt** — `--sport-range <min>-<max>` or
  `--sport-range N:<min>-<max>[,N:<min>-<max>...]`. A bare range applies to all six send
  attempts; `N:<min>-<max>` overrides just attempt N, and any attempt not covered keeps
  its default web-port fallback (`RETRY_WEB_SPORTS = {–, 80, 8080, 8000, 8443, 9443}`
  for attempts 1–5). An explicit `--sport-range` entry for a given attempt overrides
  that attempt's fixed default.

`fast_uniform_port()` (`scan.hpp`) does the actual uniform-random port selection within a
configured range using a bias-corrected 64-bit-multiply rejection sampling technique
(Lemire's method) rather than modulo, avoiding low-order bias.

---

## 17. Host discovery

| Flag | Mode |
|---|---|
| `-sn` | **ICMP echo discovery**: discover alive hosts (IPv4) without a port scan |
| `-sn6` | **ICMPv6 echo discovery**: IPv6 equivalent |
| `-Pn` | **Skip-discovery mode**: skip the target ping probe entirely and scan every listed target unconditionally |

`perform_sn_discovery()` (`handler.cpp`) drives host discovery and also populates a MAC
cache (`std::unordered_map<uint32_t, std::string> mac_cache_out`) as a side effect on the
local subnet, feeding both **ARP-based discovery** (on-link IPv4 targets, via
`arp_handler.cpp`'s `send_arp_request`/`receive_arp_reply`) and **NDP-based discovery**
(on-link IPv6 targets, via ICMPv6 neighbor solicitation). Off-link targets fall back to
ICMP/ICMPv6 echo. Typical combinations from the help text:
```
shiv -sn 192.168.1.0/24                 # discover alive hosts only
shiv -sn -sS -Pn 192.168.1.0/24         # discover, then scan only what responded
```

---

## 18. Port-state classification & response processing

Every port's outcome is tracked in a `PortState` struct (`scan.hpp`) through its full
attempt lifecycle (`retry_count`, `used_src_ports[6]`, `rtt_measured`, `ewma_rtt`,
`final_state_determined`) and reported via `PortReportedState { None, Open, Closed,
Filtered }`.

- **Open/closed/filtered/unfiltered/confused classification** — driven by each
  `ScanType`'s `expects_rst`/`analyzes_window` flags (§9): a RST reply means *closed*
  for RST-expecting scan types but is the *positive* open/closed discriminator for
  SYN-style scans; no reply after full retry exhaustion means *filtered*; a returned
  window size of zero vs. nonzero is the open/closed signal specifically for WINDOW
  scans (`analyzes_window = true`). "Unfiltered"/"confused" outcomes arise from
  ACK-scan-style probes where a RST indicates unfiltered but no clear open/closed
  distinction is possible.

- **ICMP admin-prohibited reason detection** — `IcmpFilterReason` enumerates the
  specific ICMP type/code pairs that explain a filtered result: `NetAdminProhibited`
  (type 3 code 9), `HostAdminProhibited` (type 3 code 10), `CommAdminProhibited` (type 3
  code 13, iptables REJECT), plus scan-aborting fatal codes (`ProtoUnreachable`,
  `SrcRouteFailed`, `NetUnknown`, `HostUnknown`, `SrcHostIsolated`, `HostPrecViolation`,
  `NoRoute`) and non-fatal warnings (`FragNeeded`, `TtlExpired`,
  `FragReassemblyTimeout`, `BadSpi`). `RecPross::icmp_filter_reasons` maps each affected
  port to its specific reason, and `icmp_warnings` accumulates the non-fatal ones for an
  end-of-scan summary.

The receive-side demux itself is validated against four independent checks per incoming
packet: right port, right source port, right ACK/seq token, not a stale RST: each
individually counted in `DemuxDebugCounters` (see §23 for how to observe this live).

---

## 19. Network-namespace isolation

Implemented in `netns_split.cpp`/`netns_split.hpp`, activated with `--split`.

- **Namespace + macvlan device creation** — `--split` runs the entire scan inside an
  isolated network namespace bridged off a physical interface via a macvlan device
  (default device name `shivmv0`, `SplitNsConfig::veth_name`). Requires at least one of
  `--split-ip`/`--split-ip6` (with matching gateway); both may be set for dual-stack. |
  Flag | Purpose | |---|---| | `--split-ip <ip/prefix>` | IPv4 address for the namespace
  | | `--split-gw <ip>` | IPv4 gateway for the namespace | | `--split-ip6 <ip/prefix>` |
  IPv6 address for the namespace | | `--split-gw6 <ip>` | IPv6 gateway for the namespace
  | | `--split-mac <mac>` | MAC address for the namespace's macvlan device | |
  `--split-iface <iface>` | physical interface to bridge off (default: `--interface` or
  auto-detect) |

- **Automated outbound-RST blocking** — `block_outbound_rst()`/`unblock_outbound_rst()`
  install and tear down a firewall rule suppressing the kernel's own automatic RSTs for
  raw-socket traffic inside the namespace (otherwise the real TCP stack would kill
  connections Shiv is deliberately half-opening). Managed automatically via
  `RstBlockGuard`, a RAII scope guard that blocks on construction and unblocks on
  destruction (including on early return or exception).

- **Persisted split-namespace configuration loading** — `load_split_conf()` reads a
  standing configuration from `/usr/share/shiv/shiv_split.conf`
  (`kDefaultSplitConfPath`, `SplitFileConf` struct) so a namespace identity
  (MAC/IPv4/IPv6/gateways) can be defined once and reused across invocations without
  re-specifying every `--split-*` flag; CLI `--split-mac` etc. still override the file's
  values when both are present.

---

## 20. State-machine scan (full 4-way handshake)

`-G` performs a genuine **4-way handshake** state-machine scan (`config.graceful_scan =
true`, disables `fast_scan`) rather than a raw-flag half-open probe: SYN → SYN/ACK →
ACK → (application-appropriate) FIN/ACK teardown, executed **inside the split
namespace** so the kernel's own TCP stack doesn't interfere with or duplicate Shiv's
handshake tracking (the outbound-RST-blocking guard from §19 applies here). This gives
definitive open/closed answers (a true completed connection, not an inference from a
single packet exchange) at the cost of being noisier and slower than a SYN scan.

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
| `wsn` (help text also shows `ttl`) | **WSN/TTL anomaly tracing**: window-size-negotiation and TTL anomaly detection output |
| `demux` | **Receive-side demux decision tracing**: `print_demux_debug()`: live matched/dropped/reply decisions, *why* a reply was rejected, plus a per-batch summary (backed by `DemuxDebugEntry`/`DemuxDebugCounters`, §18) |
| `strack` | **State-transition tracing**: `print_strack_debug()`: shows which retry attempt resolved each port (a port marked filtered on the initial SYN may still resolve on a later retry), backed by `StrackEntry`/`StrackCounters` |

Invalid tokens are rejected at parse time with the full valid-token list echoed back.

---

## 24. io_uring ring management

Registered/fixed-file `io_uring` rings (`liburing`) drive both send and receive paths,
configured through `GlobalSendCtx`/`GlobalRecvCtx` (`scan.hpp`).

- **Global registered/fixed-fd send & recv rings** — `SEND_SOCK_FIXED_IDX = 0` /
  `SEND6_SOCK_FIXED_IDX = 1` register the send sockets as fixed files so submissions
  skip per-call fd lookup overhead.

- **Configurable ring depth** — `--send-uring <depth>` / `--rcv-uring <depth>`, each
  restricted to a fixed allowed set: `{2, 4, 6, 8, 16, 32, 64, 128, 256, 512, 1024,
  2048, 4096}` (`validate_uring_depth()`); default send depth is auto (1024), receive
  depth is fully auto/dynamic.

- **SQPOLL kernel-thread submission with poller-thread sharing** — `--sqpoll`
  force-enables SQPOLL mode (a dedicated kernel thread polls the submission queue,
  cutting `io_uring_enter` syscall volume); the poller thread is shared across the ring
  set rather than one per ring.

- **Automatic SQPOLL threshold activation** — SQPOLL auto-enables when adaptive pacing
  sees more than `--sqpoll-threshold` total probes (default 300000, `hosts × ports`), or
  : when pacing is fixed/non-dynamic instead of adaptive: when an estimated-duration
  check (`estimate_scan_duration_ms()`) predicts a scan ≥ 8 seconds.

- **Fallback send path if io_uring is unavailable** — the send path degrades to a
  synchronous/blocking socket path when `io_uring` setup fails (older kernels,
  restricted container seccomp profiles, etc.), rather than hard-failing the scan.

---

## 25. BPF packet filtering

`GlobalRecvCtx` setup attaches a classic (cBPF) filter via `setsockopt(..., SOL_SOCKET,
SO_ATTACH_FILTER, ...)` so **kernel-level pre-filtering** happens before a packet is even
copied to userspace: the raw receive socket only wakes Shiv's io_uring receive path for
packets that could plausibly be a scan reply. The compiled filter (seen in `scan.cpp`)
extracts the IP header length, reads the TCP flags byte at the computed offset, and passes
packets whose flags match SYN+ACK or carry RST/FIN, dropping everything else in-kernel:

```
BPF_LD  | BPF_B | BPF_ABS  → A = pkt[0]                  ; load first IP byte
BPF_ALU | BPF_AND | BPF_K  → A &= 0x0f                    ; isolate IHL (words)
BPF_ALU | BPF_LSH | BPF_K  → A <<= 2                       ; IHL → bytes
BPF_MISC| BPF_TAX          → X = A                         ; X = IP header length
BPF_LD  | BPF_B | BPF_IND  → A = pkt[X+13]                 ; load TCP flags byte
BPF_JMP | BPF_JEQ | BPF_K  → == 0x12 (SYN+ACK) → PASS
BPF_JMP | BPF_JSET | BPF_K → RST or FIN bit set → PASS
BPF_RET | BPF_K            → otherwise, DROP
```

A second, stricter filter variant (SYN+ACK exact match only) is also present for contexts
that need to exclude RST/FIN traffic from the fast path.

---

## 26. RTT measurement & adaptive retry/timeout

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

## 27. Rate limiting (pacing)

`RateConfig`/`RateLimiterState` (`scan.hpp`), parsed by `parse_rate_config()`.

- **Fixed packet rate** — `--rate TIME:MIN-MAX`, e.g. `--rate 500ms:300-500` (send 300–500 packets per 500ms window). `TIME` units: `ms`, `s`, `m`.

- **Randomized rate range** — the `MIN-MAX` component of `--rate` itself randomizes the per-window packet count.

- **Adaptive/dynamic rate bounds** — when `--rate` is *not* explicitly set, Shiv runs in its default adaptive mode, tunable via:
  - `--rate-dyn-window <dur>` (default 200ms): adaptive window size.
  - `--rate-dyn-min <n>` (default 20): floor packets/window under heavy congestion.
  - `--rate-dyn-max <n>` (default 150): ceiling packets/window when healthy.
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

`signal_handler()` / `emergency_cleanup()` (`handler.cpp`, declared in `scan.hpp`/
`handler.hpp`):

- **Graceful interrupt handling** — `SIGINT`/`SIGTERM` are caught and routed through the
  same handler, setting `terminate_flag` so in-flight worker threads and the
  send/receive loops can notice and wind down cleanly instead of being killed
  mid-packet.

- **Fatal-signal emergency cleanup** — `SIGSEGV`, `SIGABRT`, `SIGFPE`, `SIGBUS` are also
  registered (with human-readable names mapped in a lookup table in `main.cpp`, e.g.
  `{SIGINT, "SIGINT"}, {SIGSEGV, "SIGSEGV"}, ...`), routing to `emergency_cleanup()`
  before the process dies, rather than leaving raw sockets, io_uring rings, or a split
  namespace behind.

- **Namespace/RST-rule teardown on crash** — `emergency_cleanup()` walks the global
  resource lists (`global_raw_sockets`, `global_uring_rings`, `global_worker_threads`)
  and also unwinds `--split` state: including the `RstBlockGuard`'s outbound-RST-block
  rule: so a crash mid-scan doesn't leave the host's firewall/namespace state altered
  after the process is gone.
- Terminal state is restored too: `restore_terminal_echo()` resets terminal echo
  (`g_orig_termios`/`g_termios_saved`) if Shiv had disabled it for interactive output.

---

## 34. Route/interface introspection (Netlink)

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

## 35. Static ARP entry management

`arp_handler.cpp`/`arp_handler.hpp`:

- **Add static entry** — `set_static_arp_entry(ifname, ip_bytes, mac)` installs a static
  ARP table entry via `ioctl(SIOCSARP)`, used to make `--dst-mac`-style destination-MAC
  overrides stick at the kernel level rather than only at the packet-construction level.

- **Delete static entry** — `delete_static_arp_entry(ifname, ip_bytes)` removes the
  entry afterward, keeping the host's ARP table clean once the scan (or a `--split`
  namespace teardown) completes.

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
  Connected Cloud**, and **Tor Exit Node**. Range files are memory-mapped (`mmap` +
  line-by-line scan via `for_each_line()`) rather than read into a `std::string`,
  keeping load fast even for large provider range lists.

---

## 38. Output & result saving

- **Console output rendering** — `print_output()` / `capture_output()` (`scan.hpp`)
  route every category of scan output through a single `PrintOutputType` enum
  (`PORT_RESULT`, `SCAN_HEADER`, `SCAN_SUMMARY`, `HOST_HEADER`, `PORT_TABLE_HEADER`,
  `HOST_STATUS`, `MAC_ADDRESS`, `SCAN_TIMING`, `MULTI_IP_SEPARATOR`, `THREAD_SUMMARY`,
  `OVERALL_HEADER`, `DOWN_HOSTS_SUMMARY`, `OVERALL_COMPLETION`, `INTERRUPTION_MESSAGE`,
  `RTT_INFO`, `CPU_TIME`, and more) so console rendering and file/string capture share
  one formatting path: `capture_output()` returns the same content `print_output()`
  would print, letting the file-writer reuse it without duplicating format strings.

- **File output saving** — `-o <file>.txt` sets `config.output_file`;
  `save_scan_results()` (`handler.hpp`) writes the accumulated `std::vector<RecPross>`
  results (plus an optional raw captured log) to plain text.

- **Grepable target list output** — `--grep` prints a plain, copy-friendly target list
  at the end of the scan via `print_grepable_output()`, with an `ip_only` mode for a
  bare address list versus a fuller per-host line.

---

## 39. Port/service list parsing

`utils.cpp`:

- **Port list/range parsing** — `parse_ports(port_spec)` (used by both `-p` and
  `--exclude-ports`) accepts comma-separated singles and `start-end` ranges in one spec
  string (e.g. `22,80,443,8000-8100`), validates each value/range against 1–65535,
  de-duplicates, and returns a sorted `std::vector<int>`. Malformed tokens are reported
  individually (out-of-range start/end, inverted range, non-numeric) without aborting
  the rest of the spec.

- **Port file parsing** — `read_ports_from_file(filename)` reads a plain-text file of
  ports (one-per-line style), mmap-backed like the provider range-file loader, as an
  alternative to specifying `-p` inline.

- **Service name/port/protocol mapping** — `read_services_from_file()` loads a
  port→service-name table from `/usr/share/shiv/services` (Shiv's own copy rather than a
  dependency on the system's `/etc/services`), returning an
  `std::unordered_map<uint16_t, std::string>`. Looked up per open port during result
  printing (`service_map.count(port) ? service_map.at(port) : "unknown"`) to annotate
  results with a service name even when `-sV` active fingerprinting isn't run.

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

## 41. DNS enumeration (--enum dns)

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
  (`scan.cpp:4383-4388`), then summed across every batch of a multi-batch scan the same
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
