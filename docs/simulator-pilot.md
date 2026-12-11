# Phase 04 | CPU quantum simulator pilot

**Research snapshot: 11 December 2026 · Engineering pilot complete · Scientific evidence limited**

## What was implemented

The compact feature study and four-qubit circuit validation led to a genuine CPU-simulated quantum fidelity classifier. One real rotation was completed using disjoint fit, calibration and assessment groups of 64, 32 and 32 templates. All three compared models received identical encoded inputs. The assessment contained 16 normal and 16 attack-labelled templates.

![Matched simulator evidence and optimization benchmark](../assets/visuals/simulator-results.svg)

## Matched detection results

| Model | Average precision | ROC-AUC | Attack recall | Observed false positives |
|---|---:|---:|---:|---:|
| Classical linear | 97.60% | 96.29% | 31.25% (5/16) | 0/16 |
| Classical RBF | 98.10% | 97.46% | 0% (0/16) | 0/16 |
| Exact quantum fidelity SVC | 98.10% | 97.46% | 0% (0/16) | 0/16 |

AP and ROC-AUC describe ranking, not accuracy or the fraction of attacks flagged at a particular cutoff. The frozen cutoffs were not retuned on assessment. With only 16 normal templates, zero observed false positives cannot establish a low population false-positive rate. No quantum advantage was demonstrated.

Quantum classifier fitting took 74.25 ms; assessment of 32 rows took 7.11 ms, excluding earlier pipeline stages. Peak quantum worker RSS was 192.4 MiB.

## State-reuse benchmark

A separate benchmark used the same 16 real fit rows and two inference rows in both paths, with nine inference repetitions. Kernels and scores agreed within absolute tolerance 1e-10.

| Metric | Uncached reference | Cached |
|---|---:|---:|
| Kernel and benchmark fit | 388.07 ms | 6.88 ms |
| Median two-row inference | 35.302 ms | 0.193 ms |
| p95 two-row inference | 41.751 ms | 0.860 ms |
| Circuit evaluations | 1,088 | 17 |
| Encoded-state cache hit rate | 0% | 90.45% |

Median latency was 183.2× faster on this repeated workload, compared with a reference recomputing both states for every pair. This is an optimization of ideal CPU simulation, not a hardware quantum speedup or general latency guarantee.

## What is still unresolved?

- Compact feature adequacy after clipping.
- Reliable low-FPR calibration and attack detection across additional disjoint template rotations.
- Independent benign and attack-labelled evidence.
- Physical hardware behavior, quantum advantage and hybrid inference feasibility.

The original final holdout remained locked. Twelve targeted regression tests and dependency checks passed in the reported pilot; this public documentation update did not rerun experiments.

The quantum classifier is offline research only. The local three-website demonstration still uses its existing classical model and remains monitor-only. No physical hardware jobs were run.

[Research summary](research-summary.md) · [Roadmap](roadmap.md) · [Home](../README.md)
