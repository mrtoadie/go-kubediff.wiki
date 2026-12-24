# go-kubediff

**What changed in my cluster?**

_kubediff_ captures point-in-time snapshots of your Kubernetes resources
and compares them field by field — so you can answer _"what did I change
since last week?"_, _"what drifted after the node reboot?"_ or _"what did
that Helm upgrade actually touch?"_ instead of scrolling through
`kubectl get all`.

[go-clustercheck](https://github.com/mrtoadie/go-clustercheck) tells you
_how healthy_ your cluster is — kubediff tells you _what changed inside
it_.

## Quick start

```bash
yay -S kubediff          # Arch (or grab a release binary)

kubediff snapshot        # take a baseline
# ... change something ...
kubediff snapshot        # take another
kubediff diff            # see what changed
kubediff diff -html      # same diff as a standalone HTML report
kubediff timeline -html  # object counts over time as an HTML page
```

Snapshots and reports are stored per cluster context:

```
~/kubetools/kubediff/
└── minikube/
    ├── snap-minikube-20261130-221500.json
    ├── snap-minikube-20261130-221500.md
    ├── report-minikube-20261201-090012.html
    └── timeline-minikube-20261224-101500.html
```

Override the root with `$KUBEDIFF_HOME`; set `$KUBEDIFF_OPEN=1` to open HTML output in the browser by default.

## How it works

```mermaid
flowchart LR
    API["kube-apiserver<br/>get / list only"]

    subgraph SNAP["kubediff snapshot"]
        COL["collect<br/>dynamic client"] --> NRM["normalize<br/>strip volatile fields"]
    end

    subgraph STORE["~/kubetools/kubediff/context/"]
        JSON[("snap-json")]
        MD["snap-md"]
    end

    subgraph REPORT["kubediff diff / timeline"]
        DIFF["diff<br/>field-precise walk"]
        TL["timeline<br/>counts per kind"]
    end

    subgraph OUT["output"]
        TERM["terminal"]
        RMD["markdown -md"]
        HTML["HTML -html"]
    end

    API --> COL
    COL --> NRM
    NRM --> JSON
    NRM --> MD
    JSON --> DIFF
    JSON --> TL
    DIFF --> TERM
    DIFF --> RMD
    DIFF --> HTML
    TL --> HTML

    classDef node fill:#161b22,stroke:#30363d,color:#e6edf3;
    classDef store fill:#0d1117,stroke:#58a6ff,color:#e6edf3;
    class API,COL,NRM,DIFF,TL,TERM,RMD,HTML node;
    class JSON,MD store;
```

The only conversation with the cluster happens in snapshot. Everything afterwards reads from the context directory — diffing and the timeline never touch the API again.

## More

- [Usage](Usage) — commands, flags, examples
- [Diffing](Diffing) — how the comparison works
- [Safety](Safety) — read-only, local-only, no secrets

Source: [github.com/mrtoadie/go-kubediff](https://github.com/mrtoadie/go-kubediff)

```

```
