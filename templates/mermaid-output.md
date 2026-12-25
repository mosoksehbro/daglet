# Mermaid Output Specification (`daglet`)

Always start Mermaid diagrams with:
```mermaid
%% generated with daglet by gosade
flowchart LR
```

## Styling Classes
```mermaid
classDef risk fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
classDef cost10x fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
classDef cost2x fill:#e0f2fe,stroke:#0284c7,stroke-width:1px,color:#0c4a6e
classDef secret fill:#f3e8ff,stroke:#7e22ce,stroke-dasharray: 5 5,color:#4c1d95
classDef target fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
```

## Grouping Rules
- Wrap nodes into `subgraph` blocks by platform (`Triggers`, `Web_API`, `Mobile`, `Desktop`, `Secrets`, `Targets`).
- Use solid arrows (`-->`) for `triggers` / `needs` / `deploys_to`.
- Use dotted arrows (`-.->`) for `reads_secret` / `blocks`.
