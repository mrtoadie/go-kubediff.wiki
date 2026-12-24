# Diffing

## Matching

Objects are matched per kind by `namespace/name` (cluster-scoped by bare
name): objects present on one side only are **added** / **removed**,
objects present in both get a recursive field walk.

```
\~ deployment/monitoring/grafana spec.replicas: 2 -> 3
```

## Normalization — why the diff is quiet

Volatile fields are stripped from every snapshot, so an untouched cluster
diffs to **zero changes**:

- `status`
- `metadata.resourceVersion`, `uid`, `creationTimestamp`,
  `managedFields`, `generation`, `selfLink`
- `kubectl.kubernetes.io/last-applied-configuration`

## Named slices

- If _every_ element of a slice is a map with a unique, non-empty `name`
  field, elements are matched by name and walked per element
  (`containers`, `initContainers`, `env`, `volumeMounts`, …):

```
spec.template.spec.containers\[web].image: "nginx:1.25" -> "nginx:1.26"
```

- Everything else (`args`, `ports`, …) is compared wholesale — one entry
  instead of twelve fragmented lines.

## Filters

`-kind` and `-namespace` narrow the object sets _before_ diffing, so
added / removed / changed stay consistent. A cluster-scoped `namespaces`
object passes a namespace filter when its own name matches — so
`kubediff diff -namespace test3` also reports the namespace itself being
deleted.

## Contexts and storage

Snapshots live per context in `~/kubetools/kubediff/<context>/`. With no
arguments, `diff` reads the two newest snapshots of the selected context
(default: the context with the newest snapshot; `-context <name>` picks
one explicitly). Two explicit files from different contexts produce a
warning at the top of the report.

## Report formats

| Flag          | Output                                      |
| ------------- | ------------------------------------------- |
| (none)        | colored terminal output via tabwriter       |
| `-md`         | Markdown on stdout (wikis, incident logs)   |
| `-html`       | self-contained HTML file in the context dir |
| `-html -open` | same, plus opened in the browser            |

The HTML report mirrors the terminal structure: one card per kind, green
`+` / red `-` / blue `~` rows, and `<details>` blocks with dot-joined
field changes. No JavaScript, no external resources. `timeline -html`
renders the object-count matrix with the same page shell.

## Exit code

Non-zero when the report has changes, zero when the snapshots are
identical.
