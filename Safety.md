# Safety

## Read-only by design

go-kubediff talks to the Kubernetes API with `get`/`list` requests only.
It never creates, patches or deletes any resource.

## Local storage only

Snapshots are written to your working directory as JSON and Markdown.
Nothing is sent anywhere: no telemetry, no analytics, no phone-home, no
cloud. The only network traffic is the conversation with your
kube-apiserver.

## No secrets in snapshots

`secrets` is not among the supported kinds. Snapshot files are meant to
be harmless — you can keep them in a cache directory, commit them to a
repo, or paste them into an issue without a second thought.

If you need to trim further, `-exclude` skips whole namespaces at capture
time.

## Context warning

If a diff compares snapshots taken from different cluster contexts, the
report starts with an explicit warning before you trust the result.
