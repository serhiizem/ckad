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

### Switch live traffic from blue to green (and back) via the Service selector

```bash
k get deployments                                # stream-cache-blue + stream-cache-green, both running
curl stream-cache:30080                          # answers from blue
k get svc stream-cache                           # NodePort 30080
k get pods --show-labels                         # find the label that tells blue from green
k edit svc stream-cache                          # selector version: blue -> green
curl stream-cache:30080                          # now answers from green
k edit svc stream-cache                          # rollback: version: green -> blue
```

```yaml
spec:
  selector:
    app: stream-cache
    version: green                 # the only line that changes; back to blue to roll back
```

- **What:** both Deployments run all the time. The Service selector decides which set of Pods gets the traffic. Changing one label switches 100% of traffic at once.
- **Why:** this is the point of blue/green. Cutover and rollback are both instant because nothing is redeployed, and the old version stays warm until you delete it.
- **Gotcha:** keep both labels in the selector. With only `app: stream-cache` the Service matches blue AND green Pods, so traffic is split between them.
- **Gotcha:** look at the Pod labels (`--show-labels`) before you edit. The selector must match the labels on the Pods, not the Deployment names.
- **Tip:** without vim: `k patch svc stream-cache -p '{"spec":{"selector":{"version":"green"}}}'`. The patch merges, so `app` stays. `k set selector svc stream-cache app=stream-cache,version=green` also works but replaces the whole selector, so list every label.
- **Tip:** check where traffic goes with `k get endpoints stream-cache`. The IPs must be the green Pod IPs (`k get pods -owide`).
- **Docs:** https://kubernetes.io/docs/concepts/services-networking/service/#defining-a-service

### Test green privately with a separate ClusterIP Service

```bash
k expose deployment stream-cache-green --name=stream-cache-green-test --port=80
k get svc stream-cache-green-test -oyaml | yq    # check: type ClusterIP, selector has version: green
```

- **What:** creates a second, internal-only Service that points only to the green Pods. The live `stream-cache` Service still selects blue.
- **Why:** `k expose deployment` copies the Deployment's selector (`app: stream-cache, version: green`) into the Service. That gives you a test entry point without touching live traffic. The default type is ClusterIP.
- **Gotcha:** `expose` uses the Deployment's `spec.selector`, not the Pod labels. If that selector were only `app: stream-cache`, the test Service would hit blue too. That is why you check the YAML after creating it.
- **Gotcha:** `--target-port` defaults to `--port`. That works here because nginx-style Pods listen on 80. If the container listens elsewhere, add `--target-port=<container port>`.
- **Tip:** test from inside the cluster: `k run tmp --rm -it --image=curlimages/curl --restart=Never -- curl -s stream-cache-green-test`.
- **Docs:** https://kubernetes.io/docs/reference/kubectl/generated/kubectl_expose/

## Canary Deployments

<!-- entries -->

### Start a 25% canary next to the live Deployment (4 Pods total)

```bash
k get deployments
curl search-api:30080                            # answers from current
k get deployments search-api-current -oyaml > canary.yaml
vim canary.yaml                                  # new name, version: canary, other ConfigMap (see below)
k get pods --show-labels                         # see which labels current's Pods carry
k -f canary.yaml apply
k get svc search-api -oyaml | yq                 # selector is only app: search-api
k scale deployment search-api-current --replicas=3
k scale deployment search-api-canary --replicas=1
curl search-api:30080                            # repeat: about 1 in 4 answers from the canary page
```

```yaml
metadata:
  name: search-api-canary
spec:
  replicas: 1                      # 1 of 4 total
  selector:
    matchLabels:
      app: search-api              # shared with current: the Service matches on this
      version: canary              # distinct: this Deployment owns only its own Pods
  template:
    metadata:
      labels:
        app: search-api
        version: canary
    spec:
      volumes:
        - name: page
          configMap:
            name: search-api-canary-page
```

- **What:** runs a second Deployment whose Pods share the `app: search-api` label with the live ones. The Service selects only `app`, so it load-balances over current and canary Pods together. The traffic split equals the Pod split: 3 current + 1 canary is 25%.
- **Why:** this is the plain-Kubernetes canary. There is no weight setting. You control the percentage only through replica counts, and the total has to stay at 4.
- **Gotcha:** "4 Pods in total" counts both Deployments. The copied YAML still had `replicas: 4`, so applying it gave 4 canary Pods next to current's, which is far from 25% and more than 4 Pods. Set `replicas: 1` in the file or scale both Deployments right after.
- **Gotcha:** the canary needs one label that differs from current (`version: canary`) in both `selector` and template. With a selector of only `app: search-api`, the two Deployments would claim each other's Pods. And `spec.selector` can't be changed after creation.
- **Gotcha:** a Service picks a Pod at random for each new connection, so the split is only about 25%. A few curls can show 0 or 2 canary answers out of 4.
- **Tip:** strip `status`, `uid`, `resourceVersion`, `creationTimestamp` and the `deployment.kubernetes.io/revision` / `last-applied-configuration` annotations from the copied YAML. Otherwise apply can fail or carry stale data.
- **Manifest:** [manifests/02-deployment/search-api-canary-page.yaml](manifests/02-deployment/search-api-canary-page.yaml)
- **Docs:** https://kubernetes.io/docs/concepts/workloads/management/#canary-deployments

### Widen the canary to 50% and save one canary Pod's logs

```bash
k scale deployment search-api-current --replicas=2
k scale deployment search-api-canary --replicas=2
k get pods --show-labels                         # 2 x version=current, 2 x version=canary
k logs deployments/search-api-canary > /root/canary-pod.log
```

- **What:** shifts the Pod split to 2 + 2, so about half the requests hit the canary. Then writes the logs of one canary Pod to a file.
- **Why:** `k logs deployment/<name>` picks one Pod of that Deployment for you, which is exactly "logs of one Pod". You don't have to copy a Pod name.
- **Tip:** for a specific Pod, or all of them: `k logs -l version=canary --prefix` shows every canary Pod, each line labeled with its Pod name.
- **Docs:** https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/

### Promote the canary to 100%

```bash
k scale deployment search-api-canary --replicas=4
k scale deployment search-api-current --replicas=0
k get pods --show-labels                         # 4 x version=canary only
```

- **What:** moves all 4 Pods to the canary. The Service still selects `app: search-api`, so with no current Pods left, every request goes to the canary.
- **Why:** scaling current to 0 instead of deleting it keeps a quick rollback: scale it back up and the canary back down.
- **Tip:** scale the canary up first and current down second. The other order (what I did) leaves only 2 Pods running for a moment.
- **Tip:** the alternative is to give `search-api-current` the canary ConfigMap (edit its `volumes`) and delete the canary Deployment. That is a normal rolling update and keeps the original Deployment name.
- **Docs:** https://kubernetes.io/docs/reference/kubectl/generated/kubectl_scale/

## Helm

<!-- entries -->

## Kustomize

<!-- entries -->

