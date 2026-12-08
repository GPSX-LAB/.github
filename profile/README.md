# GPSX LAB

**Deterministic Engineering Software — Hardware/EDA Tooling & Industrial Process Optimization.**

**GPSX LAB LLC** ([gpsx.io](https://gpsx.io)) builds deterministic, local-first engineering tools across two lines: **Hardware & EDA Tooling** (concept alignment, KiCad 10 PCB routing adapters, and differential DRC benchmarks) and **Industrial Process Optimization** (zero-dependency, browser-native linear programming workbenches for manufacturing).

---

## Open-Source Repositories (Hardware, EDA & Benchmarks)

| Repository | Domain | Highlights | Stack & License |
| :--- | :--- | :--- | :--- |
| **[protoalign](https://github.com/GPSX-LAB/protoalign)** | Hardware Product Definition & Concept Alignment | Single `ProductSpec` JSON source of truth syncing Three.js 3D enclosure & exploded views, Rough.js engineering sketches, PCB spatial/clearance checks, screen UX simulator, bounded ReAct design chat, and standalone offline HTML spec export. | `TypeScript` · `MIT` |
| **[traceforge](https://github.com/GPSX-LAB/traceforge)** | KiCad 10 PCB Routing & DRC Verification (Open-Core) | Deterministic KiCad 10 `pcbnew` adapter, versioned EDA-agnostic JSON IR v1 spec (`schema_version = "1.0"`), 14-board open-source KiCad benchmark corpus, differential DRC harness (`verify-drc` vs `kicad-cli pcb drc`), and installer for the precompiled Rust routing core (`router-cli`). | `Python` · `MIT` |
| **[open-industrial-lp-benchmarks](https://github.com/GPSX-LAB/open-industrial-lp-benchmarks)** | Industrial Linear Programming Verification | Reproducible 5-industry LP benchmark suite (foundry, coal, concrete, feed, CNC) comparing SciPy HiGHS against a zero-dependency browser JS 2-Phase Simplex solver (`<= 3.39e-16` max relative objective diff), with a **[Live GitHub Pages Runner](https://gpsx-lab.github.io/open-industrial-lp-benchmarks/)**. | `JavaScript` / `Python` · `MIT` |

---

## Industrial Optimization Suite (Live Web Workbenches)

Client-side least-cost formulation engines for metallurgists, plant engineers, and manufacturing teams—zero server uploads, full recipe privacy, and deterministic physical safety vetoes.

| Workbench | Domain & Application | Core Solver & Constraints | Live URL |
| :--- | :--- | :--- | :--- |
| **[Foundry Charge Optimizer](https://gpsx.io/foundry/)** | Induction & EAF Foundry Melting (`GJL-250`, `GJS-500-7`, `WCB`) | Metallic charge yield, elemental recovery (`C, Si, Mn`), late ferroalloy trim (`FeSi75`, `FeMn78`), and hard vetoes on `CE%`, `S`, `P`, and tramp `Cr`. | **[gpsx.io/foundry/](https://gpsx.io/foundry/)** |
| **[Concrete Mix Optimizer](https://gpsx.io/concrete/)** | Ready-Mix Concrete Batching | Absolute-volume balance, aggregate moisture compensation, cementitious substitution (`Fly Ash`, `Slag`), and compressive strength / `W/B` gates. | **[gpsx.io/concrete/](https://gpsx.io/concrete/)** |
| **[Coal Blend Optimizer](https://gpsx.io/coal/)** | Coking & Thermal Power Plants | Multi-coal linear optimization coupling pricing with ash fusion temperature (`ST`), `SO₂` limits, alkali fouling, and coke strength (`CSR`, `M40`). | **[gpsx.io/coal/](https://gpsx.io/coal/)** |
| **[Feed Formulation Optimizer](https://gpsx.io/feed/)** | Livestock & Pet Food Manufacturing | Least-cost `NRC/AAFCO` nutritional formulation under amino acid ratios, `Ca:P` balance, mycotoxin safety caps, and inventory bounds. | **[gpsx.io/feed/](https://gpsx.io/feed/)** |
| **[CNC Cost Optimizer](https://gpsx.io/cnc/)** | Sheet Metal Nesting & CNC Machining | 2D sheet nesting with kerf/margin compensation, laser & milling feed optimization, spindle power limits, and tool-life cost minimization. | **[gpsx.io/cnc/](https://gpsx.io/cnc/)** |

Launch the full suite at **[https://gpsx.io](https://gpsx.io)** or inspect the solver parity benchmarks in **[open-industrial-lp-benchmarks](https://github.com/GPSX-LAB/open-industrial-lp-benchmarks)**.

---

## Engineering Principles

1. **Deterministic Math First, AI at the Edges:** Solvers, DRC kernels, and geometry checks execute deterministically; LLMs are strictly bounded to unstructured parsing, design exploration, and diagnostic explanations.
2. **Versioned Contract Boundaries:** Single source-of-truth schemas (`ProductSpec` JSON in ProtoAlign, JSON IR v1 in TraceForge, standard LP JSON matrices in Benchmarks) decouple UI, verification, and solver engines.
3. **Local-First & Auditable:** Browser-native execution and differential verification harnesses (`SciPy HiGHS`, `kicad-cli pcb drc`) keep proprietary recipes and PCB layouts private and reproducible.

---

## Connect & Commercial Inquiries

- **Official Website & Live Suite:** [https://gpsx.io](https://gpsx.io)
- **Live LP Benchmark Runner:** [gpsx-lab.github.io/open-industrial-lp-benchmarks](https://gpsx-lab.github.io/open-industrial-lp-benchmarks/)
- **Lead Architect:** [@HaipingShi](https://github.com/HaipingShi)
- **Support & Licensing:** `signal@gpsx.io` · **GPSX LAB LLC (Wyoming, USA)**
