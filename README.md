# Predire Live™

**Deterministic Edge Prognostics for Safety-Critical Systems**

Physics-informed PHM/IVHM engine designed for bare-metal execution on resource-constrained hardware. Built for aerospace, defense, and industrial applications where determinism, certifiability, and minimal footprint are non-negotiable.

---

## The Problem

Traditional prognostics solutions face multiple constraints:
- High accuracy often requires non-deterministic algorithms
- Certifiable systems demand bounded execution time and static memory
- Edge deployment requires footprints measured in kilobytes, not megabytes
- Dynamic memory allocation introduces fragmentation and non-deterministic latency
- Black-box models lack explainability required for safety-critical certification
- Domain-specific solutions increase integration complexity
- Execution time often degrades with load or sequence length
- On-board real-time prognostics remains largely unavailable

These constraints have kept prognostics ground-based and post-flight. Predire Live™ enables a shift to on-board, real-time prognostics with flat WCET independent of load and sequence length, suitable for safety-critical certification.

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                        Application Layer                          │
├──────────────────────────────────────────────────────────────────┤
│ Turbofan │ BMS │ Power │ Hydro │ Actuator │ NeuroFlow │ Leak    │
│   PHM    │Shield│ Conv  │Shield │  Shield  │           │ Shield  │
├──────────────────────────────────────────────────────────────────┤
│                    Unified Prognostic Core                        │
│              O(1) · Zero Malloc · Opaque Interface               │
├──────────────────────────────────────────────────────────────────┤
│                      Bare-Metal Target                            │
│                Cortex-M3 / Cortex-M7 / Custom                    │
└──────────────────────────────────────────────────────────────────┘
```

**Design Principles**
- Deterministic in both time and space: O(1) execution with static memory allocation only
- Information hiding via opaque pointers
- Designed for DO-178C Level A and MISRA C:2012

---

## Modules

| Module | Domain | Footprint | MAE | Note |
|--------|--------|-----------|-----|------|
| Jet-Pipe | Turbofan PHM | 360 B | 38.95 cycles | C-MAPSS FD001–FD004 |
| BMS Shield | Battery Management | 188 B | 28.73 ticks | 5.7M snapshots, NASA RW |
| PowerConv Shield | Power Electronics | 204 B | 0.00 | No measurable degradation in dataset |
| Hydro Shield | Hydraulic Systems | 156 B | — | Mechanical blockage detection |
| Actuator Shield | Electro-Mechanical | 156 B | — | 99.8% tracking, 120K snapshots |
| NeuroFlow | Bearings & Vibration | 240 B | ~1680 | NASA IMS |
| Hydraulic-Leak | Marine & Acoustic | 288 B | 0.00 | No measurable degradation in dataset |

All modules share the same architectural guarantees: deterministic execution, static memory, and opaque interfaces.

**Note on MAE 0.00**

A MAE of 0.00 indicates that the test dataset did not contain measurable degradation. The engine correctly maintains nominal state without generating false positives. This is expected behavior, not a prediction error.

---

## Validation

**Hardware Platforms**
- STM32F103 (Cortex-M3)
- STM32F767ZI (Cortex-M7)
- PC (cross-platform consistency verification)

**Test Modes**
- Bare-metal execution with interrupts enabled and disabled
- Code execution from RAM and DTCM on Cortex-M7 for maximum determinism
- Hardware-in-the-Loop streaming (open-loop and closed-loop)
- Simulated flight profiles with environmental variations and extended duration

**Key Outcomes**
- Flat WCET maintained under stress, extended duration, and increasing load
- Execution time does not degrade with load or sequence length
- Identical outputs between PC and embedded target on verified datasets
- No divergence or invalid values over prolonged sequences
- Static memory footprint respected across all modules
- 0% catastrophic late predictions across tested modules

---

## Use Cases

**Aerospace**
- On-board turbofan health monitoring
- Real-time battery prognostics for UAV
- Power electronics degradation tracking

**Defense**
- Mission-critical actuator monitoring
- Hydraulic system fault isolation
- Acoustic signature analysis for marine platforms

**Industrial**
- Edge-based predictive maintenance
- Certifiable embedded diagnostics

---

## Compliance

Meets the requirements of:
- RTCA DO-178C Level A
- SAE ARP4754A
- ESA ECSS-E-ST-40C
- MISRA C:2012

Static analysis: 0 critical violations (Cppcheck MISRA).

---

## Intellectual Property

- Patent Pending
- Predire Live™ protected via eIDAS timestamp and French copyright deposit (Copyright.eu Deposit No. 14869)
- Novel architecture and proprietary formulations
- Source code, mathematical formulations, and internal architecture protected as trade secrets under EU Directive 2016/943
- Development process documented via certified email (PEC) from inception (13/08/2026)
- Unauthorized reproduction, distribution, or reverse engineering is prohibited

---

## Access

This repository provides public interfaces.

Technical evaluation, detailed validation results, and source code access are available to industrial partners under NDA.

**Contact:** www.linkedin.com/in/mario-di-cristofano-06594791

---

Copyright © 2026 Mario Di Cristofano. All rights reserved.
