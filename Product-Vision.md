<!--
SPDX-FileCopyrightText: 2026 Chris Sutton
SPDX-License-Identifier: CC-BY-SA-4.0
-->
# Product vision

**Status note (2026-12-16 local / 2026-12-17 UTC):** RECLAIM-12 is maintainer-qualified; see [Project Status](Project-Status#current-checkpoint-after-reclaim-12). Earlier candidate descriptions, test counts and planned increments below are historical development records, not current availability or outstanding acceptance gates. Current portable policy and threat model take precedence.

A lightweight, understandable defensive network monitoring application for authorized home and small-business networks. The user approves a LAN, sees real devices, selects them for useful information, and sees real traffic and security findings as those capabilities are added. Network discovery and visualization are distinct from passive traffic visibility. An ordinary switched network does not expose all device-to-device traffic to a single workstation.

The primary hardware target is Raspberry Pi 3B+ (1 GiB RAM, ARM64); Pi 4/5 scale the workload. Develop on Ubuntu AMD64; build Linux portable distributions against Debian 12 on AMD64/AArch64, then qualify Windows and macOS on both architectures. Use a small modular desktop process, C++23, Qt 6 and CMake/Ninja. Prefer lightweight widgets and bounded asynchronous operations. Use libpcap-compatible capture for observed traffic; use a lightweight SQLite inventory and packet metadata index, with optional raw PCAP recording. No mandatory manager, enrolled agents, cloud service or complex evidence pipeline. Optional distributed operation is a future design decision, not a prerequisite.

Defensive LAN discovery is in scope. Exploit execution, credential attacks, Metasploit integration and offensive payloads are not. The network map is inspired by graphical device visualization, not exploitation workflows.

---

[Home](Home) · [Project Status](Project-Status) · [Architecture and Hardware](Architecture-and-Hardware) · [User Guide](User-Guide) · [Product Vision](Product-Vision) · [Contributing](Contributing) · [Security](Security) · [Development](Development) · [Offline Demonstration](Offline-Demonstration)

## Self-contained inline monitoring appliance (maintainer-directed target)

The primary Linux/Pi deployment uses an administrator-provisioned transparent Layer 2 bridge on the LAN side of the existing gateway. It requires two wired interfaces (the Pi 3B+ onboard Ethernet plus a USB Ethernet adapter), not a separate TAP appliance or managed-switch mirror. The existing gateway remains the router, DHCP/DNS server or forwarder, and NAT boundary. No endpoint agent, per-device DNS change, ARP spoofing, TLS interception or network redirection. The kernel forwards frames; KnetSentry remains a bounded passive observer with separate capture authorization. Ordinary host and dedicated external receiver modes remain supported alternatives, not mandatory purchases.

A one-port switched host cannot observe all third-party unicast traffic. Inline placement only covers traffic traversing the bridge; direct gateway Wi-Fi/internal switch clients or east-west traffic outside that path can bypass observation. An inline Pi is an availability dependency: closing the GUI should not stop kernel forwarding, but loss of Pi power or hardware can interrupt the link. Pi 3B+ Ethernet shares USB 2.0 and is specified up to 300 Mbps; no forwarding or lossless monitoring performance is asserted. References: https://docs.kernel.org/networking/bridge.html and https://www.raspberrypi.com/documentation/computers/sbcs.html.

Historical inline implementation checkpoint: read-only Linux sysfs topology checks recognize an existing bridge with exactly two active, forwarding Ethernet members, VLAN filtering off, no IPv4 or non-link-local IPv6 on either member, and the approved management IPv4 scope on the bridge master. Operator explicitly identifies the gateway-facing member; the application opens one bidirectional capture handle there, not on both members or the bridge master. This avoids the systematic duplicate observations of capturing the same forwarded frame on both links; it is not a general duplicate suppression guarantee. The peer and bridge identities, membership, forwarding and carrier are revalidated before capture and each poll. Changes terminate observation without automatic fallback or resume. No production bridge provisioning, route changes, packet forwarding code or NET_ADMIN privilege in the application. Kernel forwarding remains independent. Privileged isolated namespace qualification is opt-in; iproute2 supplies its own namespace-local sysfs view. The fixture verifies that view and the isolated TEST-NET-2 route before sending test traffic. Physical Pi and topology coverage are unverified. After the scoped IPv6 increment: VLAN/multi-subnet scope, dedicated worker/queues/backpressure, then opt-in Index Live Traffic with bounded batch indexing and live table updates, shared packet identity/reconciliation with completed-PCAP indexing, and default-off preservation of existing behavior. Follow with stateful flows, passive DNS/protocol metadata, expanded detection and correlation, persistent incident history, vulnerability correlation and target-hardware qualification.

The accepted inline baseline passed the isolated IPv4 bridge qualification. Subsequent accepted dual-stack monitoring extends observation, recording, indexing and defensive interpretation to supported scoped IPv6 unicast on the same authorized input. No separate TAP/mirror, endpoint agent or DNS change becomes mandatory. IPv6-only management, IPv6 map identity and link-local/multicast remain outside the current implementation. The VLAN/multi-subnet candidate adds explicitly authorized tagged and untagged prefix observation on one input; physical coverage is not yet established. The next planned milestones are dedicated worker/backpressure and opt-in live indexing.

Additional authorized VLAN and subnet scope: see the updated User Guide section on VLAN-aware and explicitly authorized multi-subnet monitoring. Next: dedicated capture worker and bounded queues, then opt-in live traffic indexing.

## Post-reboot reclamation phase

Continuous defensive monitoring implementation milestones 1–13 are complete on the accepted PR #335 baseline. Sustained physical qualification is deferred, not passed. The fixed RECLAIM-01–12 sequence has restored compatible original M0–M9 capabilities: normalized event foundations, audit/identity/log/rule/search, notification center, SOC Dashboard/Wallboard, communication relationships, investigative timeline, and workspace/accessibility closure. Preserve one Qt Widgets executable, local-first data, existing OS-provisioned Linux inline observation and agentless monitoring. Retired distributed manager/agent infrastructure is not a restoration obligation. The [portable policy](Architecture-and-Hardware#current-portable-policy) and [threat model](Security#current-threat-model) govern current behavior and distinguish actual CI from native/physical targets.


## RECLAIM-03: operational audit and evidence integrity

Dashboard → View operational journal and evidence integrity opens bounded local operational history, finalized PCAP SHA-256 baselines and catalog import receipts. Journal is on for persistent installations (4096 rows/30 days at append); no payload, DNS names or credentials. Explicit raw protection is limited to 128 files/512 MiB baseline sizes. Open/investigating incidents conservatively hold automatic raw deletion; index rows are not individually pinned. Reserve/fallback may pause recording. Verification is point-in-time, not authenticity or tamper-proof assurance. Read the [current operational audit contract](https://github.com/SpilledMilkFactory/KnetSentry/blob/main/docs/OPERATIONAL_AUDIT.md) for queue bounds, missed writes, recovery and privacy. RECLAIM-03 accepted (PR #338; workstation and AUDIT-01–03 passed; hosted runner-availability exception recorded). Physical SUSTAIN campaign remains deferred.


## RECLAIM-04: Scoped asset observations and relationships

The portable application adds a separate opt-in `asset_history.sqlite` with 4096 observations / 30 days, 200 rows per page and bounded batches. Discovery interface claims, authorized DHCP imports, saved software references and sampled capture flow edges retain their own exact acquisition scope and observed times. IPv6/tagged edges have no inferred MAC; routed endpoints are never attributed to a gateway MAC. Event-time queries exclude later claims and preserve expiry and conflict; one candidate is not verified identity. No automatic merging, product attribution or extra traffic. Consent defaults off at launch and requires separate existing operation approvals. No historical backfill. See repository `docs/ASSET_HISTORY.md` for policy, source limitations and resource budgets. Existing physical campaign remains deferred.


## RECLAIM-05 — Authorized local log ingestion

Dashboard → Import and review authorized local logs... provides explicit file selection and minimized preview for bounded RFC 3164/5424 subsets and endpoint security TSV v1. Separate retention approval; reported sender, time and outcomes are claims. Private `local_logs.sqlite` stores at most 4096 rows / 30 days by import time, with SHA-256 file and record provenance, no raw message or account details. No collector, listener, agent or added privileges. See [Authorized local log imports](Authorized-Local-Log-Imports) for exact formats, limits and privacy. RECLAIM-04 accepted (PR #339, 32/32 local and 7/7 CI); ASSET-03A remains deferred for an actual authorized DHCP export; ASSET-03B and remaining manual tests maintainer-confirmed. RECLAIM-05 accepted (PR #340; LOG-01–03 passed; hosted runner-availability exception recorded). Physical campaign unchanged.


## RECLAIM-06 — rule registry and policy

See [[Defensive-Rule-Registry-and-Policy]]. Versioned shared rule metadata, temporary bounded policy controls, separate retained endpoint outcome review and normalized evidence. RECLAIM-06 accepted (PR #341; workstation, RULEPOL-01–03 and all seven hosted checks passed). Native non-Linux desktop and physical qualification remain separate.


## Workspace and accessibility

See [Workspace and Accessibility](Workspace-and-Accessibility) for the qualified RECLAIM-12 presentation presets, panel visibility/reset, shared split controls, all eight timeline lanes and aggregate wallboard. Presentation settings persist independently of monitoring consent; no acquisition or retention starts from layout changes. See [Project Status](Project-Status#current-checkpoint-after-reclaim-12) for qualification evidence.
