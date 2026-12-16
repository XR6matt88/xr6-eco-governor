# XR6 Eco-Prover: Cross-Platform SIMD & Thermal Optimization Runtime for Starknet Light Clients

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![DOI](https://img.shields.io/badge/DOI-10.33774%2Fcoe--2026--qbtzc-green)](https://doi.org/10.33774/coe-2026-qbtzc)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0007--5013--7995-brightgreen)](https://orcid.org/0009-0007-5013-7995)

**XR6 Eco-Prover** (powered by the **XR6 Eco-Governor** runtime) is an open-source Rust library designed to eliminate idle power bleed, thermal throttling, and excessive battery drain when running client-side STARK verification, decentralized light clients, and edge nodes on Starknet across mobile and desktop architectures.

## Overview & Research Foundation

Based on our published open-access architectural framework—*Cross-Platform Eco-Compute: An Abstracted Hardware and Software Optimization Framework for Computers and Mobile Devices* ([DOI: 10.33774/coe-2026-qbtzc](https://doi.org/10.33774/coe-2026-qbtzc))—this repository provides a clean-room, **100% open-source (Apache-2.0)** implementation of proactive heterogeneous core routing, hardware-abstracted SIMD acceleration, and background network cycle suppression tailored for Starknet's STARK-based proving and verification pipelines.

### Baseline Empirical Efficiency Metrics
Evaluated across heterogeneous x86_64 desktop and ARM64 mobile architectures:

| Optimization Vector | Standard Architecture Base | XR6 Eco-Framework | Efficiency Gain |
| :--- | :---: | :---: | :---: |
| **Mobile Battery / Power Bleed (Idle)** | 15–20% Total Draw | < 5% Total Draw | **> 70% Improvement** |
| **PC Thermal Overhead (Load)** | 100% (Baseline) | 65% | **35% Reduction** |
| **Processing Yield per Watt** | Standard x86 / ARM Base | Base + 1.4x Multiplier | **40% Increase** |

## Architecture & Crates

- **`xr6-core-router`**: Adaptive heterogeneous core allocation pinning background Starknet state sync loops to efficiency cores (`ARM big.LITTLE` / `x86` E-cores) while reserving performance cores for burst STARK proof verification.
- **`xr6-thermal-gov`**: Proactive thermal and wattage governor transitioning idle light clients into low-power eco-conservation states before reactive OS thermal throttling triggers.
- **`xr6-cycle-suppressor`**: Operational sandboxing and adaptive batching of non-essential background RPC polling and network relays during device idle windows without dropping finality tracking.

## Development Roadmap (Starknet Foundation Seed Grant — 6 Months)

- [ ] **Milestone 1 (Months 1–2):** Core Rust `xr6-core-router` and `xr6-thermal-gov` crates, architectural specifications, unit tests, and reproducible ARM64/x86_64 Docker testbed.
- [ ] **Milestone 2 (Months 3–4):** Starknet light-client sync wrapper (`xr6-cycle-suppressor`), hardware-abstracted SIMD vector routines (ARM64 NEON / x86_64 AVX2), and CLI integration demo.
- [ ] **Milestone 3 (Months 5–6):** Reproducible cross-platform energy (Watt/Joule) and thermal benchmarking suite comparing baseline vs. XR6-governed Starknet verification (`v1.0.0`).

## Author & Governance

- **Principal Investigator:** Dr. Mohd Rahmat Nasyaa Bin Zulkifli (XR6 Labs - Research & Engineering)
- **ORCID:** [0009-0007-5013-7995](https://orcid.org/0009-0007-5013-7995)
- **Contact:** matt@xr6labs.com
- **License:** Apache License 2.0
