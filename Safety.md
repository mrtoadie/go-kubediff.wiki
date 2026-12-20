# Safety

## Read-only

go-kubediff talks to the Kubernetes API with `get`/`list` requests only —
it never creates, patches or deletes anything.

## Local only

Snapshots are written to your working directory as JSON and Markdown.
Nothing is sent anywhere: no telemetry, no analytics, no cloud. The only
network traffic is your kube-apiserver.

## No secrets

`secrets` is not among the supported kinds. Snapshot files are safe to
keep in a cache directory, commit to a repo, or paste into an issue.
`-exclude` skips whole namespaces at capture time if you need to trim
further.

## Context warning

A diff across different cluster contexts starts with an explicit warning
before you trust the result.
