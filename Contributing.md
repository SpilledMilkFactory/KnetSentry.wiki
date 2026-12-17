<!--
SPDX-FileCopyrightText: 2026 Chris Sutton
SPDX-License-Identifier: CC-BY-SA-4.0
-->
# Contributing

Build using the README instructions. Run `ctest --preset release` after changes and the `sanitize` preset on GCC/Clang where available. The `core` and `core-sanitize` presets exercise portable C++ without Qt; they do not qualify the GUI or live discovery. CI exercises the Debian 12 desktop on both architectures and the portable core on Windows/macOS.

For GUI changes, include manual behavior results from a network you are authorized to assess. Redact private addresses, MACs and screenshots before public posting. Do not claim unsupported hardware or platforms. Preserve license headers and use the repository pull request template; historical requirement identifiers do not govern the active baseline.

---

[Home](Home) · [Project Status](Project-Status) · [Architecture and Hardware](Architecture-and-Hardware) · [User Guide](User-Guide) · [Product Vision](Product-Vision) · [Contributing](Contributing) · [Security](Security) · [Development](Development) · [Offline Demonstration](Offline-Demonstration)


## RECLAIM-06 — rule registry and policy

See [[Defensive-Rule-Registry-and-Policy]]. Versioned shared rule metadata, temporary bounded policy controls, separate retained endpoint outcome review and normalized evidence. RECLAIM-06 accepted (PR #341; workstation, RULEPOL-01–03 and all seven hosted checks passed). Native non-Linux desktop and physical qualification remain separate.
