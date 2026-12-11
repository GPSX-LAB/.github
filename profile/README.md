# GPSX LAB

[Open Source](#open-source-repositories) · [Live Suite](#industrial-calculators-on-gpsxio) · [Architecture](#architecture) · [Metrics](#verified-engineering-metrics) · [Connect](#connect-and-commercial-inquiries)

![GPSX LAB Hardware, EDA Tooling, and Industrial Optimization](./assets/gpsx-lab-banner.png)

<p align="center">
  <a href="https://gpsx.io"><img alt="gpsx.io" src="https://img.shields.io/badge/suite-gpsx.io-2563eb?style=for-the-badge&labelColor=111827"></a>
  <a href="https://github.com/orgs/GPSX-LAB/repositories?type=public"><img alt="OSS Repos" src="https://img.shields.io/badge/open%20source-4%20MIT%20repos-374151?style=for-the-badge&labelColor=111827"></a>
  <a href="https://gpsx.io/#pricing"><img alt="Workbenches" src="https://img.shields.io/badge/live%20solvers-5%20industries-374151?style=for-the-badge&labelColor=111827"></a>
  <a href="https://github.com/GPSX-LAB/open-pcb-routing-benchmarks"><img alt="KiCad Corpus" src="https://img.shields.io/badge/KiCad%20corpus-14%20OSS%20boards-374151?style=for-the-badge&labelColor=111827"></a>
  <a href="https://gpsx.io/terms"><img alt="Entity" src="https://img.shields.io/badge/GPSX%20LAB%20LLC-Wyoming%20USA-374151?style=for-the-badge&labelColor=111827"></a>
</p>

**GPSX LAB LLC** ([gpsx.io](https://gpsx.io)) builds local-first engineering software in two areas: **Hardware and EDA Tooling** (early product spec alignment, KiCad 10 PCB auto-routing, and open routing benchmarks) and **Industrial Process Optimization**. The industrial suite provides browser-based calculators that replace fragile Excel Solver sheets with no server uploads.

- **Math Solvers First, Bounded AI**: Solvers, geometry clearance checks, and DRC rules run deterministically. LLMs only parse unstructured text, propose typed `SpecPatch` edits, or explain diagnostics.
- **Explicit Data Contracts**: Versioned schemas (`ProductSpec` JSON in OhMyHardware, `JSON IR v1.0` in TraceForge, and standard LP matrices in Benchmarks) separate UI, verification, and solver cores.
- **Local-First Verification**: Solvers run on your machine or inside your browser tab, checked against reference oracles (`SciPy HiGHS` and `kicad-cli pcb drc`). Proprietary plant recipes and PCB layouts stay private.

---

## Architecture

![GPSX LAB Engineering Architecture](./assets/gpsx-ecosystem-architecture.svg)

---

## Open-Source Repositories

| Repository | Domain | What It Solves | Stack & License |
| :--- | :--- | :--- | :--- |
| **[ohmyhardware](https://github.com/GPSX-LAB/ohmyhardware)** | Early Hardware Product Alignment | Syncs 3D enclosures, 2D engineering sketches, PCB clearance checks, screen UX states, and offline HTML spec exports from one `ProductSpec` JSON file. | `TypeScript` · `MIT` |
| **[traceforge](https://github.com/GPSX-LAB/traceforge)** | KiCad 10 PCB Auto-Router | Deterministic KiCad 10 PCB auto-router (no Java or DSN/SES roundtrips), `/tmp` `.kicad_pcb`/`.kicad_pro`/`.kicad_dru` rule staging, silkscreen solver, and `kicad-cli` DRC verification. | `Python` · `MIT` |
| **[open-pcb-routing-benchmarks](https://github.com/GPSX-LAB/open-pcb-routing-benchmarks)** | 14-Board Fair Benchmark | Grades any PCB router on 14 pinned open-source KiCad boards (2L/4L/6L, `14/14` KiCad `10.0.6` Human Oracle pass) using official `kicad-cli` DRC, `99 mm` canary checks, and `S1`/`S2` tasks. | `Python` · `MIT` |
| **[open-industrial-lp-benchmarks](https://github.com/GPSX-LAB/open-industrial-lp-benchmarks)** | Industrial LP Verification | 5-industry LP and 2-shift MILP benchmark suite comparing SciPy HiGHS against plain browser JS 2-Phase Simplex (`<= 3.39e-16` max relative diff), with a **[Live GitHub Pages Runner](https://gpsx-lab.github.io/open-industrial-lp-benchmarks/)**. | `JavaScript` / `Python` · `MIT` |

---

## Verified Engineering Metrics

![GPSX LAB Verified Engineering Scope and Parity Metrics](./assets/gpsx-metrics-overview.svg)

---

## Industrial Calculators on gpsx.io

Browser-based least-cost formulation calculators for metallurgists, plant engineers, and manufacturing teams, replacing fragile Excel Solver sheets. Calculations run inside your browser tab with hard physical safety limits and no server uploads. Open any calculator below to test built-in plant presets, or run the open LP benchmark suite first.

| Workbench | Domain & Application | Core Solver & Constraints | Live URL |
| :--- | :--- | :--- | :--- |
| **[Foundry Charge Optimizer](https://gpsx.io/foundry/)** | Induction & EAF Foundry Melting (`GJL-250`, `GJS-500-7`, `WCB`) | Metallic charge yield, elemental recovery (`C, Si, Mn`), late ferroalloy trim (`FeSi75`, `FeMn78`), and hard limits on `CE%`, `S`, `P`, and tramp `Cr`. | **[gpsx.io/foundry/](https://gpsx.io/foundry/)** |
| **[Concrete Mix Optimizer](https://gpsx.io/concrete/)** | Ready-Mix Concrete Batching | Absolute-volume balance, aggregate moisture compensation, cementitious substitution (`Fly Ash`, `Slag`), and compressive strength / `W/B` gates. | **[gpsx.io/concrete/](https://gpsx.io/concrete/)** |
| **[Coal Blend Optimizer](https://gpsx.io/coal/)** | Coking & Thermal Power Plants | Multi-coal linear optimization coupling pricing with ash fusion temperature (`ST`), `SO₂` limits, alkali fouling, and coke strength (`CSR`, `M40`). | **[gpsx.io/coal/](https://gpsx.io/coal/)** |
| **[Feed Formulation Optimizer](https://gpsx.io/feed/)** | Livestock & Pet Food Manufacturing | Least-cost `NRC/AAFCO` nutritional formulation under amino acid ratios, `Ca:P` balance, mycotoxin safety caps, and inventory bounds. | **[gpsx.io/feed/](https://gpsx.io/feed/)** |
| **[CNC Cost Optimizer](https://gpsx.io/cnc/)** | Sheet Metal Nesting & CNC Machining | 2D sheet nesting with kerf/margin compensation, laser & milling feed optimization, spindle power limits, and tool-life cost minimization. | **[gpsx.io/cnc/](https://gpsx.io/cnc/)** |

---

## Connect and Commercial Inquiries

- **Official Website & Live Suite**: [https://gpsx.io](https://gpsx.io)
- **Live LP Benchmark Runner**: [gpsx-lab.github.io/open-industrial-lp-benchmarks](https://gpsx-lab.github.io/open-industrial-lp-benchmarks/)
- **Lead Architect**: [@HaipingShi](https://github.com/HaipingShi)
- **Support & Licensing**: `signal@gpsx.io` (GPSX LAB LLC, Wyoming, USA)
