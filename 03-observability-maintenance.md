# Domain 3: Application Observability and Maintenance

[← Back to index](README.md)

> Probes and health checks; container logs and `k top` for debugging and monitoring; deprecated APIs; DaemonSets for node-level log collection.

## Contents

- [Pod Health Probes](#pod-health-probes)
- [Debugging and Monitoring](#debugging-and-monitoring)
- [API Deprecations](#api-deprecations)
- [DaemonSet Log Collector](#daemonset-log-collector)

## Pod Health Probes

<!-- entries -->

### Add an HTTP readinessProbe to a Deployment

```bash
k -n webshop get all                             # Deployment, Pods, Service cart-service
curl <cluster-ip>:8080/healthz                   # the endpoint answers before you wire it in
k -n webshop edit deployment cart-service        # add readinessProbe to the container (see below)
k -n webshop get pods                            # new Pods: 0/1 READY for ~5s, then 1/1
```

```yaml
spec:
  template:
    spec:
      containers:
        - name: cart-service
          image: nginx:alpine
          readinessProbe:          # same level as image/command, inside the container
            httpGet:
              path: /healthz
              port: 8080           # the CONTAINER port, not the Service port
            initialDelaySeconds: 5
            periodSeconds: 10
            failureThreshold: 3    # default, the API adds it if you leave it out
```

- **What:** the kubelet sends `GET /healthz` to the container every 10s, starting 5s after it starts. The Pod counts as Ready only while that returns 2xx/3xx.
- **Why:** a Pod that isn't Ready is removed from the Service endpoints, so it gets no traffic until it is healthy.
- **Gotcha:** a failing readiness probe never restarts anything. It only takes the Pod out of the Service. Restarting is the liveness probe's job.
- **Gotcha:** `port` is the port the container listens on (`containerPort`, or its name). If the Service maps e.g. 80 -> 8080, the probe still needs 8080.
- **Gotcha:** the probe is part of the Pod template, so saving the edit starts a rollout. The Pod names change, so look them up again before using one.
- **Tip:** check it took effect: `k -n webshop describe pod <pod> | grep -i readiness`. Defaults you didn't set: `timeoutSeconds: 1`, `successThreshold: 1`, `failureThreshold: 3`.
- **Docs:** https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#define-readiness-probes

### Add an exec livenessProbe that restarts after one failure

```bash
k -n webshop edit deployment cart-service        # add livenessProbe next to readinessProbe
k -n webshop get pods
k -n webshop get deployment cart-service -oyaml | yq   # check both probes are in the container
```

```yaml
      containers:
        - name: cart-service
          command: ["/bin/sh", "-c", "touch /tmp/cart-alive && exec nginx -g 'daemon off;'"]
          livenessProbe:
            exec:
              command:             # a list: program first, then its arguments
                - stat
                - /tmp/cart-alive
            initialDelaySeconds: 10
            periodSeconds: 7
            failureThreshold: 1    # restart after a single failed check
```

- **What:** every 7s (starting after 10s) the kubelet runs `stat /tmp/cart-alive` inside the container. Exit code 0 means alive. Anything else counts as a failure, and with `failureThreshold: 1` the kubelet restarts the container right away.
- **Why:** a liveness probe catches a container that still runs but is broken. Here the "alive" marker is a file the start command creates.
- **Gotcha:** the exec command is not run in a shell, so pipes, `&&`, `$VAR` and `*` don't work. For those use `command: ["sh", "-c", "..."]`.
- **Gotcha:** the kubelet restarts the container, not the Pod. The Pod name stays the same and RESTARTS goes up. The Pod is not recreated or rescheduled.
- **Tip:** `failureThreshold: 1` is harsh: one slow check (over `timeoutSeconds`, default 1s) kills the container. Real apps usually keep the default 3.
- **Docs:** https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#define-a-liveness-command

### Make the livenessProbe fail and watch the restart count go up

```bash
k -n webshop get pods                            # RESTARTS 0, copy the CURRENT Pod name
k -n webshop exec cart-service-59fbf67696-gwzdv -- rm /tmp/cart-alive
k -n webshop get pods                            # within ~7s: RESTARTS 1, still 1/1 afterwards
```

- **What:** deletes the file the probe checks. The next `stat` fails, the kubelet kills and restarts the container, and the start command runs `touch /tmp/cart-alive` again. So the probe passes again and the count stops at 1.
- **Why:** this proves the probe is wired correctly. A restart count that goes up by one is what the task checks.
- **Gotcha:** use a Pod from the latest ReplicaSet. Each probe edit rolled out new Pods, so the name from before the edit no longer exists.
- **Gotcha:** if the restarted container did not recreate the file, every check would fail and the Pod would end up in `CrashLoopBackOff`. That's what a broken liveness probe looks like.
- **Tip:** no need to copy a Pod name: `k -n webshop exec deploy/cart-service -- rm /tmp/cart-alive`. `-it` isn't needed for a one-shot command.
- **Tip:** see why it restarted: `k -n webshop describe pod <pod>` Events show `Liveness probe failed: stat: can't stat '/tmp/cart-alive'` and `failed liveness probe, will be restarted`. Watch it live with `k -n webshop get pods -w`.
- **Tip:** just the number: `k -n webshop get pod <pod> -o jsonpath='{.status.containerStatuses[0].restartCount}'`.
- **Docs:** https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#container-probes

## Debugging and Monitoring

<!-- entries -->

### Fix a restarting Deployment from its container logs (missing env var)

```bash
k -n funds get pods,deployments                  # transfer-processor: CrashLoopBackOff, RESTARTS climbing
k -n funds logs deployment/transfer-processor    # FATAL: DATABASE_URL not set
k -n funds edit deployment transfer-processor    # add DATABASE_URL to env (see below)
k -n funds get pods,deployments                  # new Pod: Running, 1/1
k -n funds logs deployment/transfer-processor    # connected to postgres://db.funds:5432/transfers
```

```yaml
      containers:
        - command: ["/bin/sh", "-c", "..."]      # exits 1 when $DATABASE_URL is empty
          env:
            - name: LOG_LEVEL
              value: info
            - name: TRANSFER_QUEUE
              value: settlements
            - name: DATABASE_URL                 # added
              value: postgres://db.funds:5432/transfers
```

- **What:** the container's start script exits with code 1 when `DATABASE_URL` is empty, so the kubelet keeps restarting it (CrashLoopBackOff). Adding the env var to the Pod template lets the script get past the check and keep running.
- **Why:** for a crashing container the logs are the first place to look. The app usually says what's missing. `describe` only tells you that it exited, not why.
- **Gotcha:** `k logs` shows the current container. If it has just been restarted and hasn't written anything yet, the output is empty. `k logs <pod> --previous` (`-p`) shows the log of the container that crashed.
- **Tip:** without vim: `k -n funds set env deployment/transfer-processor DATABASE_URL=postgres://db.funds:5432/transfers`. Check with `k -n funds set env deployment/transfer-processor --list`.
- **Docs:** https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/#examine-pod-logs

### Fix a Pending Pod whose memory request is bigger than any node

```bash
k -n funds get pods,deployments                  # report-renderer: Pending, 0/1
k -n funds describe pod report-renderer-fb7cfd849-7qz4g    # Events: FailedScheduling ... Insufficient memory
k -n funds edit deployment report-renderer       # request 8Gi -> 100Mi, limit = old request (8Gi)
k -n funds get pods,deployments                  # new Pod: Running
```

```yaml
      containers:
        - name: worker
          image: busybox:1
          resources:
            requests:
              memory: 100Mi        # was 8Gi: what the scheduler reserves on a node
            limits:
              memory: 8Gi          # the old request value, as the task asks
```

- **What:** the scheduler places a Pod only on a node with enough unreserved memory for its *request*. No node had 8Gi free, so the Pod stayed Pending. With a 100Mi request it fits.
- **Why:** scheduling looks only at requests. Limits are enforced later at runtime (the container is OOM-killed above its memory limit), so an 8Gi limit doesn't stop the Pod from being scheduled.
- **Gotcha:** a Pending Pod has never started, so it has no logs. The reason is in the `describe pod` Events (`FailedScheduling`, `Insufficient memory` / `cpu`, taints, node selectors).
- **Gotcha:** write down the old request before you change it. The task wants the limit set to that value, and after the edit it's gone (only `k rollout history ... --revision` still has it).
- **Gotcha:** the limit must be >= the request, or the API rejects it. Mind the units: `Mi`/`Gi` are powers of 2, `M`/`G` powers of 10, and a lowercase `m` means milli (`100m` memory is 0.1 byte).
- **Tip:** without vim: `k -n funds set resources deployment report-renderer --requests=memory=100Mi --limits=memory=8Gi`. Check a node's capacity with `k describe node | grep -A6 Allocatable`.
- **Docs:** https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#how-pods-with-resource-requests-are-scheduled

### Find the Pod using the most CPU with `k top` and delete it

```bash
k top node                                       # metrics-server works, node totals
k -n funds top pod                               # CPU(cores) in millicores, e.g. 950m vs 1m
k -n funds top pod --containers                  # per container, if a Pod has several
k -n funds delete pod risk-engine
```

- **What:** `k top` reads current CPU and memory use from metrics-server. The Pod with by far the highest CPU (`risk-engine`) is the one to delete.
- **Why:** "identify it using cluster monitoring" means `k top`. Requests and limits in the spec say what a Pod is allowed, not what it uses.
- **Gotcha:** `risk-engine` has no hash suffix, so it is a bare Pod and stays deleted. A Pod owned by a Deployment or ReplicaSet would just come back under a new name. Check `k -n funds get pod <pod> -o jsonpath='{.metadata.ownerReferences[0].kind}'` first.
- **Gotcha:** `k top` needs metrics-server. Without it you get `error: Metrics API not available`. Fresh Pods can also take a minute before they show up.
- **Tip:** `k -n funds top pod --sort-by=cpu` puts the heaviest one first (`--sort-by=memory` for memory). `-n` does nothing for `top node`, because nodes are not namespaced.
- **Docs:** https://kubernetes.io/docs/reference/kubectl/generated/kubectl_top/kubectl_top_pod/

## API Deprecations

<!-- entries -->

### Update a manifest whose apiVersion was removed (CronJob, FlowSchema)

```bash
k -f apps/cache-cleanup.yaml apply               # no matches for kind "CronJob" in version "batch/v1beta1"
k explain cronjob                                # GROUP: batch, VERSION: v1
vim apps/cache-cleanup.yaml                      # apiVersion: batch/v1beta1 -> batch/v1
k -f apps/cache-cleanup.yaml apply

k explain flowschema                             # GROUP: flowcontrol.apiserver.k8s.io, VERSION: v1
vim apps/health-flowschema.yaml                  # .../v1beta1 -> flowcontrol.apiserver.k8s.io/v1
k -f apps/health-flowschema.yaml apply
```

- **What:** the cluster no longer serves the old `v1beta1` versions, so the API server can't map the manifest's kind. Changing `apiVersion` to the version the cluster serves now (`<group>/<version>`) makes it apply.
- **Why:** beta APIs are removed some releases after their stable version ships. For these two kinds the fields didn't change, so the version line is the only edit.
- **Gotcha:** `no matches for kind "X" in version "Y"` + `ensure CRDs are installed first` sounds like a missing CRD. For a built-in kind it means that version was removed.
- **Gotcha:** `apiVersion` is `group/version` (`batch/v1`). Only the core group has no prefix (`v1` for Pods, Services, ConfigMaps). Don't write just `v1` for a CronJob.
- **Tip:** `k api-resources | grep -i cronjob` shows the full `batch/v1` in the APIVERSION column. `k api-versions | grep batch` lists every served version of a group.
- **Tip:** `k apply -f <file> --dry-run=server` checks a fixed manifest against the API without creating anything.
- **Docs:** https://kubernetes.io/docs/reference/using-api/deprecation-guide/

### Migrate an Ingress from networking.k8s.io/v1beta1 to v1 (new backend shape, pathType)

```bash
k -f apps/storefront-ingress.yaml apply          # no matches for kind "Ingress" in version "networking.k8s.io/v1beta1"
k explain ingress                                # networking.k8s.io, v1
vim apps/storefront-ingress.yaml                 # apiVersion -> networking.k8s.io/v1
k -f apps/storefront-ingress.yaml apply          # unknown field "...backend.serviceName", "...backend.servicePort"
vim apps/storefront-ingress.yaml                 # backend -> service.name / service.port.number
k -f apps/storefront-ingress.yaml apply          # pathType: Required value
vim apps/storefront-ingress.yaml                 # add pathType: Prefix
k -f apps/storefront-ingress.yaml apply          # created
```

```yaml
apiVersion: networking.k8s.io/v1      # was networking.k8s.io/v1beta1
kind: Ingress
metadata:
  name: storefront
spec:
  rules:
    - host: storefront.local
      http:
        paths:
          - path: /
            pathType: Prefix          # new, required in v1
            backend:
              service:                # was: serviceName: storefront
                name: storefront
                port:
                  number: 80          # was: servicePort: 80
```

- **What:** besides the version, Ingress v1 changed the schema. The backend is now a nested `service` object, and every path needs a `pathType`.
- **Why:** unlike CronJob/FlowSchema, some removed betas also changed fields. Bumping the version is only step one. The API server then tells you about the old fields one error at a time.
- **Gotcha:** a named port goes under `port.name: http`, not `port.number`. `servicePort` accepted both in v1beta1.
- **Gotcha:** `pathType` values: `Prefix` (matches `/` and everything under it), `Exact` (only that path), `ImplementationSpecific` (left to the ingress controller). `Prefix` matches what the old `path: /` did.
- **Tip:** see the whole v1 shape before editing instead of fixing errors one by one: `k explain ingress.spec.rules.http.paths --recursive`. Or generate one: `k create ingress storefront --rule="storefront.local/*=storefront:80" --dry-run=client -oyaml` (`/*` gives `pathType: Prefix`).
- **Docs:** https://kubernetes.io/docs/reference/using-api/deprecation-guide/#ingress-v122 , https://kubernetes.io/docs/concepts/services-networking/ingress/#the-ingress-resource

## DaemonSet Log Collector

<!-- entries -->

### Create a DaemonSet that runs one log-collector Pod per node

```bash
k get ns                                         # Namespace logging exists
vim ds.yaml                                      # no `k create daemonset`: write it by hand (see below)
k get nodes -owide                               # 2 nodes: controlplane + node01
k -f ds.yaml apply
k -n logging get ds,pods                         # DESIRED 1, CURRENT 1: one Pod, on node01 only
```

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-log-collector
  namespace: logging
spec:                                  # no replicas: the node count decides
  selector:
    matchLabels:
      name: node-log-collector         # must match the template labels
  template:
    metadata:
      labels:
        name: node-log-collector
    spec:
      containers:
        - name: node-log-collector
          image: busybox
          command: ["sh", "-c", "while true; do echo \"[$(hostname)] shipping node logs\"; sleep 10; done"]
```

- **What:** a DaemonSet keeps exactly one copy of the Pod on every node the Pod is allowed to run on. Add a node and it gets a Pod, remove one and its Pod goes away.
- **Why:** node-level agents (log shippers, monitoring exporters, CNI/kube-proxy) need to run once per node, not N times anywhere.
- **Gotcha:** `DESIRED` is the number of nodes the Pod can be scheduled on, not the number of nodes in the cluster. Here it is 1 because the controlplane node has a taint the Pod doesn't tolerate.
- **Gotcha:** `$(hostname)` inside a container prints the **Pod** name (`node-log-collector-xxxxx`), not the node name. To see which node a Pod runs on use `k -n logging get pods -owide` (NODE column).
- **Tip:** fastest skeleton: `k create deployment node-log-collector -n logging --image=busybox --dry-run=client -oyaml > ds.yaml`, then change `kind` to `DaemonSet` and delete `replicas`, `strategy` and `status`.
- **Tip:** `k -n logging logs ds/node-log-collector` shows only one Pod. For all of them: `k -n logging logs -l name=node-log-collector --prefix`.
- **Manifest:** [manifests/03-observability/node-log-collector-daemonset.yaml](manifests/03-observability/node-log-collector-daemonset.yaml)
- **Docs:** https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/#writing-a-daemonset-spec

### Add a toleration so the DaemonSet also runs on the controlplane node

```bash
k get nodes                                      # controlplane has ROLES control-plane
k get nodes controlplane -oyaml | yq             # spec.taints: node-role.kubernetes.io/control-plane, NoSchedule
vim ds.yaml                                      # add tolerations to the Pod template (see below)
k -f ds.yaml apply
k -n logging get ds,pods                         # DESIRED 2, CURRENT 2, READY 2
```

```yaml
  template:
    spec:
      tolerations:                     # Pod spec level, next to containers
        - key: node-role.kubernetes.io/control-plane
          operator: Exists             # matches any value; the taint has none
          effect: NoSchedule
      containers:
        - ...
```

- **What:** the controlplane node carries the taint `node-role.kubernetes.io/control-plane:NoSchedule`, which keeps ordinary Pods off it. A toleration with the same key and effect lets this Pod be scheduled there anyway, so the DaemonSet now places a Pod on both nodes.
- **Why:** a log collector that skips a node misses that node's logs. System DaemonSets (kube-proxy, CNI) carry the same toleration for the same reason.
- **Gotcha:** `tolerations` goes in the Pod template's `spec` (`spec.template.spec`), not the DaemonSet's top-level `spec`. A toleration at the wrong level is rejected or ignored, and DESIRED stays 1.
- **Gotcha:** `operator: Exists` takes no `value`. With `operator: Equal` (the default) you must give a `value` that matches the taint's value exactly.
- **Gotcha:** a toleration only *allows* a Pod onto a tainted node, it doesn't *send* it there. A Deployment's Pods with this toleration could still all land on node01. To pin Pods to nodes use `nodeSelector` / node affinity.
- **Gotcha:** changing the Pod template rolls the DaemonSet (default `RollingUpdate`, `maxUnavailable: 1`), so the existing node01 Pod is replaced too and its name changes.
- **Tip:** just the taints: `k describe node controlplane | grep -i taints`, or `k get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints[*].key`.
- **Tip:** don't "fix" this by removing the taint (`k taint nodes controlplane node-role.kubernetes.io/control-plane:NoSchedule-`). That opens the controlplane to every Pod, not just the collector.
- **Docs:** https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/ , https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/#taints-and-tolerations
