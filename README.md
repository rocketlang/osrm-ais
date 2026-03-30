# OSRM-AIS — AIS-Derived Maritime Routing

**Open specification for maritime routing graphs built from AIS vessel position history.**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19335098.svg)](https://doi.org/10.5281/zenodo.19335098)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

---

## What is this?

OSRM (Open Source Routing Machine) transformed land routing by using OpenStreetMap topology. OSRM-AIS applies the same principle to maritime routing — using accumulated AIS vessel position history as the routing graph, not static shipping lane polygons or theoretical great-circle routes.

**Ships go where ships have always gone. AIS records every step. OSRM-AIS turns those records into routing intelligence.**

## Core Inventions

1. **Dual-method chokepoint crossing detection** — position history + vessel table transition, sparse-ingestion safe
2. **Vessel-class lane segmentation** — tankers, bulk, container, general each use their own historical lane graph
3. **Bayesian sparse-coverage inference** — routes vessels that have only 1–2 recent AIS pings
4. **Probabilistic ETA** — lane distribution × congestion signal, not `distance / speed`
5. **Tanker dark-watch routing** — infers route for vessels with AIS gaps using last-known position + historical lanes

## Read the Spec

→ [SPEC.md](SPEC.md)

## Prior Art / IP Disclosure

This specification was publicly disclosed on 2026-03-30:

> Sharma, A.K. (2026). *IP Disclosure — ANKR AIS Maritime Intelligence Layer.* Zenodo. https://doi.org/10.5281/zenodo.19335098

The Zenodo publication establishes the priority date. This GitHub repository is the open implementation of the specification under Apache 2.0.

## Reference Implementation

A working reference implementation exists in the ANKR Maritime Platform:
- 57,998 vessels tracked
- 19.5M position records (TimescaleDB hypertable)
- 140,000+ new positions/hour ingestion
- Live dual-method Hormuz crossing detection operational

## License

Apache 2.0 — includes patent grant. See [LICENSE](LICENSE).

---

*Author: Capt. Anil Kumar Sharma, PowerPbox IT Solutions Pvt Ltd*
*Contact: capt.anil.sharma@powerpbox.org*
