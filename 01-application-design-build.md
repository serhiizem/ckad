# Domain 1: Application Design and Build

[← Back to index](README.md)

> Define, build and modify container images; choose workload resources (Deployments, CronJobs, ...); multi-container Pod patterns (sidecar, init); persistent and ephemeral volumes.

## Contents

- [Container Images](#container-images)
- [Workload Resources](#workload-resources)
- [Jobs and CronJobs](#jobs-and-cronjobs)
- [Multi-container Pods](#multi-container-pods)
- [Init Containers](#init-containers)
- [Volumes](#volumes)
- [Persistent Volumes and Claims](#persistent-volumes-and-claims)

## Container Images

<!-- entries -->

## Workload Resources

<!-- entries -->

### Create a Pod with custom terminationGracePeriodSeconds and imagePullPolicy

```bash
k config use-context moon                        # FIRST: switch to the context the task names
k run pod1 --image=nginx:alpine --dry-run=client -o yaml > pod.yaml
vim pod.yaml                                     # add the two fields (see below)
k apply -f pod.yaml
k get pods -o wide
```

```yaml
spec:
  terminationGracePeriodSeconds: 5   # Pod level (sibling of containers)
  containers:
  - image: nginx:alpine
    name: pod1
    imagePullPolicy: Always          # container level
```

- **What:** generates a Pod skeleton without creating it, adds two fields, then creates it.
- **Why:** `kubectl run` has no flag for `terminationGracePeriodSeconds`, so generating YAML and editing it is the fastest path. Piping to `| yq` first gives a quick colored preview.
- **Gotcha:** `k run --image=...` without a name fails. The Pod name comes right after `run`.
- **Gotcha:** I applied in the wrong context first and only then ran `use-context moon`, so a stray `pod1` was left in the old context. Switch context before you create anything. Every exam task starts with a context command.
- **Gotcha:** `terminationGracePeriodSeconds` goes under `spec`. `imagePullPolicy` goes under each container. Putting them at the wrong level gives a validation error ("unknown field").
- **Tip:** `k run pod1 --image=nginx:alpine --image-pull-policy=Always $do` sets the pull policy without vim. Only the grace period then needs a manual edit.
- **Manifest:** [manifests/01-design-build/pod1-grace-pullpolicy.yaml](manifests/01-design-build/pod1-grace-pullpolicy.yaml)
- **Docs:** https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination · https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy

## Jobs and CronJobs

<!-- entries -->

## Multi-container Pods

<!-- entries -->

## Init Containers

<!-- entries -->

## Volumes

<!-- entries -->

## Persistent Volumes and Claims

<!-- entries -->

