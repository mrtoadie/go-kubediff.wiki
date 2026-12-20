# Usage

```text
kubediff snapshot [flags]        capture all resources (JSON + Markdown)
kubediff diff [flags] [old new]  compare two snapshots, field-precise
kubediff timeline [flags]        object counts across your snapshots
kubediff -version                print version
```

## snapshot

| Flag                               | Meaning                                  |
| ---------------------------------- | ---------------------------------------- |
| `-kinds deployments,services`      | kinds to capture; default: all supported |
| `-exclude kube-system,kube-public` | namespaces to skip                       |
| `-out file`                        | custom output path                       |

The cluster context is part of the file name, so snapshots from different clusters can share one directory.

```bash
kubediff snapshot
kubediff snapshot -kinds deployments,services
kubediff snapshot -exclude kube-system,kube-public,kube-node-lease
```

## diff

No arguments: compares the two newest snapshots of the **same cluster context**. Two files: compares `old` against `new`.

| Flag                            | Meaning                                |
| ------------------------------- | -------------------------------------- |
| `-md`                           | render as Markdown instead of terminal |
| `-kind deployments,services`    | restrict the diff to these kinds       |
| `-namespace monitoring,default` | restrict the diff to these namespaces  |

```bash
kubediff diff
kubediff diff -namespace monitoring -kind deployments
kubediff diff -md > report.md
```

Exits **non-zero when there are differences** — fits straight into cron or CI.

> ⚠️ Put flags **before** file names: `kubediff diff -namespace x old.json new.json`. Go's `flag` package stops at the first non-flag argument.

## timeline

| Flag       | Meaning                       |
| ---------- | ----------------------------- |
| `-last 10` | how many snapshots to include |

```bash
kubediff timeline -last 5
```

## daily driver

```bash
kubediff snapshot -exclude kube-system   # via cron or systemd timer
kubediff diff                            # in the morning: what happened overnight?
```

## Supported kinds

`namespaces`, `deployments`, `statefulsets`, `daemonsets`, `services`, `ingresses`, `configmaps`, `horizontalpodautoscalers`, `poddisruptionbudgets`

`namespaces` is cluster-scoped — it shows up with a bare name (no `namespace/` prefix).
