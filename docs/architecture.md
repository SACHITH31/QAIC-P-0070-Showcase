# System architecture

## 1. The implemented system

![Current local demonstration architecture](../assets/visuals/current-system.svg)

- FORM & CIRCUIT produces ordinary browsing and simulated shopping activity.
- SIGNAL LAB runs approved, bounded normal-traffic scenarios against the local demonstration.
- A shared local FastAPI service processes requests and extracts compatible features for an existing classical research model.
- OBSIDIAN displays sanitized local events, model research scores and aggregate results.

The two input applications are separate, not sequential. The dashboard observes events rather than making automatic enforcement decisions. The system is not a production reverse-proxy gateway.

### Technologies

| Layer | Technology |
|---|---|
| Interfaces | React, TypeScript, Vite |
| Local service | Python, FastAPI |
| Classical research | scikit-learn |
| Research visualization | Jupyter |
| Planned quantum research | Qiskit-based simulator and authorized hardware evaluation |

## 2. Offline research workflow

```mermaid
flowchart TD
    A["Authorized HTTP datasets"] --> B["Prepare and group requests"]
    B --> C["Training and calibration"]
    B --> L["Locked final test"]
    C --> D["Separate development assessment"]
    D --> E["Aggregate research evidence"]
    E --> F["Compare compact feature representations"]
```

Data used for model fitting must be separate from its own assessment. External request archives are offline diagnostic inputs, never replayed against real sites. The original final test stays isolated.

## 3. Proposed quantum research

![Planned matched classical–quantum comparison](../assets/visuals/quantum-plan.svg)

The goal is to investigate whether a small quantum model adds measurable value against matched classical controls using the same eligible data, comparable inputs and evaluation conditions. Simulator experiments come first. Physical hardware validation requires authorized access and is a separate research stage.

This is a proposed architecture; the quantum model and hybrid policy are not implemented or validated.

[Visual summary](visual-summary.md) · [Roadmap](roadmap.md) · [Home](../README.md)
