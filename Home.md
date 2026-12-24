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

## More

- [Usage](Usage) — commands, flags, examples
- [Diffing](Diffing) — how the comparison works
- [Safety](Safety) — read-only, local-only, no secrets

Source: [github.com/mrtoadie/go-kubediff](https://github.com/mrtoadie/go-kubediff)
