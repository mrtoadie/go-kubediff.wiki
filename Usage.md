# Usage

```text
kubediff snapshot [flags]        capture all resources (JSON + Markdown)
kubediff diff [flags] [old new]  compare two snapshots, field-precise
kubediff timeline [flags]        object counts across your snapshots
kubediff -version                print version
```

## Storage

Snapshots and HTML reports live in a per-context directory:

```
~/kubetools/kubediff/<context>/
```

Created on first write. `$KUBEDIFF_HOME` overrides the root (`KUBEDIFF_HOME=/tmp/kd kubediff snapshot`). The context name is sanitized for folder names (colons, slashes and dots become dashes).

```
snap-<context>-<timestamp>.json    normalized snapshot
snap-<context>-<timestamp>.md      inventory report
report-<context>-<timestamp>.html  diff report   (diff -html)
timeline-<context>-<timestamp>.html count matrix (timeline -html)
```

## snapshot

| Flag                               | Meaning                                                    |
| ---------------------------------- | ---------------------------------------------------------- |
| `-kinds deployments,services`      | kinds to capture; default: all supported                   |
| `-exclude kube-system,kube-public` | namespaces to skip                                         |
| `-out file`                        | custom output path (default: inside the context directory) |

```bash
kubediff snapshot
kubediff snapshot -kinds deployments,services
kubediff snapshot -exclude kube-system,kube-public,kube-node-lease
```

With `-out`, the Markdown file sits next to the JSON file.

## diff

No arguments: compares the two newest snapshots of the selected context (default: the context with the newest snapshot). Two files: compares `old` against `new`.

| Flag                            | Meaning                                                                |
| ------------------------------- | ---------------------------------------------------------------------- |
| `-md`                           | render as Markdown on stdout                                           |
| `-html`                         | write a standalone HTML report into the context dir, print its path    |
| `-open`                         | open the HTML output in the browser (`$KUBEDIFF_OPEN=1` does the same) |
| `-context minikube`             | pick a stored context explicitly                                       |
| `-kind deployments,services`    | restrict the diff to these kinds                                       |
| `-namespace monitoring,default` | restrict the diff to these namespaces                                  |

```bash
kubediff diff
kubediff diff -context minikube -md > report.md
kubediff diff -html -open
kubediff diff -namespace monitoring -kind deployments
```

`diff -html` writes `~/kubetools/kubediff/<context>/report-<context>-<timestamp>.html` and prints the path — the report is self-contained (inline CSS, no JS, no external assets).

Exits **non-zero when there are differences** — fits straight into cron or CI.

> ⚠️ Put flags **before** file names: `kubediff diff -namespace x old.json new.json`. Go's `flag` package stops at the first non-flag argument.

## timeline

| Flag                | Meaning                                                          |
| ------------------- | ---------------------------------------------------------------- |
| `-last 10`          | how many snapshots to include (fewer existing snapshots is fine) |
| `-context minikube` | pick a stored context explicitly                                 |
| `-html`             | write the matrix as a standalone HTML page into the context dir  |
| `-open`             | open the HTML output in the browser                              |

```bash
kubediff timeline -last 5
kubediff timeline -html -open
```

## daily driver

```bash
kubediff snapshot -exclude kube-system   # via cron or systemd timer
kubediff diff                            # in the morning: what happened overnight?
kubediff diff -html                      # keep a report of it
kubediff timeline -html                  # how the object count moved
```

## Supported kinds

`namespaces`, `deployments`, `statefulsets`, `daemonsets`, `services`, `ingresses`, `configmaps`, `horizontalpodautoscalers`, `poddisruptionbudgets`

`namespaces` is cluster-scoped — it shows up with a bare name (no `namespace/` prefix).
