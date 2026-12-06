# Domain 4: Application Environment, Configuration and Security

[← Back to index](README.md)

> ConfigMaps, Secrets, quotas; ServiceAccounts, authentication, authorization (RBAC), admission control; SecurityContexts and capabilities; CRDs and operators.

## Contents

- [ConfigMaps](#configmaps)
- [Secrets](#secrets)
- [Resource Requests and Limits](#resource-requests-and-limits)
- [ResourceQuotas and LimitRanges](#resourcequotas-and-limitranges)
- [ServiceAccounts](#serviceaccounts)
- [RBAC](#rbac)
- [Admission Control](#admission-control)
- [SecurityContexts and Capabilities](#securitycontexts-and-capabilities)
- [CRDs and Operators](#crds-and-operators)

## ConfigMaps

<!-- entries -->

### Create ConfigMaps from literals and from an existing manifest

```bash
k create cm checkout-config --from-literal LOG_LEVEL=info --from-literal CURRENCY=EUR --dry-run=client -oyaml | yq   # preview
k create cm checkout-config --from-literal LOG_LEVEL=info --from-literal CURRENCY=EUR
k -f /root/feature-flags.yaml apply              # ConfigMap feature-flags, keys new_checkout, dark_mode, max_cart_items
k get cm                                         # DATA column: 2 and 3 keys
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: feature-flags
data:                        # values are always strings
  new_checkout: "true"       # quoted: unquoted true/50 is a YAML bool/int and gets rejected
  dark_mode: "false"
  max_cart_items: "50"
```

- **What:** a ConfigMap is a named set of key/value strings. `--from-literal KEY=VALUE` adds one key per flag. A ready-made manifest is just applied.
- **Why:** config lives outside the image, so the same image runs with different settings per environment.
- **Gotcha:** in a hand-written manifest, values under `data` must be strings. `max_cart_items: 50` fails with `cannot unmarshal number into Go struct field ... of type string`. `k create cm` quotes for you.
- **Tip:** other sources: `--from-env-file=app.env` (one key per `KEY=value` line), `--from-file=nginx.conf` (key = file name, value = whole file), `--from-file=conf.d/` (one key per file in the dir).
- **Tip:** check the values: `k describe cm checkout-config` or `k get cm checkout-config -oyaml | yq .data`.
- **Docs:** https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/#create-a-configmap

### Use a ConfigMap in a Deployment: one key as an env var, all keys as files

```bash
vim /root/checkout-api.yaml                      # add env + volumeMounts to the container, volumes to the Pod (see below)
k -f /root/checkout-api.yaml apply
k get deployment,pods
k exec checkout-api-699776997f-rrq4p -- env      # LOG_LEVEL=info
k exec checkout-api-699776997f-rrq4p -- find /etc/feature-flags   # one file per key (+ ..data symlinks)
k exec checkout-api-699776997f-rrq4p -- cat /etc/feature-flags/max_cart_items   # 50
```

```yaml
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        env:
        - name: LOG_LEVEL                # env var name in the container
          valueFrom:
            configMapKeyRef:
              name: checkout-config      # ConfigMap name
              key: LOG_LEVEL             # key inside it
        volumeMounts:
        - name: feature-flags            # refers to the volume below
          mountPath: /etc/feature-flags
      volumes:                           # Pod level, next to containers
      - name: feature-flags
        configMap:
          name: feature-flags            # every key becomes a file
```

- **What:** `configMapKeyRef` copies one key into one env var. A `configMap` volume turns each key into a file named after the key, with the value as its content.
- **Why:** env vars suit single settings. Files suit many keys, whole config files, and values you want to change without a restart.
- **Gotcha:** env vars are read once, when the container starts. Editing the ConfigMap later doesn't change them; you need `k rollout restart deployment checkout-api`. Mounted files *are* updated in place (after up to ~1 min), unless the volume is mounted with `subPath`.
- **Gotcha:** the `..data` and `..2026_...` entries are how that update works. They're normal, not junk. See [What a ConfigMap volume looks like inside the container](#what-a-configmap-volume-looks-like-inside-the-container).
- **Gotcha:** mounting a volume over a directory hides whatever the image had there. Mounting at `/etc/nginx` would wipe nginx's own config. Use a dedicated dir, or `subPath` for a single file.
- **Gotcha:** if the ConfigMap (or the key) doesn't exist, the Pod stays in `CreateContainerConfigError` (env) or `ContainerCreating` (volume) until it does. Add `optional: true` under `configMapKeyRef` / `configMap` if it may be missing.
- **Tip:** all keys as env vars at once: `envFrom: [{configMapRef: {name: checkout-config}}]` (each key becomes a var of the same name).
- **Tip:** without vim: `k set env deployment/checkout-api --from=configmap/checkout-config --keys=LOG_LEVEL`. It writes the same `configMapKeyRef`.
- **Manifest:** [manifests/04-config-security/checkout-api-configmap-secret.yaml](manifests/04-config-security/checkout-api-configmap-secret.yaml)
- **Docs:** https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/#define-container-environment-variables-using-configmap-data , https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/#add-configmap-data-to-a-volume

### What a ConfigMap volume looks like inside the container

```bash
k exec deploy/checkout-api -- ls -la /etc/feature-flags    # ls -la shows the symlinks; find only lists names
```

```
..2026_12_06_15_15_01.2153886067/                      # real dir: one file per key, content = value
..data         -> ..2026_12_06_15_15_01.2153886067     # symlink to the current snapshot
dark_mode      -> ..data/dark_mode                     # the names the app reads
max_cart_items -> ..data/max_cart_items
new_checkout   -> ..data/new_checkout
```

- **What:** only the timestamped dir holds data. It's a snapshot of the ConfigMap. The key files are symlinks that go through `..data` into it, so `cat max_cart_items` reads `..2026_.../max_cart_items` (`50`). The dot names are hidden from plain `ls`, but `find` shows them.
- **Why:** on a ConfigMap change the kubelet (within ~1 min, no restart) writes a **new** snapshot dir, swaps the `..data` symlink to it in one atomic step, and deletes the old dir. All keys switch together, so the app never sees half-old, half-new config or a half-written file.
- **Gotcha:** with `subPath` the container gets the file itself, not the symlink chain. The `..data` swap never reaches it, so it keeps the old value.
- **Gotcha:** Kubernetes updates the file, but the app must read it again. An app that loads config once at startup still needs a restart.
- **Tip:** see it happen: `k edit cm feature-flags` (change a value), wait ~1 min, run `find` again. The snapshot dir has a new timestamp and `cat` shows the new value in the same Pod.
- **Tip:** mount only some keys, or rename them, with `items`. Keys you don't list are not mounted:

  ```yaml
  volumes:
  - name: feature-flags
    configMap:
      name: feature-flags
      items:
      - key: max_cart_items
        path: limits/cart.txt      # -> /etc/feature-flags/limits/cart.txt
  ```

- **Docs:** https://kubernetes.io/docs/concepts/configuration/configmap/#mounted-configmaps-are-updated-automatically , https://kubernetes.io/docs/concepts/storage/volumes/#configmap

## Secrets

<!-- entries -->

### Create a Secret and expose one key as an env var

```bash
k create secret generic payment-provider-token --from-literal token=<token>
k get cm,secrets                                 # payment-provider-token  Opaque  DATA 1
vim /root/checkout-api.yaml                      # add a second env entry with secretKeyRef (see below)
k -f /root/checkout-api.yaml apply
k exec checkout-api-74db76bcdf-fb8lf -- env      # PAYMENT_PROVIDER_TOKEN=<token>
```

```yaml
        env:
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: checkout-config
              key: LOG_LEVEL
        - name: PAYMENT_PROVIDER_TOKEN
          valueFrom:
            secretKeyRef:                # same shape as configMapKeyRef
              name: payment-provider-token
              key: token
```

- **What:** stores the token in a Secret of type `Opaque` and injects the `token` key into the container as `PAYMENT_PROVIDER_TOKEN`.
- **Why:** the value stays out of the manifest and the image. Access to Secrets can be limited with RBAC separately from Deployments.
- **Gotcha:** `k create secret` needs the type first: `k create secret generic <name>`. `k create secret <name>` just prints help. The types are `generic` (Opaque), `tls` (`--cert`/`--key`) and `docker-registry` (image pull credentials).
- **Gotcha:** Secret values are base64-*encoded*, not encrypted. `k get secret payment-provider-token -oyaml` shows `token:` as a base64 string, and anyone who can read the Secret (or `exec` into the Pod and run `env`) sees the plain value.
- **Gotcha:** in a hand-written Secret, values under `data` must be base64 (`echo -n <token> | base64`; `-n` or the newline gets encoded too). Or use `stringData`, which takes plain text and is encoded for you.
- **Gotcha:** the new `env` entry changes the Pod template, so a new ReplicaSet rolls out and the Pod name changes (`...699776997f-...` -> `...74db76bcdf-...`).
- **Tip:** read one value back: `k get secret payment-provider-token -o jsonpath='{.data.token}' | base64 -d`.
- **Tip:** a Secret can be mounted as files too: `volumes: [{name: token, secret: {secretName: payment-provider-token}}]`. Note the field is `secretName`, not `name` as for ConfigMaps.
- **Manifest:** [manifests/04-config-security/checkout-api-configmap-secret.yaml](manifests/04-config-security/checkout-api-configmap-secret.yaml)
- **Docs:** https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/#define-container-environment-variables-using-secret-data , https://kubernetes.io/docs/concepts/configuration/secret/

## Resource Requests and Limits

<!-- entries -->

## ResourceQuotas and LimitRanges

<!-- entries -->

## ServiceAccounts

<!-- entries -->

## RBAC

<!-- entries -->

## Admission Control

<!-- entries -->

## SecurityContexts and Capabilities

<!-- entries -->

## CRDs and Operators

<!-- entries -->

