# Design Notes

## Dynamic client, no boilerplate

One generic `List` call per kind through `k8s.io/client-go/dynamic` — no
generated clients, no informers, no caches. Small code, one query per
kind, version-tolerant.

## Same kubeconfig rules as kubectl

Honors `$KUBECONFIG` and the current context, so tooling composes
naturally: switch context, snapshot, switch back.

## Stable output

Kinds are sorted alphabetically, objects by namespace/name, map keys
before walking. Snapshots diff cleanly and reports read the same way
every time.

## Filters happen before diffing

`-kind` and `-namespace` are applied to the object sets inside the diff,
not to the rendered output — so the summary counts always describe
exactly what is shown.

## Snapshots are plain JSON

A snapshot is a small JSON document:

- `taken_at`, `context`, `excluded_namespaces`
- `resources`, keyed by kind name
- each entry: `namespace`, `name`, and the normalized `object`

Because it is plain JSON, snapshots are readable, diffable with ordinary
tools, and easy to archive.

## Secrets are not captured

Secrets are deliberately absent from the supported kinds. Snapshot files
are meant to be harmless — see [Safety](Safety).
