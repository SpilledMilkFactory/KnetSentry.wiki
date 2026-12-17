<!--
SPDX-FileCopyrightText: 2026 Chris Sutton
SPDX-License-Identifier: CC-BY-SA-4.0
-->
# KnetSentry

**Status note (2026-12-16 local / 2026-12-17 UTC):** RECLAIM-12 is maintainer-qualified; see [Project Status](Project-Status#current-checkpoint-after-reclaim-12). Earlier candidate descriptions, test counts and planned increments below are historical development records, not current availability or outstanding acceptance gates. Current portable policy and threat model take precedence.

## Current development checkpoint

The portable continuous-monitoring implementation and all twelve reclamation increments have passed their agreed workstation qualification. RECLAIM-12 adds [Workspace and Accessibility](Workspace-and-Accessibility), completing the configurable presentation, accessible investigation controls and aggregate wallboard refinements. The final workstation acceptance passed 26/26 Release and 26/26 sanitizer CTests, all three manual GUI qualifications and all seven hosted jobs. See [Project Status](Project-Status#current-checkpoint-after-reclaim-12) for precise evidence, status and remaining limitations.

The agreed RECLAIM-01–12 implementation and workstation qualification sequence is complete. Public M10–M14 are the next development phase, subject to the legacy issue-body and active issue review described in [Project Status](Project-Status#public-milestone-re-entry). Sustained Pi and native desktop/capture qualification remain outstanding; this is not a release or complete hardware certification.

KnetSentry is a local-first desktop network discovery and defensive monitoring project for home and small-business LANs. The portable desktop focuses on a real device map, without a required daemon or installed endpoint agents.

## Build and run

Dependencies: CMake 3.25+, a C++23 compiler (GCC 12+ for the currently used language subset), Ninja and Qt 6.4+ Core, Network and Widgets, SQLite 3 development files, and libpcap development files for the default desktop build. On Debian 12, Raspberry Pi OS Bookworm (64-bit), or Ubuntu:

```bash
sudo apt install g++ cmake ninja-build qt6-base-dev qt6-qpa-plugins libpcap-dev libsqlite3-dev
cmake --preset release
cmake --build --preset release --parallel 2
ctest --preset release
./build/reboot-release/knetsentry
```

The desktop itself runs as an ordinary user. Select your actual private IPv4 LAN, click **Discover LAN**, and approve only a network you are authorized to assess. The map fills as TCP responses and, on Linux, completed local ARP cache entries are observed. Select nodes or list entries for details; drag nodes, pan the background, scroll with the mouse wheel, zoom with Ctrl+mouse wheel and use Fit map. Right-click blank map space and choose **Reset map layout and view** to restore the selected layout and default camera. **IP order** is the default six-column layout; **Gateway first** places the configured gateway above the remaining numerically ordered devices. After the first completed sweep, **Refresh LAN** retains the map. New addresses have yellow outlines; grey outlines indicate addresses not confirmed on a completed sweep, not proven offline. Stop revokes the in-memory approval; selecting another interface or exiting also stops discovery.

## Current scope

The desktop enumerates live interfaces, runs bounded asynchronous TCP checks on eleven common ports, and shows IPv4 addresses, hostname and MAC hints, observed port states and conventional port names. Optional hostname resolution uses the system resolver (which may send reverse queries outside the LAN), then direct and link-local multicast mDNS PTR and direct NetBIOS node-status queries for unnamed observed devices. Uncheck **Resolve hostnames** before approval to disable all of these. Remote MAC hints currently come from Linux ARP cache snapshots; other platforms still need native remote-neighbor integration. Cached entries may be stale. A response is not authenticated device identity. Unanswered hosts are unknown. Cards show role icons, hostname, MAC registrant or MAC address, observation status and open-port count. Linux reads the selected interface’s on-link default IPv4 gateway at the beginning of each approved sweep; a route-only card is not proof of reachability. Windows and macOS currently leave the gateway unknown. Other roles are explicitly labeled hostname/open-port hints; conflicting or insufficient hints remain unknown. The map does not invent traffic links or verified device types. The latest inventory is saved to the configured SQLite pool and restored as historical data, not live reachability.

For offline manufacturer hints on Debian, Ubuntu or Raspberry Pi OS, optionally install `ieee-data` (`sudo apt install ieee-data`). The app automatically reads `/usr/share/ieee-data/oui.txt` when present. Alternatively choose **Load manufacturer list…** in the upper Network controls below the interface action buttons and immediately left of DHCP, and select a local IEEE MA-L `oui.txt` file. No vendor API is used, and no registry is bundled. The MAC registrant is a hint, not necessarily the device manufacturer; locally administered/randomized or unrecognized prefixes remain unknown. IPv6 discovery is still planned. Local CVE, CPE and MITRE ATT&CK intelligence are available in the Intelligence page. Initial defensive findings are available from saved IPv4 and explicitly scoped IPv6 packet metadata.

Right-click a visual device card to access **Edit device alias…**, **Inspect services and CVEs…**, or **Show saved traffic**. Choose **Edit device alias…** to assign a persistent label when a valid scoped MAC association is available. Labels are local operator annotations, scoped to the interface MAC and IPv4 network/prefix plus the device MAC, and never replace automatic hostname evidence or role inference. **Inspect services and CVEs…** also offers separately approved link-local DNS-SD advertisement lookup for ten common service types, displaying only replies from the selected IPv4 address and bounded follow-up SRV/TXT endpoint and metadata claims for up to 16 discovered instances. Advertisements are claims, not verified services; advertised endpoints are never contacted automatically. The default IP-order map uses six columns. Additional greeting and HTTP Server parsing improves attribution without authentication or port-only software claims. See [device attribution](User-Guide#broader-device-and-software-attribution).

## Passive traffic capture

Choose the same private IPv4 LAN and click **Start traffic capture**, then approve the separate capture dialog. Capture does not start at launch. The Network page keeps its initial idle notice below the capture controls; detailed active/stopped/error reports wrap across the full width immediately above discovery progress, with the original report available on hover. You can discover devices with capture stopped or unavailable. Optional promiscuous mode is off by default; it does not overcome switched-network visibility limitations. Capture supports scoped Ethernet IPv4 and supported IPv6 unicast, including explicitly approved additional untagged subnets and visible single 802.1Q VLAN tags. Monitor-mode Wi-Fi and arbitrary link types are not supported. Observed local address pairs form temporary map links, including discovery-generated packets. Outside-subnet IP traffic contributes to in/out totals but does not create external cards. No data is sent by the capture engine. Optional raw PCAP recording is off by default. See [capture setup and limitations](User-Guide#passive-traffic-capture).

For a discovery-only desktop build use `cmake --preset release -DKNETSENTRY_CAPTURE=OFF` (and explicitly turn it back ON for capture). The core-only build has no Qt or pcap dependency. Capture requires OS-provisioned access: do not run the GUI as root or grant capabilities to a mutable build-tree executable. Linux development setup stages a reviewed executable in a private portable folder under the user’s home directory, not /opt or /usr/local. The direct-process privilege tradeoff and cleanup are documented in the user guide. macOS and Windows capture need native desktop qualification; Windows requires an appropriate independently installed Npcap runtime/SDK, with no bundled driver or library.


### Dedicated capture input (continuous monitoring foundation)

On Linux, select the authorized management LAN in Network. **Start traffic capture** offers a separate input choice when another active Ethernet interface has no IPv4 or non-link-local IPv6 address. Choose the ordinary LAN interface or a dedicated, externally provisioned LAN-side TAP/mirror receiver, then explicitly approve capture. Dedicated input requires promiscuous capture and ingress-only libpcap support; the original inbound and outbound directions both arrive as received frames at that input. The app does not configure the mirror, change routes, DNS, NIC addresses, or forward packets. It stops on either approved interface changing or disappearing; no silent fallback or automatic reapproval. Capture reports the actual selected input and that coverage is unverified. Only supported Ethernet IP matching explicitly approved scopes and observed tag context is accepted. See [the deployment and qualification guide](User-Guide#dedicated-tap-or-mirror-input).

Nonempty raw recordings now finalize at approximately one-minute intervals as well as the existing size-based rotation; automatic indexing can process them while capture continues. With recording and automatic indexing enabled, index completion refreshes the existing selected-shard Alerts analysis even on other tabs during capture. This is bounded retrospective metadata analysis, not a lossless real-time IDS. No new capture authorization at startup. Dedicated capture on other platforms and physical throughput remain future qualification/work; VLAN and additional subnet support require explicit session approval.

## Storage and pages

The desktop has six top tabs: Dashboard (actual status and totals), Network (the existing live map), Traffic (saved packet metadata), Alerts (defensive findings), Intelligence (CVE, CPE and ATT&CK catalogs), and Settings. Its initial window targets 1920 × 1080 logical pixels, reduced to fit smaller desktop work areas. Settings has independent numbered raw and indexed storage icons, native folder selection, preferred primary and ordered fallbacks, free-space/status inspection and optional retention. Use ordinary writable mounted directories; no storage-specific elevated access or daemon is needed. Defaults and settings are portable: `KnetSentry-data/settings.ini`, `KnetSentry-data/raw/` and `KnetSentry-data/indexed/` alongside the executable (alongside the `.app` bundle on macOS). A writable installation is required; no home or temporary fallback. Settings → Accessibility offers System Default, Light and Dark themes. Raw recording must be explicitly enabled before approving capture (stop and restart any existing session). A usable location receives a real PCAP header immediately; the writer shows the actual path and flushed packet count, including zero-packet sessions: standard PCAP files rotate at about 8 MiB or at approximately one-minute nonempty finalization intervals during capture, with 96-byte snapshots by default or optional full captured frames up to 65,535 bytes. Payloads can be sensitive. SQLite keeps latest inventory/last capture summary snapshots in `inventory.sqlite`. The Traffic tab processes completed PCAPs into relational metadata rows in `traffic.sqlite` on the configured indexed pool; search by address, protocol or port and inspect the `packet_details` SQL view. No application payload is indexed. See [storage setup, limits and recovery](User-Guide#storage-and-retention).

## Defensive findings

Open **Alerts** to analyze one configured indexed location. The selected monitor IPv4 address/prefix and optional supported IPv6 local addresses/prefixes are prefilled from Network, and can be edited for offline review. Six explainable observation rules flag TCP destination-port or LAN peer diversity, common legacy service ports, TCP port 445 crossing the selected subnet, outside-subnet destination diversity and repeated outside-subnet observations. A seventh finding correlates qualified LAN diversity patterns from the same source. Select a finding to inspect its explanation and an actual supporting indexed packet in Traffic. Dashboard and Alerts refresh analysis after index passes while visible; while capture is active, completed index passes also trigger analysis on other tabs. Findings are read-only, derived from the latest 15 minutes of retained capture time (up to 20,000 rows); they are review hints, not confirmed attacks, live IDS events, or verified service identities. See [defensive findings](User-Guide#defensive-findings).

## CVE intelligence

Open **Intelligence** to search a portable `KnetSentry-data/cve.sqlite` catalog offline, import saved NVD CVE API 2.0 JSON pages, explicitly fetch an individual public CVE or keyword page, or request a full catalog download. Full downloads use bounded pages, delayed retries for temporary failures, and can be stopped; a separate 30-day modification update is available. Nothing downloads automatically. No LAN data is automatically submitted to NVD. CVEs, CVSS and CPE statements are research data, not confirmed device vulnerabilities. Right-click a discovered device card in Network and choose **Inspect services and CVEs…** for separately approved targeted TCP inspection and offline, bounded product/version CPE assessment. No port-only CVE claims. No corpus is bundled in this development candidate. See [CVE intelligence](User-Guide#cve-intelligence).

This product uses data from the NVD API but is not endorsed or certified by the NVD.

## MITRE ATT&CK intelligence

Open **Intelligence → MITRE ATT&CK**. Import official STIX 2.1 collection JSON or explicitly download the versioned Enterprise, Mobile and ICS v20.1 collections one at a time. The portable `KnetSentry-data/attack.sqlite` retains all imported object types and relationships, with source version, status, and license. Search offline by ID, name or description, filter by object type, and inspect source records and related objects. The two LAN fan-out findings and their correlation offer T1046 research context only, not confirmed technique detection. No catalog is bundled yet. See [MITRE ATT&CK intelligence](User-Guide#mitre-attck-intelligence). Data is subject to MITRE's own license (available in the application and stored catalog); no endorsement is implied.

## Offline demonstration

The [offline synthetic-PCAP demonstration](Offline-Demonstration) provides an isolated, repeatable negative/positive test of the original four rules and the expanded behavioral/correlation rules, packet evidence navigation, ATT&CK research and independent CVE lookup. It creates no network traffic and does not mix test captures with real monitoring data.

## Targets

Linux AMD64 (Debian 12 ABI target, Ubuntu development), Linux AArch64 (Raspberry Pi 3B+ minimum hardware target, Pi 4/5 for increased capacity), Windows AMD64/ARM64 and macOS Intel/Apple Silicon. Target status and actual qualification are in [Project status](Project-Status). No portable release artifacts are published yet.

See [Wiki home](Home), [product vision](Product-Vision), [contributing](Contributing), and [security reporting](Security). Code is MIT licensed; documentation is CC-BY-SA-4.0 and CMake source is BSD-2-Clause where marked. Qt is an external dependency; redistribution will require an applicable Qt license and deployment review.

---

[Home](Home) · [Project Status](Project-Status) · [Architecture and Hardware](Architecture-and-Hardware) · [User Guide](User-Guide) · [Product Vision](Product-Vision) · [Contributing](Contributing) · [Security](Security) · [Development](Development) · [Offline Demonstration](Offline-Demonstration)

Open **Intelligence → CPE** for the independent official NVD product dictionary (`KnetSentry-data/cpe.sqlite`). Explicitly download full paginated CPE data, fetch public keyword pages, update recent changes or import saved API 2.0 pages. Browse active/deprecated names and original source records offline. The selected-device inspector can choose a dictionary part/vendor/product without guessing the installed version; enter independently verified firmware/software version for conservative CVE assessment. No dictionary name alone establishes device identity or vulnerability. See [CPE intelligence](User-Guide#cpe-intelligence-and-dictionary-assisted-product-selection).

Selected-device HTTPS inspection on 443/8443 requires successful peer validation before requesting a software header. See [[User Guide|User-Guide]].

Authorized local DHCP lease snapshot attribution is implemented; see [User Guide](User-Guide) and [Project Status](Project-Status).

Persistent historical software inventory: see [[User-Guide]] and [[Project-Status]] for private indexed `software.sqlite` history and its current qualification status.

Optimized offline product-to-CVE research: explicitly prepare/refresh a resumable derived index in the local CVE database through the selected-device inspector. Ready/current coverage narrows candidate selection before the unchanged conservative version evaluator; incomplete or stale coverage falls back to the original bounded scan. See [User Guide](User-Guide#optimized-product-to-cve-lookup).


### Expanded CPE applicability and Match Criteria research

The selected-device inspector provides separate offline product-only research and exact-version assessment. Product-only research uses the literal CPE part/vendor/product and does not evaluate an installed version; every returned association has applicability undetermined. Both modes use the existing complete/current product index or bounded scan fallback. The selected candidate detail exposes relevant source match strings, matchCriteriaId UUIDs, version bounds and configuration excerpts. Source excerpts are bounded; consult the complete original CVE for context.

Intelligence → Match Criteria supports explicit targeted NVD Match Criteria API 2.0 requests by public CVE ID or match UUID, or import of saved API JSON pages. The separate portable `cpe_match.sqlite` cache retains official match strings, timestamps, status, bounds, original records and associated dictionary names/UUIDs. Local cross-reference distinguishes active, deprecated, absent and conflicting dictionary records. No full-catalog mirror or automatic fetch is required. No device information is transmitted. Dictionary relationships do not establish installed software or device vulnerability.

Exact-version research remains conservative: unsupported expressions, unresolved environmental conditions and uncertain version bounds require manual review. Arbitrary wildcard/escaped product identities and complete nested Boolean configuration evaluation are not supported. No confirmed-vulnerability verdict is produced.


Evidence-supported remediation research and theme-aware operational feedback are implemented. See [Project Status](Project-Status) and [User Guide](User-Guide).

### Configurable discovery and synchronization

Network repeat intervals are configurable in minutes; CVE and CPE each have independent, explicitly authorized automatic synchronization schedules in days and a Sync now action. See [[User Guide|User-Guide]] for checkpoint migration, cancellation and scheduling.

## Traffic heading and table copying

The Traffic heading includes its existing description inline. Right-click a data cell in any application table (including device-inspection/history dialogs) to copy the clicked cell or its row as plain text; left-click row selection is unchanged. Rows copy visible columns in displayed order as tab-separated data. See the [user guide](https://github.com/SpilledMilkFactory/KnetSentry/blob/main/docs/USER_GUIDE.md#copying-table-data).

Settings → Accessibility also offers portable 100%, 125% and 150% application scaling (applies on relaunch), immediate colorblind status colors with textual/map cues, and an in-place keyboard guide. Main tabs, device actions and table clipboard menus can be reached with keyboard shortcuts; see [accessibility controls and keyboard-only navigation](https://github.com/SpilledMilkFactory/KnetSentry/blob/main/docs/USER_GUIDE.md#accessibility-controls-and-keyboard-only-navigation).

## Compact service inspector

The Services and CVE applicability inspector groups history beside inspection controls and match-criteria/remediation actions in one bottom row, prioritizing the two scrollable results tables while reserving a compact separate row for DNS-SD evidence. Close the inspector using the window close control or Escape.

### Capture-session provenance and appliance direction

Dashboard → **View recent capture sessions…** displays the local checkpoint history. Completed PCAPs are associated by basename with the session UUID in `capture_sessions.sqlite`. Coverage remains unverified. The self-contained Linux inline monitoring mode supports an existing transparent two-interface Linux bridge without a mandatory external TAP/mirror, endpoint agent or per-device DNS change. Select the bridge master and explicitly approve its gateway-facing member for bidirectional capture. Kernel forwarding is administrator-provisioned and independent of the GUI. See [inline setup and qualification](https://github.com/SpilledMilkFactory/KnetSentry/blob/main/docs/USER_GUIDE.md#inline-bridge-setup-and-qualification); physical coverage and performance remain unverified. See the [architecture](https://github.com/SpilledMilkFactory/KnetSentry/blob/main/docs/ARCHITECTURE.md) and [product vision](https://github.com/SpilledMilkFactory/KnetSentry/blob/main/PRODUCT_VISION.md).

## Scoped IPv6 passive monitoring

The existing IPv4 management/discovery interface remains the authorization anchor. Capture approval explicitly lists the selected interface's supported IPv6 local addresses and prefixes (global or unique-local unicast, /48–/128, maximum 16 distinct entries); no eligible addresses means IPv4-only capture. A changed approved address/prefix set stops capture and requires fresh approval. The filter includes only these on-interface prefixes plus the existing IPv4 scope, and the packet parser independently requires a usable unicast endpoint in the approved scope. It does not discover prefixes by probing remote hosts or infer authorization from arbitrary traffic. The same single input is used for ordinary, dedicated receive-only and inline bridge observation. IPv6 packets contribute to directional and non-host totals, TCP/UDP/ICMP-family counts and separate IPv6 packet/byte totals. The capture-session ledger retains the approved IPv6 addresses/prefixes, applied filter and counters. The IPv4 map, active discovery, aliases, DHCP and selected-device inspection remain IPv4-only; IPv6 addresses are not falsely merged with IPv4 device identities.

The shared Ethernet parser handles the fixed IPv6 header and up to eight supported extension headers (Hop-by-Hop, Routing, Destination Options, Fragment, AH), checking both captured and declared lengths. Noninitial fragments have no transport ports, ESP and unknown next headers are opaque, and no reassembly or decryption is attempted. Truncated extension chains, jumbograms and unsupported Ethernet tags are not accepted. This is structural metadata extraction, not full protocol conformance validation. IPv6 link-local, multicast and NDP are outside the live unicast policy; global/ULA peer observations do not prove gateway traversal or coverage. See RFC 8200 (https://www.rfc-editor.org/rfc/rfc8200.html) and libpcap filter documentation (https://www.man7.org/linux/man-pages/man7/pcap-filter.7.html).

Completed-PCAP indexing supports mixed IPv4/IPv6 metadata in the existing SQLite packet and segment tables. IPv4 endpoints remain INTEGER values; IPv6 endpoints use canonical 39-character lowercase expanded TEXT under SQLite's existing INTEGER affinity. Family and representation are checked when reading; the `packet_details` view is upgraded transactionally on the first new completed import, without rewriting existing packet IDs, indexes or segment markers. An older binary is not a supported reader of the mixed-family database; back up portable data before updating. Previously imported segment markers remain authoritative (no automatic historical reimport). Offline imported PCAPs are not proof of the original capture authorization; saved packet filters and analysis are local. The existing seven TCP metadata finding/correlation rules work for either family using explicitly selected analysis scopes, with exact addresses and supporting packet links; they do not correlate IPv4 and IPv6 as the same host. Findings remain bounded retrospective research, not confirmed attacks or live IDS alerts.

Additional authorized VLAN and subnet scope: see the updated User Guide section on VLAN-aware and explicitly authorized multi-subnet monitoring. Next: dedicated capture worker and bounded queues, then opt-in live traffic indexing.


**Optional live Traffic view:** enable **Index Live Traffic** to browse a bounded in-memory index of authorized packet metadata while capture runs, with exact address/protocol/port/VLAN filters. Default off; no implicit capture or recording. Durable evidence still comes from completed-PCAP SQLite indexing; live-only observations are not saved. See [User Guide](https://github.com/SpilledMilkFactory/KnetSentry/blob/main/docs/USER_GUIDE.md).


Stateful flow tracking: see [[User-Guide#stateful-network-flow-tracking]] and [[Architecture-and-Hardware#stateful-network-flow-tracking]].

**Passive DNS and application-protocol metadata:** Traffic → **Protocol metadata...** provides default-off, session-local DNS questions and reported address answers, plus conservative HTTP/TLS segment hints from authorized visible bytes. No new raw payload retention, capture privileges, network requests or durable application rows. See [Passive DNS and application-protocol metadata](User-Guide#passive-dns-and-application-protocol-metadata).

## Expanded defensive rules

The Alerts rule engine now adds five saved-packet review rules: UDP destination-port diversity, UDP LAN peer diversity, UDP outside-subnet peer diversity, outside-subnet UDP port-53 destination diversity and inbound TCP remote-administration-port observations. Existing TCP rules and TCP-only discovery correlation remain unchanged. New rules are distinct by observed VLAN, family and relevant endpoints/transport; monitor exclusion applies to UDP fan-out as in the TCP rules. Inbound administration observations include traffic to the monitor and are grouped by source, destination, port and VLAN across the sample. All are review hints with no new ATT&CK association. Port numbers alone do not establish actual service, successful connections, compromised devices or Internet exposure. Saved findings retain supporting packet IDs in the selected index, not a new alert database.

Traffic → Protocol metadata... → Review DNS patterns... performs a one-time, memory-only review of the newest at most 200 retained observations, only while the existing protocol collection consent is enabled. It groups reported responses from source port 53 to a nonzero destination port other than 53, separately by responder, recipient, observed VLAN, transport, base response code and fixed session-relative minute. At least eight distinct case-insensitive question names with reported base RCODE 3 (NXDOMAIN), or at least five with base RCODE 2 (SERVFAIL) or 5 (REFUSED), separately per code, qualify. Case variants, repeated names and different question types for the same name do not inflate diversity. Root questions, queries and unsupported/unavailable messages are excluded. The report shows counts, endpoint/VLAN and sample-local observation IDs but no DNS names; temporary copied names are discarded before display. The latest 32 matches are shown (total is reported). The snapshot is not refreshed, persisted, linked to saved Traffic, or treated as an incident; IDs may expire. Close and reopen the review for a new sample. Clearing consent clears the underlying observations; collection and recording remain independent. These are reported base codes, not authenticated responses, complete EDNS response codes, independently verified resolver failures, paired queries or evidence of compromise. TCP metadata is a segment hint. Encrypted, truncated, unavailable, evicted and cleared observations are not analyzed.

## Continuous detection and multi-event alert correlation

**Alerts → View continuous alerts...** shows session-local review alerts from already approved capture, even when raw recording and live Traffic indexing are disabled. TCP/UDP transport diversity, service-port and recurring patterns are evaluated in fixed session-relative windows; supported DNS response patterns require separate protocol metadata consent. TCP and UDP discovery correlation independently preserves two constituent alert IDs and distinct observation examples. The latest 256 alerts are kept in memory; group pressure and evictions are reported. DNS consent disable clears DNS-derived state and alert rows. Stop retains the latest session; a new capture or exit clears it. Saved packet findings and the on-demand DNS review remain independent. Aggregate counters are saved in session provenance; separately opted-in transport alert history is described below. No attack confirmation, complete coverage or new capture privilege is implied. See [Continuous defensive alerts](User-Guide#continuous-defensive-alerts).

**Alerts → View alert history and incidents...** opens a separate durable history of transport review alerts. The default-off retention checkbox applies to separately approved captures while checked; DNS-derived alerts remain memory-only. History persists across restart in local `alert_history.sqlite`, independent of raw recording. Explicitly promote an alert to an incident, investigate, resolve or reopen it; open and investigating incidents are protected from history deletion. See [Persistent alert history and incidents](User-Guide#persistent-alert-history-and-incidents). No automatic attack confirmation or containment is performed.

### Local vulnerability context from network observations

Traffic packet selection (saved or live), saved findings, continuous transport alerts and retained incidents now offer local vulnerability context research. Review bounded historical address candidates, explicitly select a scoped software claim, then research any version or compare the reported historical version against the current local CVE catalog. This is not automatic device identity, a verified installed version, confirmed applicability or exploitation. Tagged VLAN and IPv6 associations are unsupported by the existing software-history schema; no scans or public requests are made by this path.

## Current portable policy (RECLAIM-01)

See [portable architecture, platform capabilities and configuration schema](Architecture-and-Hardware#current-portable-policy) and [current threat model and verification matrix](Security#current-threat-model). Valid legacy settings migrate in place to schema v1 without replacing the installation ID, pools or databases. Malformed security-sensitive settings or unsupported versions block startup; retain a known-good INI backup. Capture/discovery and separate session metadata/history consent are not restored as active monitoring. Previously explicitly approved NVD schedules remain supported. The agreed RECLAIM-01–12 implementation and workstation qualification sequence is complete. Public M10–M14 are the next development phase, subject to the legacy issue-body and active issue review described in [Project Status](Project-Status#public-milestone-re-entry). Prolonged physical Pi qualification remains deferred until the feature set is ready.


## RECLAIM-02 — OCSF-aligned normalization

RECLAIM-02 adds OCSF-aligned normalized evidence previews and individually approved local export for eligible retained summaries. The projection is partial, not upstream-conformant OCSF JSON.


## RECLAIM-03: operational audit and evidence integrity

Dashboard → View operational journal and evidence integrity opens bounded local operational history, finalized PCAP SHA-256 baselines and catalog import receipts. Journal is on for persistent installations (4096 rows/30 days at append); no payload, DNS names or credentials. Explicit raw protection is limited to 128 files/512 MiB baseline sizes. Open/investigating incidents conservatively hold automatic raw deletion; index rows are not individually pinned. Reserve/fallback may pause recording. Verification is point-in-time, not authenticity or tamper-proof assurance. Read the [current operational audit contract](https://github.com/SpilledMilkFactory/KnetSentry/blob/main/docs/OPERATIONAL_AUDIT.md) for queue bounds, missed writes, recovery and privacy. RECLAIM-03 accepted (PR #338; workstation and AUDIT-01–03 passed; hosted runner-availability exception recorded). Physical SUSTAIN campaign remains deferred.


## RECLAIM-04: Scoped asset observations and relationships

The portable application adds a separate opt-in `asset_history.sqlite` with 4096 observations / 30 days, 200 rows per page and bounded batches. Discovery interface claims, authorized DHCP imports, saved software references and sampled capture flow edges retain their own exact acquisition scope and observed times. IPv6/tagged edges have no inferred MAC; routed endpoints are never attributed to a gateway MAC. Event-time queries exclude later claims and preserve expiry and conflict; one candidate is not verified identity. No automatic merging, product attribution or extra traffic. Consent defaults off at launch and requires separate existing operation approvals. No historical backfill. See repository `docs/ASSET_HISTORY.md` for policy, source limitations and resource budgets. Existing physical campaign remains deferred.


## RECLAIM-05 — Authorized local log ingestion

Dashboard → Import and review authorized local logs... provides explicit file selection and minimized preview for bounded RFC 3164/5424 subsets and endpoint security TSV v1. Separate retention approval; reported sender, time and outcomes are claims. Private `local_logs.sqlite` stores at most 4096 rows / 30 days by import time, with SHA-256 file and record provenance, no raw message or account details. No collector, listener, agent or added privileges. See [Authorized local log imports](Authorized-Local-Log-Imports) for exact formats, limits and privacy. RECLAIM-04 accepted (PR #339, 32/32 local and 7/7 CI); ASSET-03A remains deferred for an actual authorized DHCP export; ASSET-03B and remaining manual tests maintainer-confirmed. RECLAIM-05 accepted (PR #340; LOG-01–03 passed; hosted runner-availability exception recorded). Physical campaign unchanged.


## RECLAIM-06 — rule registry and policy

See [[Defensive-Rule-Registry-and-Policy]]. Versioned shared rule metadata, temporary bounded policy controls, separate retained endpoint outcome review and normalized evidence. RECLAIM-06 accepted (PR #341; workstation, RULEPOL-01–03 and all seven hosted checks passed). Native non-Linux desktop and physical qualification remain separate.


### Unified event explorer

See [[Unified-Event-Explorer]] for bounded local search, exact source recheck, partial source coverage and private page export.

See [[Notification Center|Notification-Center]] for local notice history, privacy, and optional desktop attention.

See [[SOC Dashboard and Wallboard]] for bounded local live/retained charts, aggregate-only display, independent pause and acquisition/privacy limits.


RECLAIM-09 accepted (PR #344). RECLAIM-10 accepted (PR #345; GRAPH-01–03 and seven hosted checks passed). See [[Observed Communication Graph|Observed-Communication-Graph]] for directional, bounded relationship visualization and evidence limitations.


### Investigative timeline

See [Investigative timeline](Investigative-Timeline) for bounded chronological lanes, exact evidence navigation and independent clocks. RECLAIM-11 accepted (PR #346; TIMELINE-01–03 passed; six hosted checks and the maintainer-approved macos-15 runner exception).

## Portable workspace and accessibility

See [Workspace and Accessibility](Workspace-and-Accessibility) for layout presets, panel collapse/reset, separate aggregate wallboard and scrollable investigation.
