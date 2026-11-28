<!--
SPDX-FileCopyrightText: 2026 Chris Sutton
SPDX-License-Identifier: CC-BY-SA-4.0
-->

> Published documentation mirror. [Edit the source through a repository PR](https://github.com/SpilledMilkFactory/KnetSentry/blob/main/docs/README.md). See [Project status](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Project-Status).


# Documentation index

This is the authoritative navigation index for KnetSentry. The GitHub Wiki is a
published mirror of these reviewed Markdown files. Read the [project status](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Project-Status)
first; milestone-specific contracts record their implementation stage and are
not necessarily descriptions of the latest runtime behavior.

The engineering baseline includes 54 initial engineering requirements,
workload profiles W-00–W-09 and 28 prospective benchmark cases. These are
qualification targets, not measured results.

## Start here

- [Project status](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Project-Status)
- [Product Vision](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Product-Vision)
- [Contributor quickstart — Ubuntu 26.04 AMD64](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Contributor-Quickstart)
- [Release Objectives and Acceptance Strategy](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Release-Objectives)
- [Wiki publishing](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Wiki-Publishing)

## Architecture and decisions

- [Architecture Security and Requirements Traceability](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Architecture-Traceability)
- [Component and Process Catalog](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Component-Catalog)
- [Deployment and Observability Profiles](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Deployment-Topologies)
- [Logical Interface and Data Contracts](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Interface-Contracts)
- [Network Communication and Observation Matrix](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Network-Communication-Matrix)
- [Product Scope and Deployment Boundaries](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Product-Scope)
- [Storage Placement and Raw-First Event Contract](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Storage-Placement-Contract)
- [Modular System Architecture](https://github.com/SpilledMilkFactory/KnetSentry/wiki/System-Architecture)
- [ADR-0001 — Separate Security Domains by Operating-System Process](https://github.com/SpilledMilkFactory/KnetSentry/wiki/0001-Security-Process-Boundaries)
- [ADR-0002 — Preserve Source Trust, Coverage and Original Evidence](https://github.com/SpilledMilkFactory/KnetSentry/wiki/0002-Telemetry-Trust-And-Evidence)
- [ADR-0003 — Keep Observation, Egress and Response Authority Separate](https://github.com/SpilledMilkFactory/KnetSentry/wiki/0003-Network-Egress-And-Response)
- [ADR-0004 — Qt Quick/Kirigami is a Presentation Boundary](https://github.com/SpilledMilkFactory/KnetSentry/wiki/0004-Qt-Desktop-Boundaries)
- [ADR-0005 — Separate, Administrator-Selectable Raw Evidence Storage](https://github.com/SpilledMilkFactory/KnetSentry/wiki/0005-Configurable-Evidence-Storage)
- [ADR-0006 — MIT Application, REUSE Licensing, and Gated Dependencies](https://github.com/SpilledMilkFactory/KnetSentry/wiki/0006-Licensing-Dependency-Kde)
- [ADR-0007 — Stage-Aware Secure Development and Verification Gates](https://github.com/SpilledMilkFactory/KnetSentry/wiki/0007-Secure-Development-Gates)
- [ADR-0008 — Repository Governance and Coordinated Disclosure](https://github.com/SpilledMilkFactory/KnetSentry/wiki/0008-Repository-Governance)

## Security and threat model

- [Network Monitoring and Communications Security Contract](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Network-Scope-Requirements)
- [Network Scope Verification Plan](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Network-Scope-Verification-Plan)
- [Foundational Security Principles](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Security-Principles)
- [Initial Threat Model](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Threat-Model)
- [Initial Threat and Risk Register](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Threat-Register)
- [Threat Verification and Ownership Matrix](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Threat-Verification-Matrix)
- [Coordinated Vulnerability Handling Procedure](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Vulnerability-Handling)

## Development and implementation

- [M4.1 — Agent communication protocol](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Agent-Protocol-M41)
- [M4.2 — Cryptographic identity management](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Identity-M42)
- [M4.3 — Mutually authenticated TLS transport](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Tls-Transport-M43)
- [M4.4 — Explicit endpoint enrollment](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Endpoint-Enrollment-M44)
- [M4.5 — Credential lifecycle](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Credential-Lifecycle-M45)
- [M4.6 — Agent heartbeat and health](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Agent-Health-M46)
- [M4.7 — Desktop enrollment and agent management](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Desktop-Agent-Management-M47)
- [M4.8 — Authentication and transport security regressions](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Authentication-Transport-Regressions-M48)
- [M5.1 — Endpoint-agent service architecture](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Endpoint-Agent-Service-M51)
- [M5.2 — systemd journal collection](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Journal-Collection-M52)
- [M5.3 — authentication and SSH event collection](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Authentication-Collection-M53)
- [M5.4 — Linux Audit-event integration](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Audit-Collection-M54)
- [M5.5 — Secure telemetry buffering and delivery](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Telemetry-Delivery-M55)
- [M5.6 — Initial file integrity monitoring](https://github.com/SpilledMilkFactory/KnetSentry/wiki/File-Integrity-M56)
- [M5.7 — Privacy and data-minimization controls](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Privacy-Minimization-M57)
- [M5.8 — Collector verification and failure recovery](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Collector-Recovery-M58)
- [M5.9 — Local endpoint telemetry status in the desktop](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Desktop-Telemetry-Status-M59)
- [M6.1 — Bounded authenticated event ingestion](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Event-Ingestion-M61)
- [M6.2 — OCSF-aligned event normalization](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Event-Normalization-M62)
- [M6.3 — Event storage abstraction](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Event-Storage-M63)
- [M6.4 — SQLite metadata and indexed event storage](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Sqlite-Storage-M64)
- [M6.5 — Original-event preservation and integrity metadata](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Evidence-Integrity-M65)
- [M6.6 — Event search and filtering](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Event-Search-M66)
- [M6.7 — Retention, storage quotas and cleanup](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Storage-Retention-M67)
- [M6.8 — Event Explorer GUI](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Event-Explorer-M68)
- [M6.9 — Ingestion, storage and recovery regressions](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Storage-Recovery-M69)
- [M6.10 — Independently approved raw and indexed storage](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Split-Storage-M610)
- [M7.1 — Deterministic detection engine](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Detection-Engine-M71)
- [M7.2 — Detection-rule schema and validation](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Rule-Schema-M72)
- [M7.3 — Foundational authentication detections](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Authentication-Patterns-M73)
- [M7.4 — Privilege and system-integrity detections](https://github.com/SpilledMilkFactory/KnetSentry/wiki/System-Integrity-M74)
- [M7.5 — Rule scheduling, state and suppression](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Rule-Scheduling-M75)
- [M7.6 — Alert creation and lifecycle management](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Alert-Lifecycle-M76)
- [M7.7 — Alerts interface](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Alert-Interface-M77)
- [M7.8 — Deterministic rule and alert regressions](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Detection-Recovery-M78)
- [M7.9 — MITRE ATT&CK® technique mappings](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Technique-Mappings-M79)
- [M8.1 — Comprehensive SOC dashboard foundation](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Soc-Dashboard-M81)
- [M8.2 — Interactive stored security visualizations](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Security-Visualizations-M82)
- [M8.3 — Configurable multi-panel workspace](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Workspace-M83)
- [M8.4 — Security investigation timeline](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Investigation-Timeline-M84)
- [M8.5 — Application animations and visual feedback](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Visual-Feedback-M85)
- [M8.6 — Advanced search and filtering controls](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Search-Filtering-M86)
- [M8.7 — Keyboard navigation and accessibility](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Accessibility-M87)
- [M8.8 — Configurable notifications and alert presentation](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Notifications-M88)
- [M8.9 — GUI performance and interaction regression tests](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Gui-Performance-M89)
- [M8.10 — Storage location selection and health management GUI](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Storage-Gui-M810)
- [Benchmark Methodology and Acceptance Plan](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Benchmark-Plan)
- [Benchmark Evidence Template](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Benchmark-Result-Template)
- [M1.1 — Build and Source Architecture](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Build-Foundation)
- [M1.9 — CI dependency provisioning efficiency](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Ci-Efficiency-M19)
- [M1.8 — Ubuntu 26.04 GitHub Actions qualification](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Ci-Implementation-M18)
- [GitHub Actions and CI Security Policy](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Ci-Security-Policy)
- [Dependency and Supply-Chain Approval Policy](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Dependency-Approval-Policy)
- [Initial Dependency Candidate Register](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Dependency-Register)
- [M2.9 — Global daemon toolbar and lifecycle controls](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Desktop-Daemon-Toolbar-M29)
- [M2.6 — Desktop management daemon health](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Desktop-Health-M26)
- [M3.8 — Desktop LAN scope inspection](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Desktop-Network-Scope-M38)
- [M3.5 — Lifecycle-only operating-system firewall profile](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Firewall-Enforcement-M35)
- [M1.3 — Qt Quick / Kirigami Desktop Foundation](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Gui-Foundation)
- [M1.4 — Application Shell and Primary Navigation](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Gui-Navigation)
- [M1.2 — Compiler Hardening, Sanitizers and Analysis](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Hardening-And-Analysis)
- [KDE and GNOME Compatibility Policy](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Kde-Compatibility-Policy)
- [Licensing and Copyright Policy](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Licensing-Policy)
- [M2.3 — Local authenticated IPC contract (`I-01`, `TB-05`)](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Local-Authenticated-Ipc-M23)
- [M2.2 — Versioned manager configuration contract](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Manager-Configuration-M22)
- [M2.1 — Management daemon lifecycle foundation](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Manager-Daemon-M21)
- [M3.7 — Adversarial network-boundary qualification](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Network-Adversarial-M37)
- [M3.4 — Fail-closed network authorization](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Network-Authorization-M34)
- [M3.6 — Network isolation and policy test fixtures](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Network-Isolation-Fixtures-M36)
- [M3.1 — Network scope policy engine](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Network-Scope-Policy-M31)
- [M3.2 — IPv4 and IPv6 network-scope validation](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Network-Scope-Validation-M32)
- [M3.3 — Linux interface and route awareness](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Network-Topology-M33)
- [Performance, Reliability and Resource Requirements](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Performance-Requirements)
- [Reliability, Recovery, and Degradation Plan](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Reliability-Recovery-Plan)
- [Repository Security and Governance Configuration Checklist](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Repository-Admin-Checklist)
- [M1.9 — Repository metadata and contributor documentation audit](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Repository-Metadata-M19)
- [Storage and Resource Capacity Model](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Resource-Capacity-Model)
- [C++23, Qt/QML and Security Coding Standard](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Secure-Coding-Standard)
- [Security Impact Review and Exception Policy](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Security-Review-Process)
- [M2.5 — Structured service audit logging](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Service-Audit-M25)
- [M2.4 — Service health and diagnostics (#21)](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Service-Health-M24)
- [M2.8 — Service lifecycle and IPC integration](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Service-Lifecycle-Ipc-M28)
- [M1.6 — Structured diagnostics and sensitive-data boundary](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Structured-Diagnostics)
- [M2.7 — Initial systemd service integration and hardening](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Systemd-Service-M27)
- [M1.7 — Initial CTest and Qt Test Suites](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Test-Suite-Foundation)
- [Third-Party Notices and Release Clearance](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Third-Party-Notice-Policy)
- [Toolchain, Build Presets and Test Strategy](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Toolchain-Test-Matrix)
- [Verification Evidence and Gate Result Schema](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Verification-Evidence)
- [Planned Verification Gates and Ownership Matrix](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Verification-Matrix)
- [M1.5 — Visual design system](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Visual-Design-System)
- [Reproducible Workload Profiles](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Workload-Profiles)

## Governance and contributing

- [Contributing to KnetSentry](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Contributing)
- [Secure Development and Verification Contract](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Development-Contract)
- [KnetSentry Repository Governance](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Governance)
- [KnetSentry Code of Conduct](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Code-Of-Conduct)
- [KnetSentry Security Policy](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Security)
- [Maintainer Roles and Continuity](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Maintainer-Roles)
- [License](https://github.com/SpilledMilkFactory/KnetSentry/blob/main/LICENSE)
