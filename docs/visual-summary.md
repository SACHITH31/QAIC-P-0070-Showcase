# Visual summary | Faculty quick-read

**QAIC-P-0070 · GOTEI 05 · 11 December 2026**

## Objective

Study suspicious HTTP requests with classical AI and investigate whether a compact quantum classifier adds useful evidence under matched evaluation conditions.

![Current implemented local demonstration](../assets/visuals/current-system.svg)

## Where we are

![Development timeline](../assets/visuals/progress-timeline.svg)

The existing demo scores compatible requests with a trained classical model. The two reliability investigations are conditional passes: engineering and analysis were completed within scope, but independent detection effectiveness is not established.

## Evidence at a glance

![Historical development metrics and separate external WAF-selection coverage](../assets/visuals/research-evidence.svg)

Phase 03D assessed six frozen models on 130,298 WAF-selected requests across 14,962 external templates. Coverage describes agreement with the WAF-selected cohort, not confirmed malicious recall.

## Next milestone

![Planned matched classical and quantum comparison](../assets/visuals/quantum-plan.svg)

Complete the training-only compact feature study, verify small circuits on a simulator, and compare them with matched classical controls. Authorized IBM Quantum hardware access is a later dependency.

**Current decision:** keep the system monitor-only; do not claim quantum training or production protection.

[Project status](project-status.md) · [Research details](research-summary.md) · [Faculty FAQ](faq.md) · [Home](../README.md)
