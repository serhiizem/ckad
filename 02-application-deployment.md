# Domain 2: Application Deployment

[← Back to index](README.md)

> Deployments and rolling updates; blue/green and canary strategies; Helm and Kustomize.

## Contents

- [Deployments](#deployments)
- [Rolling Updates and Rollbacks](#rolling-updates-and-rollbacks)
- [Blue Green Deployments](#blue-green-deployments)
- [Canary Deployments](#canary-deployments)
- [Helm](#helm)
- [Kustomize](#kustomize)

## Deployments

<!-- entries -->

## Rolling Updates and Rollbacks

<!-- entries -->

### Zero-downtime RollingUpdate (maxSurge 1, maxUnavailable 0), then trigger a rollout

```bash
k get deployments
k edit deployment catalog-api                    # change the strategy (see below)
k rollout status deployment catalog-api          # nothing happens: strategy change alone is no rollout
k edit deployment catalog-api                    # add env APP_RELEASE=v2 to the container
k rollout status deployment catalog-api          # waits until "successfully rolled out"
```

```yaml
spec:
  strategy:                        # Deployment spec, NOT the Pod template
    type: RollingUpdate            # was: Recreate
    rollingUpdate:
      maxSurge: 1                  # at most 1 Pod above replicas during the update
      maxUnavailable: 0            # "no Pod may be unavailable"
  template:
    spec:
      containers:
        - name: ...
          env:
            - name: APP_RELEASE
              value: v2
```

- **What:** switches the Deployment from Recreate to RollingUpdate. With these limits it starts 1 new Pod, waits until it is Ready, then removes 1 old one, so capacity never drops. Then it changes an env var to start a new rollout.
- **Why:** `Recreate` kills all old Pods before it starts new ones, which means downtime. `maxUnavailable: 0` + `maxSurge: 1` is the classic zero-downtime setting.
- **Gotcha:** a rollout starts only when `spec.template` (the Pod template) changes. Editing `strategy`, `replicas` or labels outside the template does not create a new revision. That is why the env var change was needed.
- **Gotcha:** match the task wording to the fields. "At most N extra Pods" is `maxSurge: N`. "No Pod may be unavailable" is `maxUnavailable: 0`, not 1. The two can't both be 0.
- **Gotcha:** when going back from RollingUpdate to Recreate, delete the `rollingUpdate:` block too, or the API rejects it.
- **Tip:** set the env var without vim: `k set env deployment catalog-api APP_RELEASE=v2`. Set the strategy without vim: `k patch deployment catalog-api -p '{"spec":{"strategy":{"type":"RollingUpdate","rollingUpdate":{"maxSurge":1,"maxUnavailable":0}}}}'`.
- **Docs:** https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy

### Resume a paused rollout

```bash
k rollout status deployment inventory-api        # "0 out of 1 new replicas have been updated..." forever
k rollout resume deployment inventory-api
k rollout status deployment inventory-api        # now completes
```

- **What:** the Deployment had `spec.paused: true`. Its template had already changed, but the controller did not act on it. `resume` clears the flag and the rollout continues.
- **Why:** pausing lets you make several template changes and roll them out as one revision (`k rollout pause`, edit, edit, `k rollout resume`).
- **Gotcha:** a paused Deployment shows no error and no failing Pods. It just doesn't move. Check with `k get deploy inventory-api -o jsonpath='{.spec.paused}'` or look for `DeploymentPaused` in `k describe deploy inventory-api`.
- **Docs:** https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#pausing-and-resuming-a-deployment

### Roll back past several bad revisions to a specific one

```bash
k rollout history deployment recommendation-api                 # list revisions
k rollout history deployment recommendation-api --revision 3    # Pod template of rev 3 (image, env)
k rollout history deployment recommendation-api --revision 4
k rollout undo deployment recommendation-api --to-revision 2    # last good one (v2)
k rollout status deployment recommendation-api
```

- **What:** looks at the Pod template of each revision to find the last good one (v2 = revision 2). Then it rolls back to it.
- **Why:** revisions 3 and 4 were both broken v3, so you have to name the target revision.
- **Gotcha:** plain `k rollout undo` goes back only one step (to revision 3), which is still broken. With more than one bad rollout, always use `--to-revision`.
- **Gotcha:** undo does not "go back in time". It copies revision 2's template into a new revision (5), and revision 2 disappears from the list. Don't be surprised when `history` no longer shows 2.
- **Tip:** the CHANGE-CAUSE column is empty unless someone set the `kubernetes.io/change-cause` annotation. Use `--revision N` to see what a revision actually contains.
- **Docs:** https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-back-a-deployment

## Blue Green Deployments

<!-- entries -->

## Canary Deployments

<!-- entries -->

## Helm

<!-- entries -->

## Kustomize

<!-- entries -->

