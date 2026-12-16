<!--
SPDX-FileCopyrightText: 2026 Chris Sutton
SPDX-License-Identifier: CC-BY-SA-4.0
-->
# Development approach

Prefer small user-visible increments, straightforward modules and proportionate tests. Every feature must work through the ordinary GUI, with real authorized network data, before it is described as accepted. Automated tests, sanitizers and hosted CI complement this verification rather than replace it. Do not add fictional operational devices or metrics to the normal application. Keep missing capabilities visible as unavailable, not simulated.

Use actual measurements before claiming Pi 3B+ performance or cross-platform packaging support. Keep private network information out of commits and public CI. Do not introduce privileged services, new dependencies or additional services without a concrete product need. Raw capture is opt-in and retention is explicit. Existing historical implementation is available in repository history; only import its components after checking suitability and portability.

---

[Home](Home) · [Project Status](Project-Status) · [Architecture and Hardware](Architecture-and-Hardware) · [User Guide](User-Guide) · [Product Vision](Product-Vision) · [Contributing](Contributing) · [Security](Security) · [Development](Development) · [Offline Demonstration](Offline-Demonstration)

## Current RECLAIM acceptance contract

The [portable policy](Architecture-and-Hardware#current-portable-policy) and [threat model](Security#current-threat-model) are current normative requirements; historical candidate notes are not alternative contracts. Keep the agreed finite RECLAIM-01–12 sequence; corrections stay on the applicable PR. Preserve existing consent, provenance, bounds, strict warnings and all distinct named CTests; once per named CTest per preset per local acceptance run. Physical SUSTAIN work remains separate and deferred. New dependencies, privileged services, network listeners or changes to authorization require explicit design review. Assess reuse against the portable architecture; do not revive retired manager/agent protocols or claim independent audit or Pi performance from CI.


## RECLAIM-02 — OCSF-aligned normalization

RECLAIM-02 extends existing traffic_core and map_refresh regressions, retains 16 desktop CTests per preset and the targeted full-shadow gate. See [mapping contract](https://github.com/SpilledMilkFactory/KnetSentry/blob/main/docs/EVENT_NORMALIZATION.md).


## RECLAIM-03: operational audit and evidence integrity

Dashboard → View operational journal and evidence integrity opens bounded local operational history, finalized PCAP SHA-256 baselines and catalog import receipts. Journal is on for persistent installations (4096 rows/30 days at append); no payload, DNS names or credentials. Explicit raw protection is limited to 128 files/512 MiB baseline sizes. Open/investigating incidents conservatively hold automatic raw deletion; index rows are not individually pinned. Reserve/fallback may pause recording. Verification is point-in-time, not authenticity or tamper-proof assurance. Read the [current operational audit contract](https://github.com/SpilledMilkFactory/KnetSentry/blob/main/docs/OPERATIONAL_AUDIT.md) for queue bounds, missed writes, recovery and privacy. RECLAIM-02 accepted; RECLAIM-03 candidate pending workstation and hosted qualification; physical SUSTAIN campaign deferred.


## RECLAIM-04: Scoped asset observations and relationships

The portable application adds a separate opt-in `asset_history.sqlite` with 4096 observations / 30 days, 200 rows per page and bounded batches. Discovery interface claims, authorized DHCP imports, saved software references and sampled capture flow edges retain their own exact acquisition scope and observed times. IPv6/tagged edges have no inferred MAC; routed endpoints are never attributed to a gateway MAC. Event-time queries exclude later claims and preserve expiry and conflict; one candidate is not verified identity. No automatic merging, product attribution or extra traffic. Consent defaults off at launch and requires separate existing operation approvals. No historical backfill. See repository `docs/ASSET_HISTORY.md` for policy, source limitations and resource budgets. Existing physical campaign remains deferred.


## RECLAIM-05 — Authorized local log ingestion

Dashboard → Import and review authorized local logs... provides explicit file selection and minimized preview for bounded RFC 3164/5424 subsets and endpoint security TSV v1. Separate retention approval; reported sender, time and outcomes are claims. Private `local_logs.sqlite` stores at most 4096 rows / 30 days by import time, with SHA-256 file and record provenance, no raw message or account details. No collector, listener, agent or added privileges. See [Authorized local log imports](Authorized-Local-Log-Imports) for exact formats, limits and privacy. RECLAIM-04 accepted (PR #339, 32/32 local and 7/7 CI); ASSET-03A remains deferred for an actual authorized DHCP export; ASSET-03B and remaining manual tests maintainer-confirmed. RECLAIM-05 workstation and hosted qualification pending. Physical campaign unchanged.


## RECLAIM-06 — rule registry and policy

See [[Defensive-Rule-Registry-and-Policy]]. Versioned shared rule metadata, temporary bounded policy controls, separate retained endpoint outcome review and normalized evidence. Native qualification pending.


### Unified event explorer

See [[Unified-Event-Explorer]] for bounded local search, exact source recheck, partial source coverage and private page export.
