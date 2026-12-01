# Domain 3: Application Observability and Maintenance

[← Back to index](README.md)

> Probes and health checks; CLI tools and container logs for monitoring; debugging running apps; deprecated APIs.

## Contents

- [Probes](#probes)
- [Logs](#logs)
- [Monitoring](#monitoring)
- [Debugging](#debugging)
- [Deprecated APIs](#deprecated-apis)

## Probes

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

## Logs

<!-- entries -->

## Monitoring

<!-- entries -->

## Debugging

<!-- entries -->

## Deprecated APIs

<!-- entries -->

