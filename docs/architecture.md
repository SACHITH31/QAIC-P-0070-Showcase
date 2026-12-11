# High-level architecture

## Implemented local demonstration

```mermaid
flowchart LR
    A[FORM & CIRCUIT storefront] --> C[Shared local API]
    B[SIGNAL LAB normal scenarios] --> C
    C --> D[HTTP feature representation]
    D --> E[Classical research model]
    E --> F[Sanitized monitoring events]
    C --> F
    F --> G[OBSIDIAN dashboard]
```

The storefront and testing lab are separate interfaces. Both use the shared local service. The dashboard observes events and displays classical model research information. The service operates in monitor-only mode and is not a production security gateway.

Technology categories: React and TypeScript interfaces, a Python/FastAPI backend, scikit-learn classical models and Jupyter research notebooks.

## Offline research

```mermaid
flowchart LR
    A[Authorized datasets] --> B[Prepare and group]
    B --> C[Training and calibration]
    C --> D[Separate assessment]
    B --> E[Locked final test]
    D --> F[Aggregate research evidence]
```

The original final test stays isolated. External datasets are offline diagnostic inputs, never replayed against real sites.

## Planned quantum comparison

```mermaid
flowchart LR
    A[Prepared compact features] --> B[Matched classical controls]
    A --> C[Planned quantum simulator]
    B --> D[Comparative research evaluation]
    C --> D
    D --> E[Future hybrid design if supported]
```

The proposed quantum work uses a small circuit and matched evaluation conditions. No trained quantum model, hardware result, automatic enforcement or quantum advantage is claimed.

[Current status](project-status.md) · [Home](../README.md)
