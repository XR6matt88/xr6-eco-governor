# XR6 Eco-Governor: Cross-Platform Power & Thermal Optimization Runtime for Substrate Light Clients

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![DOI](https://img.shields.io/badge/DOI-10.33774%2Fcoe--2026--qbtzc-green)](https://doi.org/10.33774/coe-2026-qbtzc)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0007--5013--7995-brightgreen)](https://orcid.org/0009-0007-5013-7995)

**XR6 Eco-Governor** is an open-source Rust runtime and hardware-aware power-governance library designed to eliminate idle power bleed, thermal throttling, and excessive battery drain when running decentralized light clients (such as Substrate/Smoldot) and edge verification nodes across mobile and desktop architectures.

## Overview & Research Foundation

Based on our published open-access architectural framework—*Cross-Platform Eco-Compute: An Abstracted Hardware and Software Optimization Framework for Computers and Mobile Devices* ([DOI: 10.33774/coe-2026-qbtzc](https://doi.org/10.33774/coe-2026-qbtzc))—this repository provides a clean-room, **100% open-source (Apache-2.0)** implementation of proactive core routing, thermal-aware load balancing, and background network cycle suppression for Web3 edge nodes.

### Baseline Empirical Efficiency Metrics
Evaluated across heterogeneous x86_64 desktop and ARM64 mobile architectures:

| Optimization Vector | Standard Architecture Base | XR6 Eco-Framework | Efficiency Gain |
| :--- | :---: | :---: | :---: |
| **Mobile Battery / Power Bleed (Idle)** | 15–20% Total Draw | < 5% Total Draw | **> 70% Improvement** |
| **PC Thermal Overhead (Load)** | 100% (Baseline) | 65% | **35% Reduction** |
| **Processing Yield per Watt** | Standard x86 / ARM Base | Base + 1.4x Multiplier | **40% Increase** |

## Architecture & Crates

- **`xr6-core-router`**: Adaptive heterogeneous core allocation pinning background sync loops to efficiency cores (`ARM big.LITTLE` / `x86` E-cores) while reserving performance cores for burst cryptographic verification.
- **`xr6-thermal-gov`**: Proactive thermal and wattage governor transitioning idle light clients into low-power eco-conservation states before reactive OS thermal throttling triggers.
- **`xr6-cycle-suppressor`**: Operational sandboxing and adaptive batching of non-essential background ping relays during device idle windows without dropping peer-to-peer finality tracking.

## Roadmap (Web3 Foundation Grants — Level 1)

- [ ] **Milestone 1:** Core Rust `xr6-core-router` and `xr6-thermal-gov` crates + unit tests & Docker testbed
- [ ] **Milestone 2:** `xr6-cycle-suppressor` module and Substrate/Smoldot light-client integration wrapper
- [ ] **Milestone 3:** Reproducible cross-platform energy (Watt/Joule) and thermal benchmarking suite (`v1.0.0`)

## Author & Governance

- **Principal Investigator:** Dr. Mohd Rahmat Nasyaa Bin Zulkifli (XR6 Labs - Research & Engineering)
- **ORCID:** [0009-0007-5013-7995](https://orcid.org/0009-0007-5013-7995)
- **Contact:** matt@xr6labs.com
- **License:** Apache License 2.0
