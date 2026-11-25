<!--
SPDX-FileCopyrightText: 2026 Chris Sutton
SPDX-License-Identifier: CC-BY-SA-4.0
-->

> Published documentation mirror. [Edit the source through a repository PR](https://github.com/SpilledMilkFactory/KnetSentry/blob/main/docs/architecture/adr/0007-secure-development-gates.md). See [Project status](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Project-Status).


# ADR-0007 — Stage-Aware Secure Development and Verification Gates

**Status:** Accepted design policy (M0.7); future implementation gates not
claimed operational. **Decision owner:** KnetSentry maintainer.

## Context

KnetSentry's [M0.2 network contract](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Network-Scope-Requirements),
[M0.3 threat model](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Threat-Model),
[M0.4 architecture](https://github.com/SpilledMilkFactory/KnetSentry/wiki/System-Architecture),
[M0.5 capacity targets](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Performance-Requirements), and
[M0.6 licensing policy](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Licensing-Policy) establish
sensitive requirements before any C++/Qt executable exists. They need
concrete development and evidence obligations without pretending that an
unimplemented security control has passed a test.

## Decision

Adopt the root [development contract](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Development-Contract) with
40 traceable requirements and 30 planned verification gates. Maintain a
separate [code standard](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Secure-Coding-Standard),
[toolchain strategy](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Toolchain-Test-Matrix),
[CI isolation policy](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Ci-Security-Policy), and
[review/evidence requirements](https://github.com/SpilledMilkFactory/KnetSentry/wiki/Security-Review-Process).
Activate checks progressively in M1–M15, fail required applicable checks
closed, and preserve explicit PLANNED/BLOCKED/FAIL status for unfinished work.

## Alternatives considered

- **Require all tests immediately:** impossible without CMake, tests, GUI,
  packet capture or packaging; would invent assurance or block documentation.
- **Defer all standards until M13:** creates inconsistent privilege and parser
  design and late integration risk.
- **Treat green CI as release assurance:** misses field enforcement, real
  sensor visibility, distribution obligations and long-run reliability.

## Consequences and follow-up

M1.1, M1.2, M1.7, and M1.8 implement the initial toolchain and gates;
M3–M7 and M13–M15 activate domain-specific security and qualification.
Updates to privilege boundaries, LAN observation, feed egress, mounted raw
storage or optional AI must reopen relevant threat and test mappings.
M0.7's offline verifier checks document structure only; it does not
create runnable security tests or release sign-off.
