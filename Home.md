# go-kubediff

**What changed in my cluster?**

_kubediff_ captures point-in-time snapshots of your Kubernetes resources
and compares them field by field — so you can answer questions like
_"what did I change since last week?"_, _"what drifted after the node
reboot?"_ or _"what did that Helm upgrade actually touch?"_ instead of
scrolling through `kubectl get all`.

Built in the same spirit as
[go-clustercheck](https://github.com/mrtoadie/go-clustercheck): audit
says *how healthy is my cluster*, kubediff says *what changed inside it*.

## Quick start

```bash
# install (Arch)
yay -S kubediff

# take a snapshot
kubediff snapshot

# change something, take another one
kubediff snapshot

# see what changed
kubediff diff
