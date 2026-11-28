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

### Create a Job that calls a Service in another namespace, 3 completions

```bash
k -n log get deployments                         # find the target app
k -n log logs deployments/logger                 # watch it receive the calls later
vim jobs.yaml                                    # write the Job (see below)
k -f jobs.yaml apply
k get jobs,pods                                  # 3 pods, one after another, STATUS Completed
k -n log logs deployments/logger                 # confirm the 3 requests arrived
```

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: log-caller
spec:
  completions: 3                 # Job level: run the Pod to success 3 times
  template:
    spec:
      containers:
        - name: curl
          image: curlimages/curl
          command: ["curl", "logger.log"]   # <service>.<namespace>
      restartPolicy: Never       # required: Never or OnFailure (Always is rejected)
```

- **What:** runs a curl Pod to completion 3 times. Each run calls the `logger` Service in the `log` namespace.
- **Why:** a Job is for run-to-completion work. `completions` sets how many successful Pods are needed. By default they run one at a time (`parallelism: 1`).
- **Gotcha:** the Job runs in `default` but the Service is in `log`, so plain `logger` does not resolve. Use `logger.log` (or the full `logger.log.svc.cluster.local`).
- **Gotcha:** `completions` belongs to the Job `spec`, not to the Pod `template.spec`. `restartPolicy` belongs to the Pod `template.spec`.
- **Tip:** skip vim for the skeleton: `k create job log-caller --image=curlimages/curl $do -- curl logger.log > jobs.yaml`, then add only `completions: 3`.
- **Manifest:** [manifests/01-design-build/create-job.yaml](manifests/01-design-build/create-job.yaml)
- **Docs:** https://kubernetes.io/docs/concepts/workloads/controllers/job/ · https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/#namespaces-of-services

### Turn the Job into a CronJob (schedule, history limit, deadline)

```bash
cp jobs.yaml jobs_bkp.yaml                       # keep the working Job before editing
vim jobs.yaml                                    # wrap the Job spec in a CronJob (see below)
k -f jobs.yaml apply
k get cj,jobs,pods                               # short name is cj, NOT cjs
```

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: log-caller-cron
spec:
  schedule: "*/15 * * * *"          # every 15 minutes
  successfulJobsHistoryLimit: 10    # CronJob level: keep 10 finished Jobs (default 3)
  jobTemplate:
    spec:                           # this is the old Job spec, moved one level down
      completions: 3
      activeDeadlineSeconds: 30     # Job level: kill the whole Job after 30s
      template:
        spec:
          containers:
            - name: curl
              image: curlimages/curl
              command: ["curl", "logger.log"]
          restartPolicy: Never
```

- **What:** the CronJob creates a new `log-caller` style Job every 15 minutes. It keeps the last 10 successful Jobs. Each Job is stopped if it runs longer than 30s.
- **Why:** a CronJob is a Job factory. `jobTemplate.spec` is the same as a Job `spec`, so converting means: change `kind`, add `schedule`, and indent the old `spec` under `jobTemplate`.
- **Gotcha:** three levels, three kinds of fields. `schedule` and `successfulJobsHistoryLimit` go on the CronJob `spec`. `completions` and `activeDeadlineSeconds` go on `jobTemplate.spec`. `restartPolicy` and `containers` go on `jobTemplate.spec.template.spec`.
- **Gotcha:** `k get cjs` fails. The short name is `cj` (check with `k api-resources | grep -i cron`).
- **Gotcha:** applying the CronJob does not delete the old `log-caller` Job. It is a different object, so both show up in `k get jobs`.
- **Gotcha:** quote the schedule. `*/15 * * * *` without quotes is not valid YAML.
- **Tip:** skeleton without vim: `k create cronjob log-caller-cron --image=curlimages/curl --schedule="*/15 * * * *" $do -- curl logger.log > cj.yaml`. Then add the history limit, completions and deadline.
- **Manifest:** [manifests/01-design-build/create-cronjob.yaml](manifests/01-design-build/create-cronjob.yaml)
- **Docs:** https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/ · https://kubernetes.io/docs/concepts/workloads/controllers/job/#job-termination-and-cleanup

### Trigger a CronJob now (create a Job from it)

```bash
k create job test --from=cronjob/log-caller-cron
k get cj,jobs,pods                               # Job "test" + its Pods appear right away
```

- **What:** creates a one-off Job named `test` from the CronJob's `jobTemplate`.
- **Why:** you don't have to wait up to 15 minutes for the schedule to check that the template works. The exam often asks for exactly this.
- **Gotcha:** the syntax is `--from=cronjob/<name>`, with the resource type in front. `k create job -h` shows the example.
- **Docs:** https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_job/

## Multi-container Pods

<!-- entries -->

### Add a native sidecar that keeps writing into a shared emptyDir

```bash
vim app2.yaml                                    # add volume + sidecar + mounts (see below)
k -f app2.yaml apply
k get pods -owide                                # READY 2/2: the sidecar counts as a running container
curl <pod-ip>                                    # run a few times: the number changes every second
```

