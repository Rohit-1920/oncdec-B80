# 📘 Kubernetes Notes: The Complete Hands-On Guide

*Concepts, manifests and practicals for students · Updated December 2026*

> 💡 **How to use these notes:** every object follows the same pattern: **What it is → Why it exists → Manifest → Commands → Remember**. Type the YAML yourself and run the commands. That is how Kubernetes sticks.

## 🗺️ What's Inside

1. [Introduction and why orchestration](#1--introduction-to-kubernetes)
2. [Architecture and workflow](#2--architecture-of-kubernetes)
3. [Cluster creation methods](#3--cluster-creation-methods)
4. [kubectl and YAML basics](#4--kubectl-and-yaml-basics)
5. [Labels, selectors and namespaces](#5--labels-selectors-and-namespaces)
6. [Pods: lifecycle, multi-container, sidecars](#6--pods)
7. [Probes: liveness, readiness, startup](#7--probes-liveness-readiness-and-startup)
8. [Services: ClusterIP, NodePort, LoadBalancer, Headless, ExternalName](#8--services)
9. [Controllers: ReplicationController, ReplicaSet, Deployment, StatefulSet, DaemonSet](#9--controllers-keeping-pods-alive)
10. [Scheduling: nodeSelector, node affinity, pod affinity and anti-affinity](#10--scheduling-node-affinity-pod-affinity-and-anti-affinity)
11. [ConfigMap and Secret](#11--configmap-and-secret)
12. [Persistent storage: PV and PVC](#12--persistent-storage-pv-pvc-and-storageclass)
13. [Autoscaling: HPA, VPA, Cluster Autoscaler](#13--autoscaling)
14. [Ingress](#14--ingress)
15. [Quick cheat sheet](#15--quick-cheat-sheet)

---

## 1. 🚀 Introduction to Kubernetes

**Kubernetes (K8s)** is an open-source **container orchestration platform** that automates deployment, scaling and management of containerized applications. It was created at Google and is now maintained by the **CNCF** (Cloud Native Computing Foundation). It is the industry standard for running containers at scale.

> The name comes from the Greek word for *helmsman* (the person who steers a ship). The "8" in K8s stands for the eight letters between K and s.

### ✨ Key features

| Feature | What it means |
| --- | --- |
| **Automated scheduling** | Places containers on the best node based on resources and rules |
| **Self-healing** | Restarts failed containers, replaces and reschedules pods |
| **Horizontal scaling** | Adds or removes replicas based on load |
| **Service discovery and load balancing** | Gives pods stable names and spreads traffic across them |
| **Storage orchestration** | Mounts local, cloud or network storage automatically |
| **Rolling updates and rollbacks** | Updates apps with zero downtime and reverts quickly if something breaks |
| **Secret and config management** | Keeps configuration and credentials out of container images |

### 🧪 Example

You have a web app running in 10 containers. Instead of starting and stopping them by hand, Kubernetes will:

- Spread them evenly across several servers.
- Replace any crashed container automatically.
- Route traffic only to healthy containers, with no downtime.

### ❓ Why we need an orchestration tool

With 3 containers, manual management is fine. With hundreds or thousands in production it becomes slow and error-prone.

| Challenge | Without orchestration |
| --- | --- |
| **Scaling** | Start and stop containers manually as demand changes |
| **Load balancing** | Configure traffic distribution by hand |
| **High availability** | A human must notice failures and restart things |
| **Networking** | Connect containers across servers securely and consistently |
| **Updates** | Deploying new versions without downtime is hard |

**Example problem:** you run 100 containers on 5 servers and one server dies. You would have to detect the failure, start replacements elsewhere and update the load balancer. Kubernetes does all three automatically.

### 🏆 Why Kubernetes specifically?

1. **Open source:** vendor-neutral and community-driven.
2. **Scalable:** built for very large workloads.
3. **Portable:** runs on-premises, in any cloud, or hybrid.
4. **Extensible:** custom resources, operators, plugins.
5. **Resilient:** self-healing and rescheduling.
6. **Huge ecosystem:** Helm, Prometheus, Argo CD, Istio and more.

---

## 2. 🏗️ Architecture of Kubernetes

Kubernetes follows a **control plane + worker node** architecture.

### 🧠 Control plane (master components)

The control plane is the brain. It stores and manages the *desired state* of the cluster.

| Component | Role | Example |
| --- | --- | --- |
| **kube-apiserver** | The front door. Every command and component talks to it | `kubectl get pods` calls the API server |
| **etcd** | Consistent key-value store holding all cluster state | Back this up in production |
| **kube-scheduler** | Chooses which node runs a new pod (resources, affinity, taints) | Picks a node with enough free CPU |
| **kube-controller-manager** | Runs controllers that compare *desired* vs *actual* state and fix the difference | Pod crashed, so it creates a replacement |
| **cloud-controller-manager** | Talks to the cloud provider (load balancers, disks, nodes) | Creates an AWS ELB for a LoadBalancer service |

### 💪 Worker node components

| Component | Role |
| --- | --- |
| **kubelet** | Agent on every node. Makes sure the pods assigned to the node are running and healthy (it also runs your probes) |
| **kube-proxy** | Maintains network rules so Services can route traffic to pods |
| **Container runtime** | Actually runs containers (containerd, CRI-O). Docker Engine needs the cri-dockerd adapter in modern clusters |

### 🔄 What happens when you run `kubectl apply`

1. You submit a manifest with `kubectl`.
2. The **API server** authenticates the request, validates it and stores it in **etcd**.
3. The **scheduler** notices an unassigned pod and picks a node.
4. The **kubelet** on that node pulls the image and starts the container through the runtime.
5. **Controllers** keep watching. If the pod dies, they create a new one.
6. **kube-proxy** and Services make the pod reachable.

> 🧩 **Remember:** Kubernetes is a *reconciliation engine*. You declare the desired state, and controllers continuously work to make reality match it.

---

## 3. 🛠️ Cluster Creation Methods

| Tool / Service | Description | Use case |
| --- | --- | --- |
| **Minikube** | Single-node cluster in a VM or Docker | Learning, local development |
| **Kind** | Kubernetes *in* Docker containers | CI/CD testing, quick multi-node labs |
| **kubeadm** | Bootstraps a cluster on machines you manage | On-premises or self-managed cloud servers |
| **EKS** | Managed Kubernetes on AWS | Production on AWS |
| **GKE** | Managed Kubernetes on Google Cloud | Production on GCP |
| **AKS** | Managed Kubernetes on Azure | Production on Azure |

In managed services (EKS, GKE, AKS) the provider runs the control plane for you. You manage the worker nodes and workloads.

---

## 4. ⌨️ kubectl and YAML Basics

### Common kubectl commands

```bash
# View resources
kubectl get pods                 # add -o wide for node and IP, -A for all namespaces
kubectl get svc
kubectl get nodes
kubectl get all

# Inspect
kubectl describe pod <pod-name>  # events at the bottom are gold for debugging
kubectl logs <pod-name>          # add -f to follow, -c <container> for multi-container pods
kubectl exec -it <pod-name> -- /bin/bash

# Create and change
kubectl apply -f file.yaml       # create or update from a manifest
kubectl delete -f file.yaml
kubectl delete pod <pod-name>

# Generate YAML quickly instead of typing it
kubectl run web --image=nginx --dry-run=client -o yaml > pod.yaml
kubectl create deployment web --image=nginx --replicas=3 --dry-run=client -o yaml > deploy.yaml

# Explain any field
kubectl explain pod.spec.containers.livenessProbe
```

### Run your first pod

```bash
kubectl run nginx-pod --image=nginx --restart=Never
kubectl get pods
kubectl describe pod nginx-pod
```

- `--image` is the container image.
- `--restart=Never` creates a standalone pod (no controller will recreate it).

### Expose a pod quickly

```bash
kubectl expose pod nginx-pod --type=NodePort --port=80
kubectl get svc
```

Access it at `http://<NodeIP>:<NodePort>`.

### YAML in 60 seconds

YAML is the human-readable format used for manifests.

- **Indentation matters** (use 2 spaces, never tabs).
- Supports scalars (`name: web`), dictionaries (key: value) and lists (items starting with `-`).

Every Kubernetes manifest has four top-level parts:

```yaml
apiVersion: v1          # which API group/version defines this object
kind: Pod               # what type of object
metadata:               # identity: name, namespace, labels, annotations
  name: my-pod
  labels:
    app: my-app
spec:                   # the DESIRED STATE you want
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
```

---

## 5. 🏷️ Labels, Selectors and Namespaces

These two ideas power almost everything that follows.

### Labels and selectors

- **Labels** are key-value tags on objects (`app: my-app`, `env: prod`).
- **Selectors** query labels. A Service uses a selector to find its pods. A ReplicaSet uses one to count its pods.

```bash
kubectl get pods --show-labels
kubectl get pods -l app=my-app
```

> ⚠️ **Most common beginner bug:** the Service selector does not match the pod labels, so the Service has no endpoints. Check with `kubectl get endpoints <svc>`.

### Namespaces

A **Namespace** is a virtual cluster inside a cluster. It isolates names, access (RBAC) and resource quotas for teams or environments.

```bash
kubectl create namespace dev
kubectl get pods -n dev
kubectl config set-context --current --namespace=dev   # make dev the default
```

Default namespaces: `default`, `kube-system` (system components), `kube-public`, `kube-node-lease`.

---

## 6. 📦 Pods

### What is a Pod?

A **Pod** is the smallest deployable unit in Kubernetes. It wraps one or more containers that **share**:

- one **IP address** and network namespace,
- the same **volumes** (storage),
- the same lifecycle (scheduled together on one node).

Pods are **ephemeral**. If a bare pod dies, nothing brings it back. That is why we use controllers (Deployment etc.) in real life.

### Pod lifecycle phases

| Phase | Meaning |
| --- | --- |
| **Pending** | Accepted by the cluster but not running yet (waiting for scheduling or image pull) |
| **Running** | Bound to a node and at least one container is running |
| **Succeeded** | All containers exited with success (typical for Jobs) |
| **Failed** | All containers ended and at least one failed |
| **Unknown** | Pod state cannot be determined (usually node communication problem) |

> *Terminated* is a **container state** (alongside Waiting and Running), not a pod phase. Also watch for statuses like `CrashLoopBackOff` and `ImagePullBackOff` in `kubectl get pods`. These are reasons, not phases.

### Pod manifest

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  labels:
    app: my-app
spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
```

- `apiVersion`: API version for this object (`v1` for Pod).
- `kind`: the object type.
- `metadata`: name and labels.
- `spec`: containers, ports, volumes and more.

### Main container and sidecar container

- **Main container:** does the primary job (web server, app server).
- **Sidecar container:** supports the main one (log shipper, metrics exporter, proxy). They share network and volumes.

### Intra-pod communication

Containers in the same pod share one network namespace, so they talk over `localhost` and cannot reuse the same port.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80

    - name: java
      image: openjdk:17
      command: ['tail', '-f', '/dev/null']   # keeps the container alive for the demo
      ports:
        - containerPort: 8080

    - name: mysql
      image: mariadb:latest
      env:
        - name: MYSQL_ROOT_PASSWORD
          value: redhat                      # LAB ONLY. Use a Secret in real life (see section 11)
      ports:
        - containerPort: 3306
```

Test it: `kubectl exec -it my-app -c java -- bash`, then reach nginx at `localhost:80`.

### Inter-pod communication

- Every pod gets a **unique cluster IP**.
- Kubernetes uses a **flat network**: any pod can reach any other pod IP **without NAT**.
- Pod IPs change when pods are recreated, so we never depend on them directly. We use **Services** (section 8).

```bash
kubectl get pods -o wide        # shows pod IPs
kubectl exec -it my-pod -- curl <OTHER_POD_IP>:80
```

---

## 7. ❤️‍🩹 Probes: Liveness, Readiness and Startup

Running does not mean healthy. A process can be alive but deadlocked, or alive but still loading data. **Probes** let the **kubelet** check container health and act on it.

| Probe | Question it answers | Action on failure |
| --- | --- | --- |
| **Startup** | "Has the app finished starting?" | Kills and restarts the container if it never succeeds. Disables the other two probes until it passes |
| **Liveness** | "Is the app still alive?" | **Restarts** the container |
| **Readiness** | "Can it serve traffic right now?" | **Removes the pod from Service endpoints** (no restart) |

> 🧠 **Simple memory trick:** Startup = *"Have you woken up?"* · Liveness = *"Are you alive? If not, I'll restart you."* · Readiness = *"Are you ready for customers? If not, I'll pause traffic."*

### Probe mechanisms

| Type | How it checks | Success when |
| --- | --- | --- |
| `httpGet` | HTTP request to a path and port | Status 200 to 399 |
| `tcpSocket` | Opens a TCP connection | Connection succeeds |
| `exec` | Runs a command inside the container | Exit code 0 |
| `grpc` | gRPC health check | Status SERVING |

### Tuning fields

| Field | Meaning | Default |
| --- | --- | --- |
| `initialDelaySeconds` | Wait before the first probe | 0 |
| `periodSeconds` | How often to probe | 10 |
| `timeoutSeconds` | Probe timeout | 1 |
| `successThreshold` | Passes needed to be marked healthy | 1 |
| `failureThreshold` | Failures before action is taken | 3 |

### Full example with all three probes

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: probe-demo
  labels:
    app: probe-demo
spec:
  containers:
    - name: web
      image: nginx:1.27
      ports:
        - containerPort: 80

      startupProbe:              # gives a slow app up to 30 x 5 = 150 seconds to boot
        httpGet:
          path: /
          port: 80
        periodSeconds: 5
        failureThreshold: 30

      livenessProbe:             # restart if it stops responding
        httpGet:
          path: /
          port: 80
        periodSeconds: 10
        timeoutSeconds: 2
        failureThreshold: 3

      readinessProbe:            # stop sending traffic if not ready
        httpGet:
          path: /
          port: 80
        periodSeconds: 5
        failureThreshold: 3
```

### Other mechanisms (snippets)

```yaml
# TCP check (good for databases)
readinessProbe:
  tcpSocket:
    port: 3306
  periodSeconds: 5

# Command check
livenessProbe:
  exec:
    command: ['cat', '/tmp/healthy']
  periodSeconds: 5
```

### Test it yourself

```bash
kubectl apply -f probe-demo.yaml
kubectl exec probe-demo -- rm /usr/share/nginx/html/index.html   # nginx now returns 403/404
kubectl describe pod probe-demo      # see 'Liveness probe failed' events
kubectl get pods -w                  # watch RESTARTS increase
```

### Good practices

- Use **readiness** for every app behind a Service. It is what makes rolling updates zero-downtime.
- Use **startup** for slow-booting apps (Java, big data loads) instead of huge `initialDelaySeconds` on liveness.
- Keep liveness checks **cheap and independent** of downstream systems. If liveness checks the database and the database is down, Kubernetes restarts *every* pod for no reason.

---

## 8. 🌐 Services

### Why Services exist

Pod IPs change every time pods are recreated. A **Service** gives a group of pods a **stable virtual IP and DNS name** and load-balances across the healthy ones (those that pass readiness). It finds pods using a **label selector**.

Every Service gets a DNS name: `<service>.<namespace>.svc.cluster.local` (inside the same namespace just `<service>`).

All examples below target pods like this one (label `app: my-app`, listening on **port 80**):

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  labels:
    app: my-app
spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
```

> 🔑 **Port terms:** `port` is the Service port, `targetPort` is the container port the traffic is forwarded to, and `nodePort` is the port opened on every node (30000 to 32767).

### Service types at a glance

| Type | Accessible from | Typical use | Example access |
| --- | --- | --- | --- |
| **ClusterIP** | Inside the cluster only | Service-to-service communication | `http://backend-service:8080` |
| **NodePort** | Outside, via any node IP | Testing, small setups | `http://<node-ip>:30080` |
| **LoadBalancer** | Internet via a cloud load balancer | Production public apps | `http://<external-ip>` |
| **Headless** | Inside, returns pod IPs directly | StatefulSets, databases, custom discovery | `pod-0.my-headless-svc` |
| **ExternalName** | Inside, maps to an external DNS name | Reaching outside systems by an internal name | `external-db` |

### 8.1 ClusterIP (default)

Gives the Service an internal-only virtual IP.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-clip-svc
spec:
  type: ClusterIP            # optional, it is the default
  selector:
    app: my-app              # must match the pod labels
  ports:
    - protocol: TCP
      port: 80               # Service port
      targetPort: 80         # container port (fixed: it was 8080 earlier, but the pod listens on 80)
```

### 8.2 NodePort

Opens the same port on **every node** and forwards it to the Service (it builds on ClusterIP).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-np-svc
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 31195        # range 30000-32767; omit to auto-assign
```

Access: `http://<NODE_IP>:31195`. On cloud VMs, open that port in the security group.

### 8.3 LoadBalancer

Asks the cloud provider for an external load balancer (it builds on NodePort).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-lb-service
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

Access: `http://<EXTERNAL-IP>:80`. On Minikube run `minikube tunnel`, and on bare metal use MetalLB.

### 8.4 Headless Service 🆕

A **headless** Service has `clusterIP: None`. It gets **no virtual IP and no load balancing**. DNS returns the **individual pod IPs** instead.

**Why?** Stateful apps (databases, Kafka) need to talk to *specific* pods, such as "the primary" or "replica 2". StatefulSets rely on a headless Service to give each pod a stable DNS name.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-headless-svc
spec:
  clusterIP: None            # this one line makes it headless
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 80
```

```bash
# A normal Service returns ONE IP. A headless Service returns ALL pod IPs.
kubectl run dns-test --image=busybox:1.36 --restart=Never -it --rm -- nslookup my-headless-svc
```

With a StatefulSet, each pod gets its own record: `<pod-name>.<headless-svc>.<namespace>.svc.cluster.local`, for example `web-0.my-headless-svc.default.svc.cluster.local`.

### 8.5 ExternalName 🆕

An **ExternalName** Service has **no selector and no pods**. It simply returns a **CNAME** pointing to an outside DNS name.

**Why?** Your apps keep using an internal name such as `external-db`. If the real database moves (say from RDS to another host), you change one Service instead of every app.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: mydb.abc123.ap-south-1.rds.amazonaws.com   # DNS name, not an IP
```

```bash
kubectl exec -it my-pod -- nslookup external-db   # returns a CNAME to the RDS endpoint
```

> ⚠️ ExternalName needs a **DNS name** (not an IP), does no proxying or port mapping, and can cause TLS/Host-header surprises with HTTPS targets.

### Debugging a Service

```bash
kubectl get svc
kubectl get endpoints my-clip-svc      # empty list = selector mismatch or pods not Ready
kubectl describe svc my-clip-svc
```

### Key networking terms

| Term | Meaning |
| --- | --- |
| **Pod IP** | Unique per pod, changes on recreation |
| **Container port** | Port the app listens on inside the pod |
| **Node IP** | IP of the machine; used with NodePort |
| **Node port** | Static port on every node (30000-32767) |
| **Cluster IP** | Virtual internal IP of a Service |
| **External IP** | Public address from a cloud load balancer |

---

## 9. 🎯 Controllers: Keeping Pods Alive

A bare pod is fragile. **Controllers** watch pods and make sure the *desired state* (for example "3 replicas") is always true. Each controller fits a different workload.

| Controller | Best for | Key idea |
| --- | --- | --- |
| **ReplicationController** | Legacy only | Keeps N replicas running |
| **ReplicaSet** | Rarely created directly | Keeps N replicas, with flexible selectors |
| **Deployment** | Stateless apps (web, API) | Manages ReplicaSets, gives rolling updates and rollback |
| **StatefulSet** | Databases, Kafka, ZooKeeper | Stable identity and storage per pod |
| **DaemonSet** | Agents (logs, monitoring) | One pod on every (or selected) node |

### 9.1 ReplicationController (legacy)

The original controller. It ensures the given number of pod copies are running, using **equality-based** selectors only. It is replaced by ReplicaSet.

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: my-rc
spec:
  replicas: 3
  selector:
    app: my-app              # equality-based only
  template:                  # the pod blueprint
    metadata:
      labels:
        app: my-app          # must match the selector
    spec:
      containers:
        - name: nginx
          image: nginx:latest
```

### 9.2 ReplicaSet

The modern replacement. It supports **set-based** selectors (`In`, `NotIn`, `Exists`) through `matchExpressions`, as well as simple `matchLabels`.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: my-rs
spec:
  replicas: 3
  selector:
    matchLabels:             # simple form
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: nginx
          image: nginx:latest
```

The set-based form of the same selector (note `In`, not `NotIn`):

```yaml
  selector:
    matchExpressions:
      - {key: app, operator: In, values: [my-app]}
```

> ⚠️ **Correction:** the earlier notes used `operator: NotIn` with `my-app`. That selector would match every pod *except* `my-app`, so the template's own pods would never be counted and the API server rejects it. The selector must match the template labels.

| Feature | ReplicationController | ReplicaSet |
| --- | --- | --- |
| Selector | Equality-based only | Equality and set-based |
| Flexibility | Limited | Much more flexible |
| API version | `v1` | `apps/v1` |
| Status | Legacy | Used by Deployments internally |

### 9.3 Deployment

A **Deployment** is the standard way to run **stateless** apps. You never manage ReplicaSets yourself. The Deployment creates a ReplicaSet and, on every update, creates a *new* one and shifts pods across gradually.

```
Deployment → ReplicaSet → Pods
```

**Features:** interchangeable pods, scaling, rolling updates with zero downtime, history, and instant rollback.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-deployment
  labels:
    app: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1             # up to 1 extra pod during an update
      maxUnavailable: 0       # never drop below the desired count
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
```

```bash
kubectl apply -f deployment.yaml
kubectl scale deployment my-deployment --replicas=5
kubectl set image deployment/my-deployment nginx=nginx:1.28   # triggers a rolling update
kubectl rollout status deployment/my-deployment
kubectl rollout history deployment/my-deployment
kubectl rollout undo deployment/my-deployment                 # instant rollback
```

### 9.4 Deployment strategies

| Strategy | How it works | Trade-off |
| --- | --- | --- |
| **Recreate** | Kill all old pods, then start new ones | Simple, but causes downtime. Fine for non-critical or dev |
| **Rolling update** (default) | Replace pods gradually using `maxSurge` and `maxUnavailable` | Minimal downtime. Needs readiness probes |
| **Canary** | Send a small share of traffic to the new version first (for example 1 of 10 pods), then expand | Safer, but needs extra tooling or two Deployments |
| **Blue-Green** | Run the full old version (blue) and full new version (green) side by side, then switch the Service selector to green | Instant switch and rollback, but doubles resources |

> 🔄 **Correction:** in blue-green, **blue is the current live version and green is the new one**. The earlier notes had these reversed.

### 9.5 Stateless vs stateful applications

| Stateless | Stateful |
| --- | --- |
| Keeps no data between requests | Must keep data and identity |
| Pods are interchangeable and disposable | Each pod is unique and ordered |
| Example: web server, REST API | Example: PostgreSQL, MongoDB, Kafka |
| Use a **Deployment** | Use a **StatefulSet** |

### 9.6 StatefulSet

A **StatefulSet** gives each pod:

- a **stable name** (`web-0`, `web-1`, `web-2`) that survives restarts,
- its **own persistent volume** (via `volumeClaimTemplates`),
- **ordered** creation (0, 1, 2) and reverse-ordered deletion,
- a **stable DNS name** through a **headless Service**.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-sts-service
spec:
  clusterIP: None              # headless, required by serviceName below
  selector:
    app: my-sts
  ports:
    - port: 3306
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: my-sts
spec:
  serviceName: my-sts-service  # must name an existing headless Service
  replicas: 3
  selector:
    matchLabels:
      app: my-sts
  template:
    metadata:
      labels:
        app: my-sts
    spec:
      containers:
        - name: mysql
          image: mysql:8.0
          env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:      # see section 11
                  name: my-secret
                  key: ROHIT
          ports:
            - containerPort: 3306
          volumeMounts:
            - name: data
              mountPath: /var/lib/mysql
  volumeClaimTemplates:        # one PVC is created per pod automatically
    - metadata:
        name: data
      spec:
        accessModes: ['ReadWriteOnce']
        resources:
          requests:
            storage: 1Gi
```

> 📌 Deleting a StatefulSet does **not** delete its PVCs (data safety). Delete them manually when you are sure.

| Feature | Deployment | StatefulSet |
| --- | --- | --- |
| Nature | Stateless | Stateful |
| Pod identity | Random names, interchangeable | Stable names (`pod-0`, `pod-1`) |
| Scaling | All pods in parallel | Ordered |
| Storage | Shared or none | Dedicated PVC per pod |
| Updates | Rolling | Ordered rolling (highest ordinal first) |
| Needs headless Service | No | Yes |

### 9.7 DaemonSet

A **DaemonSet** runs **one copy of a pod on every node** (or on selected nodes). New nodes automatically get the pod and removed nodes clean it up.

**Use cases:** log collection (Fluentd, Fluent Bit), monitoring agents (Prometheus Node Exporter), network plugins (Calico), storage daemons.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: my-dmnset
spec:
  selector:
    matchLabels:
      app: fluentd
  template:
    metadata:
      labels:
        app: fluentd
    spec:
      # OPTIONAL: restrict to one node. Without this it runs on ALL nodes.
      # nodeSelector:
      #   kubernetes.io/hostname: node01
      containers:
        - name: fluentd
          image: fluentd:latest
          ports:
            - containerPort: 24224
```

> 🛠️ **Correction:** `nodeSelector: hostname: node01` was invalid. The label key must exist on the node, and the built-in one is `kubernetes.io/hostname`. To run on control-plane nodes too, add a **toleration** for their taint.

---

## 10. 🧭 Scheduling: Node Affinity, Pod Affinity and Anti-Affinity

By default the scheduler places pods anywhere with free resources. **Affinity** rules let you influence *where* pods land.

| Mechanism | Controls | Typical question |
| --- | --- | --- |
| **nodeSelector** | Pod → node (simple) | "Run only on nodes labelled `disktype=ssd`" |
| **Node affinity** | Pod → node (expressive) | "Prefer SSD nodes in `ap-south-1a`" |
| **Pod affinity** | Pod → pod (attract) | "Place the web pod near the cache pod" |
| **Pod anti-affinity** | Pod → pod (repel) | "Never put two replicas on the same node" |
| **Taints and tolerations** | Node → pod (repel) | "Only GPU workloads may run here" |

### Hard vs soft rules

- `requiredDuringSchedulingIgnoredDuringExecution` is a **hard** rule. If it cannot be met, the pod stays **Pending**.
- `preferredDuringSchedulingIgnoredDuringExecution` is a **soft** rule. The scheduler tries, and weights (1 to 100) set priority. If it fails the pod still runs.
- `IgnoredDuringExecution` means the rule is checked **only at scheduling time**. A pod already running is not evicted if labels change later.

### 10.1 nodeSelector (simplest)

```bash
kubectl label node node01 disktype=ssd
kubectl get nodes --show-labels
```

```yaml
spec:
  nodeSelector:
    disktype: ssd
```

### 10.2 Node affinity

Same goal as nodeSelector, but with operators (`In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`) and soft rules.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-affinity-demo
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:      # HARD
        nodeSelectorTerms:
          - matchExpressions:
              - key: disktype
                operator: In
                values: ['ssd', 'nvme']
      preferredDuringSchedulingIgnoredDuringExecution:     # SOFT
        - weight: 80
          preference:
            matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values: ['ap-south-1a']
  containers:
    - name: nginx
      image: nginx
```

The pod *must* land on an `ssd` or `nvme` node and *prefers* zone `ap-south-1a`.

### 10.3 Pod affinity (attract)

Schedule a pod **near** other pods that match a label. "Near" is defined by `topologyKey`:

| topologyKey | "Near" means |
| --- | --- |
| `kubernetes.io/hostname` | Same node |
| `topology.kubernetes.io/zone` | Same availability zone |
| `topology.kubernetes.io/region` | Same region |

**Use case:** a web app and its Redis cache on the same node for low latency.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      affinity:
        podAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                  - key: app
                    operator: In
                    values: ['redis']
              topologyKey: kubernetes.io/hostname      # same node as a redis pod
      containers:
        - name: nginx
          image: nginx
```

### 10.4 Pod anti-affinity (repel)

Schedule pods **away** from others. This is the key to **high availability**: spread replicas across nodes or zones so one failure cannot take everything down.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ha-web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ha-web
  template:
    metadata:
      labels:
        app: ha-web
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:   # HARD: one replica per node
            - labelSelector:
                matchLabels:
                  app: ha-web
              topologyKey: kubernetes.io/hostname
          # SOFT alternative (spread across zones when possible):
          # preferredDuringSchedulingIgnoredDuringExecution:
          #   - weight: 100
          #     podAffinityTerm:
          #       labelSelector:
          #         matchLabels:
          #           app: ha-web
          #       topologyKey: topology.kubernetes.io/zone
      containers:
        - name: nginx
          image: nginx
```

> ⚠️ With a **hard** anti-affinity on hostname and 3 replicas, you need **at least 3 nodes**. Otherwise extra pods stay Pending. Use the soft form on small clusters. For even spreading, also look at `topologySpreadConstraints`.

### Taints and tolerations (the reverse view)

Affinity *attracts* pods to nodes. **Taints** let a *node* repel pods, and a **toleration** lets a pod ignore that repulsion.

```bash
kubectl taint nodes node01 dedicated=gpu:NoSchedule
```

```yaml
tolerations:
  - key: dedicated
    operator: Equal
    value: gpu
    effect: NoSchedule
```

A toleration only *allows* scheduling on the node. Combine it with node affinity to *force* pods onto dedicated nodes.

---

## 11. 🔐 ConfigMap and Secret

### What are they?

- A **ConfigMap** stores **non-confidential** configuration (URLs, feature flags, log levels) as key-value pairs.
- A **Secret** stores **sensitive** data (passwords, tokens, keys).

**Why use them?** They separate configuration from the image, so one image runs in dev, test and prod and config changes need no rebuild.

> ⚠️ **Secrets are only Base64-*encoded*, not encrypted.** Anyone who can read the Secret can decode it. In production, enable **encryption at rest**, lock down access with **RBAC**, and consider an external manager (AWS Secrets Manager with External Secrets, or Vault).

### Step 1: Create a ConfigMap

Save as `config.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-cred
data:
  ROHIT: 'redhat'
  USERNAME: 'rohit'
  CITY: 'pune'
```

```bash
kubectl apply -f config.yaml
kubectl get configmap my-cred
kubectl describe configmap my-cred          # fixed: it was 'my-config' earlier

# Or create it imperatively
kubectl create configmap app-config --from-literal=ENV=dev --from-literal=LOG_LEVEL=debug
```

### Step 2: Create a Secret

Secret values must be **Base64-encoded**. Encode them like this:

```bash
echo -n 'redhat' | base64      # cmVkaGF0   (-n avoids encoding a trailing newline)
echo -n 'rohit'  | base64      # cm9oaXQ=
echo -n 'pune'   | base64      # cHVuZQ==
```

Save as `secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-secret
type: Opaque                  # generic key-value Secret
data:
  ROHIT: 'cmVkaGF0'
  USERNAME: 'cm9oaXQ='
  CITY: 'cHVuZQ=='
```

```bash
kubectl apply -f secret.yaml
kubectl get secret my-secret

# Decode a value (fixed example: this decodes ROHIT)
echo 'cmVkaGF0' | base64 --decode
```

Tip: use `stringData:` instead of `data:` to write plain text and let Kubernetes encode it for you.

### Step 3: Use them in a Pod

Three ways to consume them:

| Method | Use when |
| --- | --- |
| `env` with `valueFrom` | You need a few specific keys as env variables |
| `envFrom` | You want **all** keys as env variables |
| **Volume mount** | You want config files; ConfigMap volumes update automatically (env vars do not) |

Save as `pod-with-config-and-secret.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
    - name: my-c
      image: mysql:8.0
      ports:
        - containerPort: 3306
      env:
        - name: MYSQL_ROOT_PASSWORD        # one key from a Secret
          valueFrom:
            secretKeyRef:
              name: my-secret
              key: ROHIT
        - name: USER_NAME
          valueFrom:
            secretKeyRef:
              name: my-secret
              key: USERNAME
        - name: MY_CITY                    # one key from a ConfigMap
          valueFrom:
            configMapKeyRef:
              name: my-cred
              key: CITY
      envFrom:                             # all keys of a ConfigMap
        - configMapRef:
            name: app-config
      volumeMounts:
        - name: config-vol
          mountPath: /etc/app-config
          readOnly: true
  volumes:
    - name: config-vol
      configMap:
        name: my-cred                      # each key becomes a file
```

```bash
kubectl apply -f pod-with-config-and-secret.yaml

# Fixed: pod name is my-pod and the variables start with MYSQL_/USER_/MY_
kubectl exec my-pod -- printenv | grep -E 'MYSQL_|USER_NAME|MY_CITY'
kubectl exec my-pod -- ls /etc/app-config
```

### Best practices

**ConfigMap**
1. Never put confidential data in a ConfigMap.
2. Mounted ConfigMaps update inside running pods (after a short delay). Environment variables need a pod restart.
3. Keep them small (1 MiB limit) and focused.

**Secret**
1. Never commit Secret YAML with real values to Git.
2. Enable **encryption at rest** in the cluster.
3. Restrict access with **RBAC** and prefer volume mounts over env vars (env vars can leak through logs and crash dumps).

---

## 12. 💾 Persistent Storage: PV, PVC and StorageClass

### The concepts

Container storage is **ephemeral**: when a pod dies, its filesystem is gone. Kubernetes solves this with three objects:

| Object | Who creates it | Role |
| --- | --- | --- |
| **PersistentVolume (PV)** | Cluster admin (or automatically) | The actual storage resource (EBS disk, NFS share, local disk), independent of any pod |
| **PersistentVolumeClaim (PVC)** | Developer | A *request* for storage ("I need 5Gi, ReadWriteOnce") |
| **StorageClass** | Cluster admin | A "storage template" that enables **dynamic provisioning** |

**How they connect:** Pod → PVC → PV → real disk. The pod only knows its PVC, and Kubernetes binds the PVC to a matching PV.

**Dynamic provisioning:** when a PVC names a StorageClass, Kubernetes creates the PV (for example an AWS EBS volume) automatically. No admin work is needed.

**Access modes:** `ReadWriteOnce` (one node read/write), `ReadOnlyMany` (many nodes read-only), `ReadWriteMany` (many nodes read/write), `ReadWriteOncePod` (a single pod).

**Reclaim policies:** `Retain` keeps the data after the PVC is deleted, and `Delete` removes the PV and its data. `Recycle` is deprecated.

### Demo: PV and PVC

Prepare the directory on the node:

```sh
mkdir -p /mnt/data
```
```sh
df -hT
```

#### 1. Persistent Volume (PV)

```yaml
apiVersion: v1   # API version used for PersistentVolume resource
kind: PersistentVolume   # Declares this manifest as a PersistentVolume (PV)
metadata: 
    name: my-vol   # Name of the PV (unique identifier in the cluster)

spec: 
  capacity: 
    storage: 5Gi   # The size of the PV (5 Gigabytes)

  volumeMode: Filesystem   # Specifies that the volume will be mounted as a filesystem (not raw block)

  accessModes:
      - ReadWriteOnce   # Only one node can mount this volume for read/write at a time

  persistentVolumeReclaimPolicy: Retain   # What happens when the PVC is deleted:
                                          # Retain → Keep the data
                                          # Delete → Remove the PV and data
                                          # Recycle → Wipe and make PV available again (deprecated)

  storageClassName: rohit   # StorageClass name associated with this PV (used for dynamic provisioning)

  local:
    path: /mnt/data   # Path on the node’s local filesystem where data will be stored

  nodeAffinity:   # Ensures the PV is only usable on specific nodes
    required:
      nodeSelectorTerms: 
        - matchExpressions:
            - key: kubernetes.io/hostname   # Node label key used for selection
              operator: In                  # Operator meaning "must be in this list"
              values: ["controlplane"]      # Only the node with hostname "controlplane" can use this PV

```

#### 2. Persistent Volume Claim (PVC)

```yaml
apiVersion: v1   # API version for PersistentVolumeClaim resource
kind: PersistentVolumeClaim   # Declares this manifest as a PVC
metadata: 
    name: my-pvc   # Name of the PVC (unique identifier in the namespace)

spec: 
  accessModes:
    - ReadWriteOnce   # Access mode: the PVC requires a volume that can be mounted read/write by only one node

  resources:
    requests:
      storage: 5Gi   # The PVC is requesting 5Gi of storage

  storageClassName: rohit   # Must match the PV's storageClassName so that it binds correctly

  volumeName: my-vol   # Explicitly binds this PVC to the PersistentVolume named "my-vol"

```

#### 3. Pod using the PVC

```yaml
apiVersion: v1   # API version for Pod resource
kind: Pod        # Declares this manifest as a Pod
metadata: 
  name: my-pod   # Name of the Pod

spec:
  containers:
    - name: nginx   # Container name inside the Pod
      image: nginx:latest   # Container image to run (latest Nginx)
      ports:
        - containerPort: 80   # Exposes port 80 (default HTTP port) inside the container

      volumeMounts:   # Defines where to mount volumes inside the container
        - mountPath: "/usr/share/nginx/html"   # Path inside container where volume will be mounted
          name: my-vol   # Must match the volume name defined below

  volumes:   # Volumes available to the Pod
    - name: my-vol   # Name of the volume (referenced above in volumeMounts)
      persistentVolumeClaim:
        claimName: my-pvc   # PVC name → binds this volume to the PVC "my-pvc"
 
```

#### Testing data persistence

```
kubectl exec -it my-pod -- sh
echo "Persistent Storage Test!" > /usr/share/nginx/html/index.html
exit
kubectl delete pod my-pod
kubectl apply -f pod.yaml   #change the pod name
kubectl exec -it another-pod -- cat /usr/share/nginx/html/index.html
```

Check the binding at any time with `kubectl get pv,pvc`. The PVC status should be **Bound**.

---

## 13. 📈 Autoscaling

| Type | What it scales | Use case |
| --- | --- | --- |
| **HPA** (Horizontal Pod Autoscaler) | Number of pod **replicas** | Handle variable traffic (scale out and in) |
| **VPA** (Vertical Pod Autoscaler) | CPU/memory **requests and limits** of pods | Right-size resource usage |
| **Cluster Autoscaler** | Number of **nodes** | Add nodes when pods are Pending, remove idle nodes |

They work together: HPA adds pods, and when nodes run out of room the Cluster Autoscaler adds nodes.

> HPA calculates utilization against the pod's **CPU request**, so containers **must define `resources.requests`**.

### Practical: HPA

**Step 1: Metrics Server must be running**

```bash
kubectl get deployment metrics-server -n kube-system
```

If it is missing (for example on Killercoda, Minikube or kubeadm), install it. The `--kubelet-insecure-tls` flag is for **labs only**:

```sh
kubectl delete -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml --ignore-not-found && \
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml && \
kubectl -n kube-system patch deployment metrics-server --type='json' -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/0","value":"--kubelet-insecure-tls"}]' && \
kubectl -n kube-system rollout restart deploy metrics-server
```

```sh
kubectl top pods      # check CPU and memory of pods
```

**Step 2: Deployment with resource requests** (`deployment.yaml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 100m
              memory: 200Mi
            limits:
              cpu: 200m
              memory: 300Mi
```

```bash
kubectl apply -f deployment.yaml

# Missing step in the earlier notes: the load test below needs a Service with this DNS name
kubectl expose deployment nginx-deployment --port=80
```

**Step 3: Create the HPA** (`hpa.yaml`)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deployment
  minReplicas: 2
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50     # scale out when average CPU passes 50% of the request
```

```bash
kubectl apply -f hpa.yaml
```

**Step 4: Verify and load test**

```bash
kubectl get hpa

kubectl run -i --tty load-generator --image=busybox --restart=Never -- /bin/sh -c 'while true; do wget -q -O- http://nginx-deployment.default.svc.cluster.local; done'

kubectl get pods -w        # in another terminal: watch replicas grow
kubectl get hpa -w         # watch TARGETS and REPLICAS change
```

Stop the load (`Ctrl+C`, then `kubectl delete pod load-generator`). The HPA scales back down after a cool-down period (about 5 minutes by default).

---

## 14. 🚪 Ingress

### What is Ingress?

A LoadBalancer Service gives you **one cloud load balancer per Service**, which is costly. **Ingress** is an API object that provides **HTTP/HTTPS routing** to many Services behind a **single entry point**:

- **Path-based routing:** `/app1` goes to Service 1, `/app2` goes to Service 2.
- **Host-based routing:** `app1.example.com` and `app2.example.com` go to different Services.
- **TLS termination** and more.

> 🧩 An Ingress object is only a set of *rules*. It does nothing without an **Ingress Controller** (NGINX, Traefik, AWS Load Balancer Controller, and so on) that reads the rules and does the routing.

```
Internet → Ingress Controller (load balancer) → Ingress rules → Service → Pods
```

### Install the NGINX Ingress Controller

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml

kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

> ℹ️ The Kubernetes project has announced the retirement of the community **ingress-nginx** controller, and the **Gateway API** is the long-term successor. It is still fine for learning. For new production setups, check the current status and consider other controllers or Gateway API.

### Sample applications

**App1** (Deployment and Service)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app1
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app1
  template:
    metadata:
      labels:
        app: app1
    spec:
      containers:
        - name: app1
          image: hashicorp/http-echo
          args:
            - '-text=Hello from App1'
          ports:
            - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: app1-svc
spec:
  selector:
    app: app1
  ports:
    - port: 80
      targetPort: 5678
```

**App2** (Deployment and Service)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app2
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app2
  template:
    metadata:
      labels:
        app: app2
    spec:
      containers:
        - name: app2
          image: hashicorp/http-echo
          args:
            - '-text=Hello from App2'
          ports:
            - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: app2-svc
spec:
  selector:
    app: app2
  ports:
    - port: 80
      targetPort: 5678
```

### Path-based routing

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: path-based-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - http:
        paths:
          - path: /app1
            pathType: Prefix
            backend:
              service:
                name: app1-svc
                port:
                  number: 80
          - path: /app2
            pathType: Prefix
            backend:
              service:
                name: app2-svc
                port:
                  number: 80
```

### Host / name-based routing

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: host-based-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: app1.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app1-svc
                port:
                  number: 80
    - host: app2.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app2-svc
                port:
                  number: 80
```

### Verify and test

```bash
kubectl get ingress
kubectl describe ing path-based-ingress      # check the annotations and backends (typo fixed)

curl http://<INGRESS-IP>/app1
curl -H 'Host: app1.example.com' http://<INGRESS-IP>/     # test host-based rules without DNS
```

---

## 15. 📋 Quick Cheat Sheet

### Which object should I use?

| I need to... | Use |
| --- | --- |
| Run a stateless app with updates and rollback | **Deployment** |
| Run a database with stable identity and storage | **StatefulSet** + headless Service |
| Run an agent on every node | **DaemonSet** |
| Expose pods inside the cluster | **ClusterIP** Service |
| Reach pods individually by DNS | **Headless** Service |
| Give an external system an internal name | **ExternalName** Service |
| Expose temporarily for testing | **NodePort** Service |
| Expose publicly, one app | **LoadBalancer** Service |
| Route many apps through one entry point | **Ingress** |
| Restart hung containers | **Liveness** probe |
| Hold traffic until the app is ready | **Readiness** probe |
| Protect slow-starting apps | **Startup** probe |
| Spread replicas across nodes | **Pod anti-affinity** |
| Put pods on specific hardware | **Node affinity** |
| Keep data after pod deletion | **PV and PVC** |
| Scale on CPU | **HPA** |

### Troubleshooting flow

1. `kubectl get pods`: is the status Pending, CrashLoopBackOff or ImagePullBackOff?
2. `kubectl describe pod <name>`: read the **Events** at the bottom.
3. `kubectl logs <name>` (add `--previous` after a crash).
4. `kubectl get endpoints <svc>`: empty means selector mismatch or pods not Ready.
5. `kubectl exec -it <pod> -- sh`: test DNS and connectivity from inside.

