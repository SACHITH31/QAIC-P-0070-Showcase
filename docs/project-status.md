# Current project status

**Snapshot: 11 December 2026**

The project investigates HTTP request-level intrusion detection and a classical–quantum research comparison. Its working demonstration is local and monitor-only.

![Milestone timeline](../assets/visuals/progress-timeline.svg)

## Completed within scope

| Workstream | Evidence |
|---|---|
| Research foundation | CPU-first environment, versioned project and evaluation plan |
| Dataset preparation | Verified ModSec-WP v2; grouped training/development partitions |
| Classical modelling | Multiple fitted and compared models; actual model integrated with the demo |
| Three websites | Storefront, controlled testing lab, monitoring and research dashboard |
| Backend integration | Real local request events and measured classical inference |
| Phase 03C internal diagnostic | Conditional pass; threshold reliability unresolved |
| Phase 03D external diagnostic | Conditional pass; 130,298 WAF-selected requests, six frozen models |
| Engineering verification | 49 Python tests, TypeScript and all three builds passed at Phase 03D |

The UI review covered 16 primary pages at four viewport sizes. These are reported historical checks, not a new execution for this showcase.

## Phase 04 — simulator pilot completed within scope

| Subphase | Status | Evidence |
|---|---|---|
| 04A | Conditional pass | Four-dimensional representation selected; clipping and predictive adequacy unresolved |
| 04B | Engineering pass | Four-qubit circuit and CPU fidelity validation |
| 04C | One real rotation completed | Actual quantum fidelity SVC trained |
| 04D | One matched comparison completed | Same angles and disjoint template groups for all three models |
| 04E | Benchmark pass | Cached and uncached real-sample results agreed within numerical tolerance |

![Matched pilot results and CPU simulator benchmark](../assets/visuals/simulator-results.svg)

The quantum model had 98.10% average precision but zero attack recall at its frozen cutoff. This is a completed engineering pilot, not a validated intrusion detector. See the [simulator pilot report](simulator-pilot.md).

## Next research

Preregister additional grouped rotations, measure uncertainty and obtain independent benign and attack evidence. Independent normal-traffic evidence and reliable low-false-positive operation remain unresolved.

## Pending

Expanded simulator evaluation, calibration reliability, possible hybrid integration, authorized hardware validation, and final independent evaluation. Automatic enforcement is not approved. Malware-file analysis is outside the implemented HTTP research scope.

## Faculty review

The [visual summary](visual-summary.md) explains the project in diagrams; the [demo guide](demo-guide.md) walks through the interfaces, and the [research summary](research-summary.md) explains the actual results.

[Detailed timeline](timeline.md) · [Roadmap](roadmap.md) · [Home](../README.md)
