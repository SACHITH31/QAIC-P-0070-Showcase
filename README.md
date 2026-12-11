# QAIC-P-0070 | Project Showcase

![QAIC-P-0070 — academic research showcase. Classical demo and simulator pilot completed within scope.](assets/visuals/cover.svg)

**Quantum-Enhanced Intrusion and Malware Anomaly Detection**  
Team GOTEI 05 · Academic research prototype · Progress snapshot: **11 December 2026**

[Project status](docs/project-status.md) · [Visual summary](docs/visual-summary.md) · [Research results](docs/research-summary.md) · [Screenshots](screenshots/README.md) · [Faculty FAQ](docs/faq.md)

## The project in one minute

A web application receives ordinary requests and potentially suspicious requests. We are investigating how classical machine learning can identify suspicious patterns and whether quantum machine learning can improve a future hybrid approach.

**What works today:** a local storefront, a controlled request-testing lab, a security dashboard and an actual trained classical model connected to the shared backend. A separate four-qubit CPU simulator pilot has now trained and evaluated a quantum fidelity classifier alongside matched classical models. The pilot is complete within one real rotation; detection reliability is unresolved.

![Current implemented demonstration: storefront and lab feed a local API, classical scoring and OBSIDIAN monitoring.](assets/visuals/current-system.svg)

## Current progress

| Completed within scope | Ongoing | Planned |
|---|---|---|
| Primary dataset preparation | Reliability research planning | Expanded grouped simulator evaluation |
| Classical AI implementation | Faculty review | Independent benign and attack evidence |
| Three local interfaces and backend |  | Authorized hardware validation, if justified |
| Phase 03 diagnostic studies (conditional passes) |  | Hybrid policy and validated enforcement |
| Phase 04A–04E simulator pilot (one real rotation) |  | Final independent evaluation |

| Research and demo evidence | Result |
|---|---:|
| Original primary dataset records | 108,883 |
| Prepared training rows | 17,762 |
| External WAF-selected requests evaluated | 130,298 |
| External observed request templates | 14,962 |
| Frozen models assessed externally | 6 |
| Python regression tests passed at Phase 03D | 49 |
| Primary UI pages reviewed at four viewport sizes | 16 |

These are historical research and engineering counts, not a percentage of project completion. Read the [research summary](docs/research-summary.md) for the evaluation scope and limitations.

## Latest milestone — CPU quantum simulator pilot

![One-rotation matched comparison and repeated-workload optimization](assets/visuals/simulator-results.svg)

The four simulated qubits were executed on a conventional CPU. Average precision was 98.10% for both the RBF and quantum fidelity classifiers, but each detected **0 of 16 attack-labelled assessment templates** at its frozen cutoff. Linear detected 5 of 16. The repeated two-row simulator benchmark improved median latency from 35.302 ms to 0.193 ms through state reuse; this is not a hardware quantum speedup.

[Read the simulator pilot report](docs/simulator-pilot.md) for scope, metrics and limitations.

## Explore the demonstration

| FORM & CIRCUIT | SIGNAL LAB | OBSIDIAN |
|---|---|---|
| [![Storefront](screenshots/form-and-circuit/home.png)](screenshots/form-and-circuit/home.png) | [![Request testing workspace](screenshots/signal-lab/workspace.png)](screenshots/signal-lab/workspace.png) | [![Monitoring dashboard](screenshots/obsidian/overview.png)](screenshots/obsidian/overview.png) |
| Ordinary browsing and simulated shopping | Controlled normal requests against the local demo | Request observations and classical research evidence |

These are real historical browser captures, not live websites. [Open all six reviewed screenshots](screenshots/README.md).

## Start here for faculty review

| Page | What it explains |
|---|---|
| [Visual summary](docs/visual-summary.md) | One-page explanation with diagrams |
| [Project status](docs/project-status.md) | Completed, ongoing and pending milestones |
| [Development timeline](docs/timeline.md) | Phase-by-phase progress |
| [Architecture](docs/architecture.md) | Current data flow and proposed quantum research |
| [Research summary](docs/research-summary.md) | Dataset evidence, model metrics and limitations |
| [Simulator pilot](docs/simulator-pilot.md) | Actual four-qubit model results and CPU optimization |
| [Demonstration guide](docs/demo-guide.md) | How to present the three websites |
| [Frequently asked questions](docs/faq.md) | Concise answers for faculty |
| [Roadmap](docs/roadmap.md) | Upcoming research and IBM Quantum access |
| [Screenshot gallery](screenshots/README.md) | Selected desktop and mobile captures |

## Technology overview

React · TypeScript · Python · FastAPI · scikit-learn · Jupyter · Git/GitHub. Qiskit and Aer were used for verified CPU simulator experiments. No physical hardware jobs were run.

## Research boundary

This is a monitor-only HTTP research prototype, not a deployed security product. External false-positive rates and verified malicious recall remain unresolved. Malware-file detection, automatic blocking, quantum advantage and physical quantum results have not been demonstrated.

This documentation-only public showcase excludes software source, raw datasets, model artifacts, credentials, individual request records and unpublished implementation details. No open-source software license is granted here; linked datasets retain their publisher terms. Academic/organizer publication requirements remain to be confirmed.