```yaml
spec:
  volumes:
    - name: share
      emptyDir: {}
  initContainers:
    - name: init
      image: busybox
      command: ["sh", "-c", "while true; do echo $RANDOM > /usr/share/nginx/html/index.html; sleep 1; done"]
      restartPolicy: Always        # THIS makes it a native sidecar
      volumeMounts:
        - name: share
          mountPath: /usr/share/nginx/html
  containers:
    - name: web
      image: nginx:alpine
      volumeMounts:
        - name: share
          mountPath: /usr/share/nginx/html
```

- **What:** a busybox sidecar writes a random number to `index.html` every second. nginx serves the same directory, so every curl shows a new number.
- **Why:** a native sidecar is an `initContainer` with `restartPolicy: Always`. It starts before the main containers and keeps running next to them for the whole Pod life. It is also stopped after them on shutdown.
- **Gotcha:** without `restartPolicy: Always` this is a normal init container. Its endless loop never exits, so the Pod hangs in `Init:0/1` and nginx never starts.
- **Gotcha:** `restartPolicy` on a container is only allowed inside `initContainers`. Under `containers` it is rejected. The Pod-level `spec.restartPolicy` is a different field.
- **Tip:** the older way (a second entry under `containers`) also works, but the task said "native sidecar", so use the initContainer form.
- **Manifest:** [manifests/01-design-build/app2-native-sidecar-emptydir.yaml](manifests/01-design-build/app2-native-sidecar-emptydir.yaml)
- **Docs:** https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/

## Init Containers

<!-- entries -->

### Init container writes a page into an emptyDir that nginx serves

```bash
k get deployments
k get pods -owide                                # Pod IP for curl
vim app1.yaml                                    # add volume + initContainer + mounts (see below)
k -f app1.yaml apply                             # first try failed, see gotcha
k get pods -owide                                # new Pod, new IP
curl <pod-ip>                                    # <h1>Hello from init</h1>
```

```yaml
spec:
  volumes:                         # Pod level: declare the volume once
    - name: share
      emptyDir: {}
  initContainers:
    - name: init
      image: busybox
      command: ["sh", "-c", "echo '<h1>Hello from init</h1>' > /usr/share/nginx/html/index.html"]
      volumeMounts:                # each container mounts it separately
        - name: share
          mountPath: /usr/share/nginx/html
  containers:
    - name: web
      image: nginx:alpine
      volumeMounts:
        - name: share
          mountPath: /usr/share/nginx/html
```

- **What:** the init container writes `index.html` into a shared emptyDir and exits. Then nginx starts and serves that file.
- **Why:** init containers run to completion, one by one, before any app container starts. That makes them good for one-time setup such as generating config or content.
- **Gotcha:** I put `mountPath` directly on the init container. It must be inside a `volumeMounts` list item together with `name`. Otherwise apply fails with `unknown field "mountPath"`.
- **Gotcha:** the volume is declared once under `spec.volumes`, but every container that needs it must have its own `volumeMounts`. If only nginx mounts it, the init container writes into its own filesystem and the file is lost.
- **Gotcha:** changing the Deployment replaces the Pod, so the IP changes. Run `k get pods -owide` again before curl.
- **Manifest:** [manifests/01-design-build/app1-init-container-emptydir.yaml](manifests/01-design-build/app1-init-container-emptydir.yaml)
- **Docs:** https://kubernetes.io/docs/concepts/workloads/pods/init-containers/

## Volumes

<!-- entries -->

- **emptyDir:** `emptyDir: {}` under `spec.volumes`. It is created empty when the Pod starts, shared by all containers that mount it, and deleted with the Pod. Examples: [init container](#init-container-writes-a-page-into-an-emptydir-that-nginx-serves) and [native sidecar](#add-a-native-sidecar-that-keeps-writing-into-a-shared-emptydir).
- **Docs:** https://kubernetes.io/docs/concepts/storage/volumes/#emptydir

## Persistent Volumes and Claims

<!-- entries -->

### Mount an existing PVC into a Deployment

```bash
k get pvc                                        # web-data exists, STATUS Bound
vim app3.yaml                                    # add volume from the PVC + mount (see below)
k -f app3.yaml apply                             # took 4 tries, see gotcha
k get pods -owide
curl <pod-ip>                                    # page stored in the PVC
```

```yaml
spec:
  volumes:
    - name: share
      persistentVolumeClaim:
        claimName: web-data        # name of the existing PVC
  containers:
    - name: web
      image: nginx:alpine
      volumeMounts:
        - name: share              # name and mountPath in ONE list item
          mountPath: /usr/share/nginx/html
```

- **What:** nginx serves the page already stored on the volume behind the `web-data` PVC.
- **Why:** the Pod only refers to the claim by name. It does not need to know which PV or storage class is behind it.
- **Gotcha:** I wrote `- name: share` and `- mountPath: ...` as two list items. Each dash starts a new mount, so you get one mount without a path and one without a name, and apply fails. Only `name` gets the dash. Line `mountPath` up under `name`.
- **Gotcha:** the field is `persistentVolumeClaim.claimName`, not `pvc` or `name`.
- **Tip:** if apply keeps failing, run `k explain deploy.spec.template.spec.containers.volumeMounts` to see the fields, or `k apply -f app3.yaml --dry-run=server` to validate without making changes.
- **Manifest:** [manifests/01-design-build/app3-pvc-volume.yaml](manifests/01-design-build/app3-pvc-volume.yaml)
- **Docs:** https://kubernetes.io/docs/concepts/storage/persistent-volumes/#claims-as-volumes

