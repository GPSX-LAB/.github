# GPSX LAB

[Open Source](#open-source-repositories) · [Live Suite](#industrial-optimization-suite-gpsxio) · [Architecture](#architecture) · [Metrics](#verified-engineering-metrics) · [Connect](#connect--commercial-inquiries)

![GPSX LAB — Deterministic Hardware/EDA Tooling & Industrial Optimization](./assets/gpsx-lab-banner.png)

<p align="center">
  <a href="https://gpsx.io"><img alt="gpsx.io" src="https://img.shields.io/badge/suite-gpsx.io-2563eb?style=for-the-badge&labelColor=111827"></a>
  <a href="https://github.com/orgs/GPSX-LAB/repositories?type=public"><img alt="OSS Repos" src="https://img.shields.io/badge/open%20source-4%20MIT%20repos-374151?style=for-the-badge&labelColor=111827"></a>
  <a href="https://gpsx.io/#pricing"><img alt="Workbenches" src="https://img.shields.io/badge/live%20solvers-5%20industries-374151?style=for-the-badge&labelColor=111827"></a>
  <a href="https://github.com/GPSX-LAB/open-pcb-routing-benchmarks"><img alt="KiCad Corpus" src="https://img.shields.io/badge/KiCad%20corpus-14%20OSS%20boards-374151?style=for-the-badge&labelColor=111827"></a>
  <a href="https://gpsx.io/terms"><img alt="Entity" src="https://img.shields.io/badge/GPSX%20LAB%20LLC-Wyoming%20USA-374151?style=for-the-badge&labelColor=111827"></a>
</p>

**GPSX LAB LLC** ([gpsx.io](https://gpsx.io)) builds deterministic, local-first engineering software across two lines: **Hardware & EDA Tooling** (concept alignment, KiCad 10 PCB routing adapters, and differential DRC verification) and **Industrial Process Optimization** (zero-dependency, browser-native linear programming workbenches).

- **Axiom 1 — Deterministic Math First, AI at the Edges**: Solvers, DRC kernels, and geometry checks execute deterministically; LLMs are bounded to unstructured parsing, typed patch proposals, and diagnostic explanations.
- **Axiom 2 — Versioned Contract Boundaries**: Explicit schemas (`ProductSpec` JSON in ProtoAlign, `JSON IR v1.0` in TraceForge, and standard LP matrices in Benchmarks) decouple UI, verification, and solver cores.
- **Axiom 3 — Local-First & Differentially Verified**: Browser-native solvers and reference oracles (`SciPy HiGHS`, `kicad-cli pcb drc`) keep proprietary recipes and PCB layouts private and reproducible.

---

## Architecture

![GPSX LAB — Deterministic Engineering Architecture](./assets/gpsx-ecosystem-architecture.svg)

---

## Open-Source Repositories

| Repository | Domain | Highlights | Stack & License |
| :--- | :--- | :--- | :--- |
| **[protoalign](https://github.com/GPSX-LAB/protoalign)** | Hardware Product Definition & Concept Alignment | Single `ProductSpec` JSON source of truth syncing Three.js 3D enclosure & exploded views, Rough.js engineering sketches, PCB spatial/clearance checks, screen UX simulator, bounded ReAct design chat, and standalone offline HTML spec export. | `TypeScript` · `MIT` |
| **[traceforge](https://github.com/GPSX-LAB/traceforge)** | KiCad 10 PCB Routing & DRC Verification (Open-Core) | Deterministic KiCad 10 `pcbnew` adapter, versioned EDA-agnostic JSON IR v1 spec (`schema_version = "1.0"`), 14-board open-source KiCad benchmark corpus, differential DRC harness (`verify-drc` vs `kicad-cli pcb drc`), and installer for the precompiled Rust routing core (`router-cli`). | `Python` · `MIT` |
| **[open-pcb-routing-benchmarks](https://github.com/GPSX-LAB/open-pcb-routing-benchmarks)** | Router-Agnostic KiCad 10 PCB Benchmarks | 14 pinned open-source KiCad boards (2L/4L/6L, `14/14` KiCad `10.0.6` Human Oracle pass), deterministic `kicad-cli pcb drc` + `99 mm` DRU canary judge, `S1`/`S2` copper stripping, JLCPCB DFM checks, and pluggable runner adapters (Oracle, FreeRouting, TraceForge, custom CLI). | `Python` · `MIT` |
| **[open-industrial-lp-benchmarks](https://github.com/GPSX-LAB/open-industrial-lp-benchmarks)** | Industrial Linear Programming Verification | Reproducible 5-industry LP benchmark suite (foundry, coal, concrete, feed, CNC) comparing SciPy HiGHS against a zero-dependency browser JS 2-Phase Simplex solver (`<= 3.39e-16` max relative objective diff), with a **[Live GitHub Pages Runner](https://gpsx-lab.github.io/open-industrial-lp-benchmarks/)**. | `JavaScript` / `Python` · `MIT` |

---

## Verified Engineering Metrics

![GPSX LAB — Verified Engineering Scope & Parity Metrics](./assets/gpsx-metrics-overview.svg)

---

## Industrial Optimization Suite (`gpsx.io`)

Client-side least-cost formulation engines for metallurgists, plant engineers, and manufacturing teams—zero server uploads, full recipe privacy, and deterministic physical safety vetoes.

| Workbench | Domain & Application | Core Solver & Constraints | Live URL |
| :--- | :--- | :--- | :--- |
| **[Foundry Charge Optimizer](https://gpsx.io/foundry/)** | Induction & EAF Foundry Melting (`GJL-250`, `GJS-500-7`, `WCB`) | Metallic charge yield, elemental recovery (`C, Si, Mn`), late ferroalloy trim (`FeSi75`, `FeMn78`), and hard vetoes on `CE%`, `S`, `P`, and tramp `Cr`. | **[gpsx.io/foundry/](https://gpsx.io/foundry/)** |
| **[Concrete Mix Optimizer](https://gpsx.io/concrete/)** | Ready-Mix Concrete Batching | Absolute-volume balance, aggregate moisture compensation, cementitious substitution (`Fly Ash`, `Slag`), and compressive strength / `W/B` gates. | **[gpsx.io/concrete/](https://gpsx.io/concrete/)** |
| **[Coal Blend Optimizer](https://gpsx.io/coal/)** | Coking & Thermal Power Plants | Multi-coal linear optimization coupling pricing with ash fusion temperature (`ST`), `SO₂` limits, alkali fouling, and coke strength (`CSR`, `M40`). | **[gpsx.io/coal/](https://gpsx.io/coal/)** |
| **[Feed Formulation Optimizer](https://gpsx.io/feed/)** | Livestock & Pet Food Manufacturing | Least-cost `NRC/AAFCO` nutritional formulation under amino acid ratios, `Ca:P` balance, mycotoxin safety caps, and inventory bounds. | **[gpsx.io/feed/](https://gpsx.io/feed/)** |
| **[CNC Cost Optimizer](https://gpsx.io/cnc/)** | Sheet Metal Nesting & CNC Machining | 2D sheet nesting with kerf/margin compensation, laser & milling feed optimization, spindle power limits, and tool-life cost minimization. | **[gpsx.io/cnc/](https://gpsx.io/cnc/)** |

---

## Connect & Commercial Inquiries

- **Official Website & Live Suite:** [https://gpsx.io](https://gpsx.io)
- **Live LP Benchmark Runner:** [gpsx-lab.github.io/open-industrial-lp-benchmarks](https://gpsx-lab.github.io/open-industrial-lp-benchmarks/)
- **Lead Architect:** [@HaipingShi](https://github.com/HaipingShi)
- **Support & Licensing:** `signal@gpsx.io` · **GPSX LAB LLC (Wyoming, USA)**
