# Current project status

**As of 11 December 2026**

## Objective

Investigate classical and quantum-enhanced detection of suspicious HTTP request patterns. Build a controlled demonstration and compare candidate models using reproducible evaluation rather than relying on accuracy alone.

## Work completed

| Phase | Work | Outcome |
|---|---|---|
| Foundation | Project structure, Python environment and evaluation plan | Ready for research |
| 02–02C | Dataset ingestion, preparation and primary dataset verification | ModSec-WP v2 adopted; grouped partitions established |
| 03 | Classical baseline models and evaluation | Trained and compared multiple models |
| 03B | Richer request features and classical comparison | Improved development precision; recall remained limited |
| UI-01/UI-01B | Three websites and shared backend | Verified local demonstration with real request events and model inference |
| 03C | Internal reliability assessment | Conditional pass; threshold stability unresolved |
| 03D | Frozen-model external diagnostic | Conditional pass; evaluated 130,298 WAF-selected requests |
| 04A | Quantum input feature preparation | In progress; no completed result yet |

At the Phase 03D checkpoint, 49 Python regression tests, TypeScript checks and three frontend builds were reported as passing. The earlier UI review covered 16 primary pages at four viewport sizes. These are historical engineering results, not a fresh test run for this showcase.

## What can be demonstrated today

A local storefront produces ordinary application requests. A controlled lab runs approved normal-traffic scenarios. A shared backend applies an existing trained classical model and retains sanitized local event information. The dashboard displays these events, measured inference timing and research summaries.

The Quantum Lab is an educational illustration. The prototype does not yet run a trained quantum model or automatically block attacks.

## Current research question

Can a compact input representation support a fair classical-versus-quantum comparison? The current feature-preparation study is investigating this. A four-qubit simulator is the proposed initial experiment platform, with hardware evaluation subject to authorization.

[Research summary](research-summary.md) · [Demonstration guide](demo-guide.md) · [Roadmap](roadmap.md) · [Home](../README.md)
