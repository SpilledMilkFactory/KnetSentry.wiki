<!--
SPDX-FileCopyrightText: 2026 Chris Sutton
SPDX-License-Identifier: CC-BY-SA-4.0
-->
# Development approach

**Status note (2026-12-16 local / 2026-12-17 UTC):** RECLAIM-12 is maintainer-qualified; see [Project Status](Project-Status#current-checkpoint-after-reclaim-12). Earlier candidate descriptions, test counts and planned increments below are historical development records, not current availability or outstanding acceptance gates. Current portable policy and threat model take precedence.

Prefer small user-visible increments, straightforward modules and proportionate tests. Every user-facing feature must be qualified through the ordinary GUI using appropriate authorized data or isolated file-backed fixtures before it is described as accepted. Real network and physical behavior require separate representative qualification. Automated tests, sanitizers and hosted CI complement this verification rather than replace it. Do not add fictional operational devices or metrics to the normal application. Keep missing capabilities visible as unavailable, not simulated.

Use actual measurements before claiming Pi 3B+ performance or cross-platform packaging support. Keep private network information out of commits and public CI. Do not introduce privileged services, new dependencies or additional services without a concrete product need. Raw capture is opt-in and retention is explicit. Existing historical implementation is available in repository history; only import its components after checking suitability and portability.

---

[Home](Home) · [Project Status](Project-Status) · [Architecture and Hardware](Architecture-and-Hardware) · [User Guide](User-Guide) · [Product Vision](Product-Vision) · [Contributing](Contributing) · [Security](Security) · [Development](Development) · [Offline Demonstration](Offline-Demonstration)

## Current RECLAIM acceptance contract

The [portable policy](Architecture-and-Hardware#current-portable-policy) and [threat model](Security#current-threat-model) are current normative requirements; historical candidate notes are not alternative contracts. The finite RECLAIM-01–12 sequence has passed implementation and workstation qualification; corrections stayed on the applicable PR. Future work returns to the existing public roadmap after issue review, not a new RECLAIM increment. Preserve existing consent, provenance, bounds, strict warnings and all distinct named CTests; once per named CTest per preset per local acceptance run. Physical SUSTAIN work remains separate and deferred. New dependencies, privileged services, network listeners or changes to authorization require explicit design review. Assess reuse against the portable architecture; do not revive retired manager/agent protocols or claim independent audit or Pi performance from CI.


## RECLAIM-02 — OCSF-aligned normalization

RECLAIM-02 extends existing traffic_core and map_refresh regressions, retains 16 desktop CTests per preset and the targeted full-shadow gate. See [mapping contract](https://github.com/SpilledMilkFactory/KnetSentry/blob/main/docs/EVENT_NORMALIZATION.md).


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

## Portable workspace and accessibility

See [Workspace and Accessibility](Workspace-and-Accessibility) for layout presets, panel collapse/reset, separate aggregate wallboard and scrollable investigation.


## Post-RECLAIM development

The agreed RECLAIM-01–12 implementation and workstation qualification sequence is complete. Public M10–M14 are the next development phase, subject to the legacy issue-body and active issue review described in [Project Status](Project-Status#public-milestone-re-entry). Keep local acceptance private and run each named test at most once per preset per run. One-time RECLAIM laboratory helpers were removed from the maintainer working tree after successful acceptance; the tracked offline fixtures/tests and underlying contracts remain available. Do not require rerunning the retired helper scripts for ordinary development.
