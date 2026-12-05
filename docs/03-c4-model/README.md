# C4 model

The C4 model shows the architecture as a set of maps at different zoom levels, from the whole system down to its parts. These pages use the same names for the same things, and [arc42](../02-arc42/README.md) and the [RTM](../05-rtm/README.md) link here instead of repeating the diagrams.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The study guide as one box, its users and the external systems it touches | Everyone |
| 2 | [Container](02-container.md) | The runnable or stored parts: the web app, the browser's local storage, the deploy pipeline | Technical readers |
| 3 | [Component](03-component.md) | The parts inside the Web App container | Developers |
| 4 | [Code](04-code.md) | Classes or entities of one component, where it helps | Developers |
| + | [Deployment](05-deployment.md) | Where the containers run | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b><br/>[Person]"])
    s["<b>Software system</b><br/>[Software System]"]
    c["<b>Container</b><br/>[Container]"]
    k["<b>Component</b><br/>[Component]"]
    x["<b>External system</b><br/>[External System]"]
    d[("<b>Data store</b><br/>[Container]")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow has a label: a verb phrase and the protocol or technology.
3. Every diagram has a heading that gives its level and scope.
4. A diagram shows at most about 15 to 20 elements.
5. Names are the same on every page (see the names list in [01-system-context.md](01-system-context.md)).
6. Only what exists in the code or configuration is drawn. An arrow that is platform behaviour, such as the browser running the script, is marked `(inferred)`.

**Evidence:** `index.html`, `assets/js/`, `.github/workflows/deploy-pages.yml`, `README.md`
