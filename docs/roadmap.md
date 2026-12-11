# Research roadmap

## Completed simulator checkpoint

Phase 04A–04E is complete within one real assessment rotation. Feature preparation received a conditional pass, circuit validation and the CPU benchmark passed, and an exact four-qubit fidelity classifier was trained and compared with classical controls.

![Completed simulator research flow](../assets/visuals/quantum-plan.svg)

[View measured pilot results](simulator-pilot.md). Quantum and RBF recall were both 0% at the frozen cutoffs. No quantum advantage or reliable population FPR was established.

## Proposed next research milestones

| Milestone | Goal | Evidence required |
|---|---|---|
| 04F — Expanded evaluation | Preregister additional grouped rotations | Disjoint roles, matched controls, paired uncertainty and template coverage |
| 04G — Reliability | Investigate input saturation and calibration using training/calibration only | Independently assessed recall and false-positive uncertainty |
| 04H — Simulator assessment | Review the complete evidence | Transparent conclusions, resource cost and remaining limitations |
| Later hardware evaluation | Authorized IBM Quantum resources if scientifically justified | Faculty-approved access and documented hardware results |
| Later hybrid research | Investigate selective quantum analysis if supported | End-to-end evidence and validated decision policy |
| Final independent evaluation | Assess independently labelled benign and attack traffic | Sufficient distinct templates; no leakage or threshold retuning on assessment |

The proposed milestone labels are planning targets, not completed experiments.

## IBM Quantum

Initial experiments were completed on a four-qubit CPU simulator. Physical hardware is deferred until authorized access and a justified experiment plan are available. Faculty guidance is needed on the authorized instance, available usage and project requirements. No credentials or account information belong in this showcase.

## Safeguards

External normal-traffic false-positive rates and independently verified malicious recall remain unavailable. Repeated templates, feature clipping and WAF-derived labels limit generalization. The final holdout remains locked. No quantum advantage, malware-file analysis or automatic blocking has been established. The local system remains monitor-only.

[Current status](project-status.md) · [Architecture](architecture.md) · [Home](../README.md)
