# Phase 1: Kubernetes fundamentals

What you get out of this phase: you can explain how a cluster is built, choose the right workload type,
give it a stable address with a Service, limit what a team can use, control where pods run, restrict who can do what, and debug a broken pod
from its symptoms. These are the core Kubernetes interview questions; the short answers are in
[`docs/interview-answers.md`](../docs/interview-answers.md).

Every YAML file in this folder has comments on every line. Read the file before you apply it.

---

## 0. kubectl in 5 minutes

Almost everything in this phase is `kubectl`, the command-line client for the Kubernetes API.
It always follows the same pattern:

```
kubectl <verb> <type> [<name>] [-n <namespace>] [-o <output format>]
```

| Verb | What it does | .NET comparison |
|---|---|---|
| `get` | List objects in a short table | `SELECT` a few columns |
| `describe` | Everything about one object, **plus its recent Events** (the most useful debugging output) | the full row plus its audit log |
| `apply -f file.yaml` | Create or update the objects in a file to match it. Safe to repeat | an upsert |
| `delete` | Remove objects (`delete -f file.yaml` removes everything the file created) | `DELETE` |
| `logs` | stdout/stderr of a container | the console output |
| `exec -it <pod> -- sh` | Open a shell inside a running container | remote desktop into the process' box |

Flags you will see everywhere:

| Flag | Meaning |
|---|---|
| `-n <namespace>` | Which namespace. Without it you get `default` |
| `-A` | All namespaces |
| `-o wide` | More columns: for pods, the **NODE** it runs on and its IP |
| `-o yaml` | The full stored object, including fields Kubernetes filled in and its `status` |
| `-l app=web` | Only objects with this label (a "label selector") |
| `-w` | Watch: keep printing changes until you press Ctrl+C |

Type names have short forms: `po` pods, `deploy` deployments, `rs` replicasets, `sts` statefulsets,
`ds` daemonsets, `svc` services, `ns` namespaces, `pvc` persistentvolumeclaims.
`kubectl api-resources` lists them all (SHORTNAMES column).

**`deploy/web` = `<type>/<name>`.** Same as `deploy web` with a space; the slash form lets you mix types in
one command (`kubectl get deploy/web svc/web`). It's not a URL: kubectl turns it into the API call
`GET /apis/apps/v1/namespaces/<ns>/deployments/web` (add `-v=6` to any command to see the real URL).
- Several Deployments: each has its own name, so `deploy/web`, `deploy/api`. Names are unique per type
  **per namespace**, so `-n` is part of the address too.
- Several types with the same name: qualify with the API group, `<type>.<group>/<name>`. Your cluster
  really has two "pods": `pods` (core `v1`, the real pods) and `pods.metrics.k8s.io` (CPU/memory
  readings from metrics-server, what `kubectl top` reads). Plain `pods` means the core one. CRDs can
  clash the same way, e.g. Knative's `services.serving.knative.dev` vs the core `services`.

**Which cluster am I talking to?** kubectl can know several clusters. Your config file (`~/.kube/config`)
holds a list of **contexts** (a context = a cluster + your user there + a default namespace). Every command goes to
the *current* context. Running a command against the wrong cluster is a classic production accident,
so get used to checking:

```powershell
kubectl config get-contexts        # all contexts; the current one has a * in front
kubectl config current-context     # just the current one
```

---

## Setup: a throwaway 3-node cluster

Scheduling only gets interesting with several nodes, so this phase uses a **separate** small cluster
called `sched`, not your main `minikube` cluster. You delete it at the end.

```powershell
minikube stop                                                    # optional: pause the main cluster to free RAM
minikube start -p sched --nodes 3 --cpus 2 --memory 2g --cni=calico
minikube -p sched addons enable metrics-server                   # for `kubectl top` in the debugging section
kubectl config use-context sched
```

What each part does:

- **`minikube stop`**: stops the main cluster without deleting it (`minikube start` brings it back as it was).
  Both together need about 14 GB for Docker (8 GB main + 3 x 2 GB here); skip this if you have the RAM.
- **`-p sched`**: "profile". A minikube profile is a separate cluster with its own name. Your main cluster
  is the profile `minikube`. Every minikube command for this cluster needs `-p sched`.
- **`--nodes 3`**: three nodes (each is a Docker container pretending to be a machine). They are named
  `sched` (the control plane), `sched-m02` and `sched-m03`. The exercises use these names.
- **`--cpus 2 --memory 2g`**: per node.
- **`--cni=calico`**: the network plugin, as in the main cluster (see the STEP 1 comment in `scripts/bootstrap.ps1`).
- **`addons enable metrics-server`**: installs the component that collects current CPU/memory per pod.
- **`kubectl config use-context sched`**: makes `sched` the current context. `minikube start` already
  does this for you; running it yourself is a good habit.

**When you're done with the whole phase:**

```powershell
minikube delete -p sched                  # deletes the cluster and everything in it
kubectl config use-context minikube       # point kubectl back at the main cluster
minikube start                            # if you stopped the main cluster earlier
```

---

## 1. Anatomy: node, pod, container, control plane

**Goal:** see the parts of a cluster with your own eyes, including the control plane, which managed
services (AKS, EKS) hide from you.

```powershell
kubectl get nodes -o wide
```

Lists the machines. Columns to notice: `ROLES` (`control-plane` = runs the cluster's brain),
`VERSION` (the kubelet version on that node), `INTERNAL-IP`, `CONTAINER-RUNTIME`.

```powershell
kubectl get pods -n kube-system -o wide
```

`kube-system` is the namespace where Kubernetes runs its own components. You'll see:

| Pod | What it is |
|---|---|
| `etcd-sched` | The database holding the entire cluster state |
| `kube-apiserver-sched` | The API every client talks to (kubectl, the kubelets, controllers). The only thing that talks to etcd |
| `kube-scheduler-sched` | Picks a node for each new pod |
| `kube-controller-manager-sched` | The control loops that make reality match the YAML (e.g. "3 replicas wanted, 2 exist: create one") |
| `kube-proxy-...` (one per node) | Programs each node so Service IPs reach the right pods |
| `calico-node-...` (one per node) | The CNI: pod networking and NetworkPolicy |
| `coredns-...` | DNS inside the cluster: turns `db.workloads.svc` into an IP |

The first four end in `-sched` because they are **static pods** on the node `sched` (see below).
The NODE column shows they all run on the control-plane node.

```powershell
minikube -p sched ssh
```

Opens a shell **on the node itself** (the "machine"). The prompt changes; you are now in Linux (bash),
not PowerShell.

```bash
sudo ls /etc/kubernetes/manifests
```

Four files: `etcd.yaml`, `kube-apiserver.yaml`, `kube-controller-manager.yaml`, `kube-scheduler.yaml`.
The control plane is defined by plain files on disk. `sudo` = run as root (the folder is root-only).

```bash
sudo crictl ps
```

`crictl` talks directly to the container runtime, the program that actually runs containers. Below
Kubernetes, pods are just containers: you'll see the same components as containers here.

```bash
sudo cat /var/lib/kubelet/config.yaml | grep staticPodPath
```

Prints `staticPodPath: /etc/kubernetes/manifests`. The **kubelet** (the agent on every node that runs
pods) watches that folder and runs whatever pod files it finds there. These are **static pods**:
they need no API server, which is how the API server itself can be started (it can't create itself through
its own API).

**Static pod exercise.** Create your own static pod by dropping a file in that folder:

```bash
sudo cp /dev/stdin /etc/kubernetes/manifests/static-web.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata: { name: static-web, namespace: default }
spec:
  containers: [{ name: web, image: nginx:1.27-alpine }]
EOF
exit
```

- `<<'EOF' ... EOF` (a "heredoc") feeds the lines in between to the command as its input.
- `sudo cp /dev/stdin <file>` copies that input into the file **as root**. (The more obvious
  `sudo cat > file` fails: the `>` redirection runs as your normal user, who can't write there.)
- `exit` leaves the node and takes you back to PowerShell.

```powershell
kubectl get pods
```

You see `static-web-sched`: your pod name plus the node name. This is a **mirror pod**, a read-only
copy the kubelet publishes to the API so you can see it. The kubelet owns it, not the API server.
There is still only **one** running pod (one nginx container on the node). The mirror pod is just a record
in the API describing it, like a process listed in Task Manager: the listing isn't a second process.
You can tell a mirror pod by its annotations and owner, e.g. on the API server's own pod:
`kubectl get pod -n kube-system kube-apiserver-sched -o yaml` shows `kubernetes.io/config.source: file`,
a `kubernetes.io/config.mirror` annotation, and `ownerReferences` pointing to `Node/sched`.

```powershell
kubectl delete pod static-web-sched
kubectl get pods
```

It comes straight back. Deleting removed only the mirror copy; the file is still on the node, so
the kubelet publishes it again.

```powershell
minikube -p sched ssh "sudo rm /etc/kubernetes/manifests/static-web.yaml"
```

Runs one command on the node without an interactive shell. Removing the file is the only real way to
delete a static pod. Check with `kubectl get pods`: gone after a few seconds.

**Static pods are per node, not "control plane only".** Every node's kubelet has a static pod folder.
On the workers it's simply empty; check with
`minikube -p sched ssh -n sched-m02 "sudo grep staticPodPath /var/lib/kubelet/config.yaml"`. A static pod
runs on whichever node you put its file on. The control plane runs on the control-plane node only
because that's where kubeadm (the tool minikube uses to build the cluster) put those four files.

To try it on a worker, open a shell on that node instead. `minikube -p sched node list` shows the node
names, and `-n` picks one:

```powershell
minikube -p sched ssh -n sched-m02
```

Repeat the exercise there: the mirror pod is then called `static-web-sched-m02`. To clean up, run
`minikube -p sched ssh -n sched-m02 "sudo rm /etc/kubernetes/manifests/static-web.yaml"`.
How you'd reach a node outside minikube: real clusters have no `minikube ssh`. Use plain SSH (often via
a bastion host), the cloud's remote-command tool (Azure `az vmss run-command`, AWS SSM Session
Manager), or `kubectl debug node/<name> -it --image=busybox:1.37`. The last one starts a helper pod on
that node with the node's disk mounted at `/host`, so the folder would be `/host/etc/kubernetes/manifests`.

What you give up compared with a normal pod (all because the API server doesn't own it):

- **No scheduler.** It never moves. If the node dies, the pod is gone; nothing recreates it elsewhere.
- **No Deployment features.** No replicas, no rolling update, no rollback. You change it by editing the
  file on each node, which means SSH or config-management tools, not kubectl or Git.
- **It can't use other API objects.** No ConfigMaps, Secrets or ServiceAccounts; the kubelet can't look
  them up without the API.
- **It bypasses the API's control.** The kubelet runs it even if the API would have rejected the pod.
  Write access to a node's manifest folder is therefore as powerful as cluster-admin on that node:
  protect it.

**When to use them:** only for things that must run **before the API server exists, or keep running when
it's down**:

- **The control plane itself**: etcd, kube-apiserver, controller-manager, scheduler. kubeadm, minikube,
  RKE2 and OpenShift all work this way.
- **The load balancer in front of several API servers** in a self-managed high-availability cluster,
  e.g. kube-vip or haproxy+keepalived. Clients reach the API through it, so it can't depend on the API.
- **Standalone kubelet** on edge or IoT devices: a kubelet with no cluster at all, used as a process
  supervisor that runs pods from local files.

**For everything else ("one copy on every node", e.g. log or monitoring agents) use a DaemonSet**. It's
managed through the API, so you get rolling updates, RBAC, GitOps and visibility. Alloy, kube-proxy and
Calico in this lab are all DaemonSets or Deployments, not static pods.

**Managed clusters (AKS/EKS/GKE):** the provider runs the control plane on its own machines, outside
your nodes. You won't find kube-apiserver pods in `kube-system`, and you would almost never create a
static pod there.

**Interview:** "What's a static pod?", "What are the control-plane components?", "Static pod vs DaemonSet?"
("Static pods are for things that must start without the API server, mainly the control plane and its
load balancer. For anything else that runs on every node I use a DaemonSet, because it's managed
through the API.")

---

## 2. Workload types

**Goal:** see how each workload type behaves differently. Read [`workloads.yaml`](workloads.yaml) first:
it explains every field.

| Type | For | Pod names | What makes it special |
|---|---|---|---|
| Deployment | Stateless apps (APIs, frontends) | random: `web-7d9f...-x2k4p` | interchangeable replicas, rolling updates |
| StatefulSet | Databases, queues | stable: `db-0`, `db-1` | fixed identity, a disk per pod, ordered start |
| DaemonSet | Per-node agents (logs, metrics) | random, one per node | runs on every node automatically |
| Job | Run once to completion | random | finished = success, not restarted |
| CronJob | Run a Job on a schedule | `report-<time>-...` | creates Jobs, which create pods |

First make sure kubectl points at the 3-node `sched` cluster, not your main one:

```powershell
minikube profile list                 # sched must be "OK" (running), not "Stopped"
kubectl config current-context        # must print "sched"
kubectl get nodes                     # must list sched, sched-m02, sched-m03
```

If it says `minikube`, run `minikube start -p sched` (if stopped), then `kubectl config use-context sched`.
Every `minikube start` (also the one in `bootstrap.ps1`) switches the current context to the cluster it
started, so this is easy to miss. On the 1-node main cluster everything still works, but you'll see only
one `node-agent` pod (one node = one DaemonSet pod) and all pods on the same node.

```powershell
kubectl apply -f workloads.yaml
```

Creates the namespace `workloads` and one object of each type. `apply` prints one line per object
(`created`, or `unchanged`/`configured` if you run it again).

```powershell
kubectl get deploy,sts,ds,job,cronjob -n workloads
```

Several types at once, separated by commas. Compare READY/DESIRED columns: the DaemonSet's desired count
is 3 because there are 3 nodes; you never set it.

```powershell
kubectl get pods -n workloads -o wide
```

What to observe:
- `web-...` pods: random suffixes. They are interchangeable, so their names don't matter.
- `db-0`, `db-1`: fixed names. `db-1` was only created after `db-0` was Ready (ordered start).
- `node-agent-...`: exactly one on each node (NODE column).
- `migrate-...`: status `Completed`. The Job ran once and stopped.
- `report-...`: a new one appears every minute (the CronJob).

More to look at:

```powershell
kubectl get pvc -n workloads                       # data-db-0 and data-db-1: one disk per StatefulSet pod
kubectl logs -n workloads -l app=node-agent        # each agent prints the node it runs on
kubectl get jobs -n workloads -w                   # watch the CronJob create a Job every minute; Ctrl+C to stop
```

**Rolling update and rollback.** Change the image and watch Kubernetes replace pods without downtime:

```powershell
kubectl -n workloads set image deploy/web web=nginx:1.27
kubectl -n workloads rollout status deploy/web
kubectl -n workloads get rs
kubectl -n workloads rollout history deploy/web
kubectl -n workloads rollout undo deploy/web
```

- **`set image deploy/web web=nginx:1.27`**: in Deployment `web`, set container `web`'s image to
  `nginx:1.27` (it was `nginx:1.27-alpine`). Any change to the pod template starts a rollout.
  `deploy/web` = the Deployment's name (`metadata.name`); the `web=` before the image = the
  **container's** name (`containers[].name`). Both happen to be "web" here.
  **Where does it change?** Only in the cluster: the Deployment object stored in the API server (etcd),
  field `spec.template.spec.containers[web].image`. Your `workloads.yaml` on disk is **not** touched.
  The file and the cluster now disagree ("drift"). See it:
  ```powershell
  kubectl -n workloads get deploy web -o jsonpath="{.spec.template.spec.containers[0].image}"   # nginx:1.27
  $env:Path += ";C:\Program Files\Git\usr\bin"   # kubectl diff calls a `diff` program; Git for Windows has one
  kubectl diff -f workloads.yaml       # shows what `apply` would change back: 1.27 -> 1.27-alpine
  ```
  Running `kubectl apply -f workloads.yaml` again would put `nginx:1.27-alpine` back.
- **`rollout status`**: only **watches**; it starts nothing. The rollout already began the moment `set image`
  changed the Deployment: kubectl returned immediately and the Deployment controller (inside the cluster)
  does the work in the background. Ctrl+C stops watching, not the rollout. It waits and reports progress until the rollout finishes. With `maxSurge: 1,
  maxUnavailable: 0` it adds one new pod, waits until it is Ready, removes one old pod, and repeats.
  CI/CD pipelines run this command to fail the deployment if the rollout gets stuck.
- **`get rs`**: two ReplicaSets now, one per version. The old one is scaled to 0 but kept, which is
  what makes rollback instant.
- **`rollout history`**: the list of revisions. CHANGE-CAUSE is empty unless you annotate it; in a
  GitOps setup your Git history is the real record.
- **`rollout undo`**: go back to the previous revision (it scales the old ReplicaSet up again).

`set image` is an **imperative** change: a command, not a file. Fine for learning. In the GitOps phases
you change the image in Git instead, and Argo CD would undo a manual `set image`.

**Clean up:** keep the namespace for section 3, which uses the `web` Deployment. Afterwards:
`kubectl delete namespace workloads` (deletes everything inside, including the disks).

**Interview:** "Which workload types do you know, and when do you use each?", "How does a rolling update work?"

---

## 3. Services: a stable address for pods
 
**Goal:** reach the `web` pods by a name that never changes, see how a Service picks its pods, and watch
an unhealthy pod drop out of the traffic. Read [`services.yaml`](services.yaml) first.

A Service is **not a workload**: it runs nothing. Pods get a new IP every time they're recreated, so a
Service gives them one fixed name and IP, and forwards to whichever matching pods are healthy right now.

| Type | Reachable from | Typical use |
|---|---|---|
| `ClusterIP` (default) | inside the cluster only | service-to-service calls (frontend -> API) |
| `NodePort` | `<any node IP>:30000-32767` | building block; quick tests |
| `LoadBalancer` | a cloud load balancer's IP | exposing one service on AKS/EKS |
| Headless (`clusterIP: None`) | DNS returns pod IPs directly | StatefulSets (`db` in workloads.yaml) |
| `ExternalName` | DNS alias to an outside name | pointing at a managed database |

For web traffic from outside you normally put **one** Ingress or Gateway (a single load balancer routing by
hostname/path) in front of many ClusterIP Services, instead of one LoadBalancer per Service.

**A real-life example: an online shop on AKS.** Three node VMs in an Azure VNet subnet, two apps:

```
                    customer's browser: https://shop.contoso.com
                                  │  DNS: shop.contoso.com -> 20.50.60.70
                                  ▼
 Azure Load Balancer  20.50.60.70 (public IP)          <- created by Kubernetes for the ONE LoadBalancer Service
                                  │  forwards to any healthy node
                                  ▼
 node VMs   10.224.0.4 / .5 / .6 : 31443               <- NODE IPs: the only addresses the VNet can route to
                                  │  kube-proxy rules on that node
                                  ▼
 gateway pods (e.g. Envoy Gateway)                     <- reads the HTTP host/path, picks a Service
                                  │  http://frontend.shop:80
                                  ▼
 Service frontend  ClusterIP 10.0.12.7                 <- internal only
                                  ▼
 frontend pods  10.244.1.15 / 10.244.2.9               <- POD IPs
                                  │  http://cart.shop:80  (internal call, never leaves the cluster)
                                  ▼
 Service cart  ClusterIP 10.0.40.2  ->  cart pods
```

What you'd actually write:
- `frontend` and `cart`: a Deployment plus a **ClusterIP** Service each. No node IPs, no NodePorts.
- The gateway: installed once with Helm. Its chart creates **one** Service of type **LoadBalancer**; Azure sees
  it and creates the load balancer and public IP, forwarding to every node (the drawing shows the general
  node IP:nodePort form; see "Why a port at all?" below for Azure's shortcut). Nobody types a node IP.
- A route (`HTTPRoute`, or an `Ingress` in older setups): "host `shop.contoso.com` -> Service `frontend`, port 80".
- DNS: an A record `shop.contoso.com -> 20.50.60.70` (often automated by external-dns).

**How does frontend reach the right app?** By **name**. Each app has its own Service, so its own name and
its own ClusterIP: `cart -> 10.0.40.2`, `auth -> 10.0.40.9`. The frontend's config says `CART_URL=http://cart`,
`AUTH_URL=http://auth`; DNS turns the name into that Service's IP. Two Services can never share a ClusterIP
(the API refuses: "provided IP is already allocated"). One Service can't route `/cart` and `/auth` to
different apps either: it only sees IP and port, not URLs. Routing by path or hostname is the gateway's job.
A gateway doesn't replace the per-app Services, it **uses** them: each route ends in `backendRefs: [{ name: cart }]`,
a Service name, and that Service is how the gateway finds cart's pods. What's shared is the **gateway's own**
Service (the one LoadBalancer), the single front door for all apps.

So node IPs are **plumbing**: they're the cluster's doors to the outside network, because the node VMs are the
only things the VNet knows about. Pod IPs and ClusterIPs exist only inside the cluster. You rarely touch node IPs
yourself; the cloud load balancer uses them. Office comparison: node IP = the building's street address,
ClusterIP = an internal phone extension ("Sales"), pod IP = the desk where a salesperson sits today.

```powershell
kubectl apply -f workloads.yaml      # if you deleted the namespace after section 2
kubectl apply -f services.yaml
kubectl get svc -n workloads
```

```
NAME           TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
db             ClusterIP   None             <none>        6379/TCP       ...   <- headless
web            ClusterIP   10.97.177.89     <none>        80/TCP         ...   <- virtual IP, stable
web-nodeport   NodePort    10.106.195.126   <none>        80:30080/TCP   ...   <- port 80 inside, 30080 on nodes
```

**How it finds its pods: labels.** `selector: { app: web }` matches every pod with that label. The result
is kept in **EndpointSlice** objects, one IP per pod plus a `ready` flag:

```powershell
kubectl describe endpointslice -n workloads -l kubernetes.io/service-name=web
```

Three addresses, each `Ready: true`. **kube-proxy** on every node turns this list into network rules
(iptables), so a packet to the Service IP is rewritten to one of the ready pod IPs. No proxy process sits in
the path; the Service IP is "virtual" and you can't ping it.

Optional, look under the hood: the actual rules kube-proxy wrote on a node:

```powershell
minikube -p sched ssh -n sched-m02 "sudo iptables-save -t nat | grep 'workloads/web:http'"
```

- `KUBE-SERVICES -d 10.111.43.200 --dport 80 -j KUBE-SVC-...`: "a packet TO the ClusterIP, port 80: jump to
  this Service's chain".
- `KUBE-SVC-... --probability 0.333 / 0.5 / (rest)`: pick one pod at random. 1/3, then 1/2 of the rest, then
  the remainder = an even 1/3 each. That's all the "load balancing" is.
- `KUBE-SEP-... -j DNAT --to-destination 10.244.5.94:80`: rewrite the destination to that pod's IP.

So the ClusterIP is replaced by a pod IP **on the sender's own node**, before the packet leaves it. On the
network you only ever see pod IPs. A NodePort (`grep 30080`) jumps into the same kind of chain: it's a
second entrance to the same rules, not a hop through the ClusterIP.

**Call it from inside the cluster.** Start a throwaway pod with a shell in the same namespace:

```powershell
kubectl run -it tmp --rm --restart=Never --image=busybox:1.37 -n workloads -- sh
```

- `run -it tmp` creates a pod named `tmp` and attaches your terminal to it (`-i` input, `-t` terminal).
- `--rm` deletes the pod when you exit; `--restart=Never` makes it a plain pod, not a Deployment.
- `-- sh` is the command to run in it: a shell. You're now inside the cluster network.

```sh
wget -qO- http://web | grep title                      # <title>Welcome to nginx!</title>
nslookup web.workloads.svc.cluster.local                # ONE address: the Service's virtual IP
nslookup db.workloads.svc.cluster.local                 # TWO addresses: the pod IPs (headless)
nslookup db-0.db.workloads.svc.cluster.local            # one specific StatefulSet pod
exit
```

- **`http://web` works because of DNS.** Every Service gets `<name>.<namespace>.svc.cluster.local`. From
  the same namespace the short name `web` is enough; from another namespace use `web.workloads`.
- The difference between ClusterIP and headless is visible in the DNS answers: one virtual IP vs. the pods
  themselves.

**NodePort: one port on every node.** The `web` pods run on only some nodes, yet every node answers:

```powershell
kubectl get pods -n workloads -l app=web -o wide                                # note which nodes have pods
minikube -p sched ip -n sched                                                   # the control-plane node's IP
minikube -p sched ssh "curl -s -o /dev/null -w '%{http_code}\n' http://<that IP>:30080"   # 200
```

The `curl` runs on a node (the Docker network the nodes live on isn't reachable from Windows), and it
returns `200` even from a node with no web pod on it: kube-proxy forwards the request to a node that has
one. A cloud LoadBalancer Service works the same way: the cloud load balancer sends traffic to the
NodePort on the nodes.

**Why a port at all?** The public IP belongs to the **load balancer**, not to the nodes. Behind it, every node
has only **one** IP, shared by everything on that node: all your Services, the kubelet (10250), SSH. So the
load balancer needs something on the node that means "this Service and no other": a port. One building
address, and the nodePort is the apartment number. It comes from a reserved range (30000-32767) so it
never clashes with real programs on the node, and Kubernetes hands out a unique one per Service.
Where NodePorts are used:
- **Under LoadBalancer Services:** AWS NLB (instance mode) and on-prem load balancers (F5, HAProxy, MetalLB
  setups) send to node IP:nodePort exactly as drawn above. Azure's standard load balancer takes a shortcut:
  it delivers packets still addressed to the public IP, and kube-proxy has a rule for that IP too, but the
  nodePort is still allocated.
- **On-prem without a cloud:** point your own load balancer at node IP:nodePort.
- **Quick tests,** as here.
**Who creates that load balancer?** Two different things balance load:
- **kube-proxy** (built in, a DaemonSet on every node): the random pick among pods inside the cluster.
- **The external load balancer** in front of the nodes: not part of Kubernetes. On AKS the control plane's
  cloud-controller-manager creates an Azure Load Balancer automatically when a Service of type
  `LoadBalancer` appears (you pay for it as a normal Azure resource). On EKS the built-in support is basic;
  teams install the **AWS Load Balancer Controller** add-on (Helm) to get NLBs/ALBs. On minikube, bare metal
  or on-prem nothing creates one: `EXTERNAL-IP` stays `<pending>` until you add **MetalLB** (hands out IPs
  from a range you give it) or run `minikube tunnel`.

Some setups skip the nodes entirely: when pods have real VNet IPs (Azure CNI without overlay, AWS VPC CNI),
a load balancer can target pod IPs directly (AWS "IP mode", Azure Application Gateway for Containers).

**Readiness decides who gets traffic.** Break one pod so its readiness probe fails (nginx then has no
page at `/`):

```powershell
$pod = kubectl get pods -n workloads -l app=web -o jsonpath="{.items[0].metadata.name}"
kubectl exec -n workloads $pod -- rm /usr/share/nginx/html/index.html
kubectl get pods -n workloads -l app=web                                         # after ~15s: that pod is 0/1
kubectl describe endpointslice -n workloads -l kubernetes.io/service-name=web   # its IP now has Ready: false
```

- `jsonpath="{.items[0].metadata.name}"` pulls out just the first pod's name, saved in `$pod`.
- The pod keeps **running** (no restart; that would be a liveness probe), but the Service stops sending it
  traffic. Three readiness failures in a row (3 x 5s) flip it.
- The IP stays in the EndpointSlice, marked `Ready: false`, so tools can see it exists but is unhealthy.
- Fix it: `kubectl delete pod -n workloads $pod`. The ReplicaSet creates a fresh pod, which becomes ready.

**`port` vs `targetPort` vs `nodePort`:** clients use `port` (on the Service IP), the container listens on
`targetPort`, and `nodePort` is opened on every node. The lab's Online Boutique has a Service
`frontend-external` (port 80 -> container 8080), which is why the port-forward is `svc/frontend-external 8081:80`.

**`kubectl port-forward`** (used throughout this lab) is a different thing: a tunnel from your laptop through
the API server to one pod, for you alone. Handy for debugging, not a way to publish an app.

**Interview:** "What Service types are there?", "How does a Service know which pods to send traffic to?",
"ClusterIP vs headless?", "Why isn't my pod getting traffic?" (labels don't match the selector, or the
readiness probe fails: check `kubectl describe endpointslice`)

---

## 4. Limit what a namespace can consume

**Goal:** stop one team from using up the whole cluster. Read [`quota.yaml`](quota.yaml) and
[`quota-test.yaml`](quota-test.yaml) first.

- A **ResourceQuota** caps the **namespace total** (all pods together).
- A **LimitRange** sets rules and **defaults per container**.
- Both are checked at **admission**: when a pod is created, before it is stored. A pod that breaks a rule
  is rejected with an error immediately. It doesn't go Pending; it never exists.

**Four things, two levels.** Requests and limits are numbers **each container** declares about itself. Quota and
LimitRange are **admin rules** about those numbers:

| | What it is | Who writes it | Analogy: an office building |
|---|---|---|---|
| **request** | the amount reserved for the container. The scheduler uses it to pick a node; it's guaranteed | the app team, in the pod spec | desks you **book**. The building places you on a floor with enough free bookings |
| **limit** | the hard ceiling at runtime. Over the CPU limit = slowed down; over the memory limit = killed (OOMKilled) | the app team, in the pod spec | the most desks you may **spread into** if they're free. Take more and you're thrown out |
| **ResourceQuota** | a ceiling on the **sum** of all requests/limits in the namespace | the platform/admin team | the **department's total budget**: 10 desks for everyone together |
| **LimitRange** | rules **per container**: max/min, plus **defaults** for containers that state nothing | the platform/admin team | **per-person rules**: nobody books more than 2 desks; say nothing and you get 1 |

Order of checks when a pod is created: LimitRange fills in missing values and checks each container,
then the quota adds the pod to the namespace's running total, then the scheduler finds a node with enough
free **requests**. Limits only matter later, while the container runs.

```powershell
kubectl apply -f quota.yaml
kubectl describe quota -n team-a
kubectl describe limitrange -n team-a
```

`describe quota` shows `Used` vs `Hard` for every limit (all 0 now). `describe limitrange` shows the
default, default request and max values per container.

```powershell
kubectl apply -f quota-test.yaml
```

Two pods; one is accepted, one is rejected:

- **`modest`** (no resources at all) is **accepted**. The LimitRange wrote defaults into it. See them:

  ```powershell
  kubectl -n team-a get pod modest -o jsonpath='{.spec.containers[0].resources}'
  ```

  `-o jsonpath=` prints just one field of the stored object, here the resources of the first container
  (`[0]`). You'll see the defaults it got: requests 50m CPU / 64Mi, limits 200m CPU / 128Mi.

- **`greedy`** is **rejected** with:
  `must be less than or equal to memory limit of 128Mi`.
  It asks for 3Gi but sets **no limit**, so the LimitRange gave it the **default limit of 128Mi**. A request
  can never be larger than the limit, so the pod is invalid. It is rejected before the 512Mi max or the
  quota is even checked.
  **Lesson:** when a LimitRange has defaults, a pod that sets requests but no limits can break in confusing
  ways. Set both.

Try the other rules:
1. Add `limits: { memory: 3Gi }` to greedy and apply again: now the **LimitRange max** rejects it
   ("maximum memory usage per Container is 512Mi").
2. Hit the **quota**: `kubectl -n team-a create deployment many --image=nginx:1.27-alpine --replicas=11`.
   `kubectl -n team-a get deploy many` shows fewer than 11 ready, but no pod is Pending: the rejected pods
   were never created. The reason is only in the ReplicaSet's events:
   `kubectl -n team-a describe rs` (look for "exceeded quota"). In real life this is how "my deployment
   is stuck at 9/11 and there's no error anywhere" happens.

**Clean up:** `kubectl delete namespace team-a` (but do section 6 first, it uses team-a).

**Interview:** "How do you limit resources per namespace?"

---

## 5. Pod placement

**Goal:** control which node each pod runs on. The **scheduler** places every new pod in two steps:
**filter** (remove nodes where it can't run: not enough free CPU/memory, a taint it doesn't tolerate,
a hard rule that doesn't match) then **score** (rank the remaining nodes: preferences, spreading, balance).
A pod no node passes the filter for stays **Pending**, and `kubectl describe pod` says why.

Work through the files in order. **Each file starts with numbered steps**, including the extra commands
(taint, label, cordon, drain) and how to clean up.

| File | Rule | Direction | Use case |
|---|---|---|---|
| [`01-taint-toleration.yaml`](scheduling/01-taint-toleration.yaml) | Taint on a node, toleration on a pod | node repels pods | dedicated nodes (GPU, system) |
| [`02-node-affinity.yaml`](scheduling/02-node-affinity.yaml) | nodeSelector / nodeAffinity | pod is pulled to nodes with labels | SSD, VM size, zone |
| [`03-pod-anti-affinity.yaml`](scheduling/03-pod-anti-affinity.yaml) | podAntiAffinity / podAffinity | pods relative to other pods | replicas on different nodes |
| [`04-topology-spread.yaml`](scheduling/04-topology-spread.yaml) | topologySpreadConstraints | even spread over nodes or zones | high availability across zones |
| [`05-pdb.yaml`](scheduling/05-pdb.yaml) | PodDisruptionBudget | limits voluntary evictions | safe node drains and upgrades |

```powershell
kubectl apply -f scheduling/01-taint-toleration.yaml      # do the taint from the file's steps first
kubectl apply -f scheduling/02-node-affinity.yaml
kubectl apply -f scheduling/03-pod-anti-affinity.yaml
kubectl apply -f scheduling/04-topology-spread.yaml
kubectl apply -f scheduling/05-pdb.yaml
```

The command you will use most here: `kubectl get pods -o wide`, to see the NODE column.
For a Pending pod: `kubectl describe pod <name>` and read the **Events** at the bottom.

**Interview:** "How do you control where pods run?", "What's a PodDisruptionBudget for?"

---

## 6. RBAC: who may do what

**Goal:** give an identity read-only access to one namespace, then prove what it can and can't do.
Read [`rbac/readonly.yaml`](rbac/readonly.yaml) first (it needs the `team-a` namespace from section 4).

```powershell
kubectl apply -f rbac/readonly.yaml
```

Creates a ServiceAccount `viewer` (an identity), a Role `pod-reader` (read pods, logs, services,
configmaps, events, deployments) and a RoleBinding that gives the Role to `viewer`.

```powershell
kubectl auth can-i list pods -n team-a --as=system:serviceaccount:team-a:viewer      # yes
kubectl auth can-i delete pods -n team-a --as=system:serviceaccount:team-a:viewer    # no
kubectl auth can-i list secrets -n team-a --as=system:serviceaccount:team-a:viewer   # no
```

- **`kubectl auth can-i <verb> <resource>`** asks the API server "would this be allowed?" and answers
  yes or no, without doing anything.
- **`--as=...`** means "ask as if I were this identity" (impersonation). You may do this because you are
  the cluster admin. A ServiceAccount's full name is `system:serviceaccount:<namespace>:<name>`.
- **list pods: yes**, because the Role allows `list` on pods.
- **delete pods: no**, because only read verbs (get, list, watch) were granted.
- **list secrets: no**, because the Role deliberately leaves Secrets out. RBAC only allows: whatever
  isn't granted is forbidden.

See everything the identity may do at once:

```powershell
kubectl auth can-i --list -n team-a --as=system:serviceaccount:team-a:viewer
```

**Where are the users?** Kubernetes has **no User objects**. There's no `kubectl get users`, no user table,
no passwords. Kubernetes only does **authorization** (what may this name do?). **Authentication** (who are
you?) is delegated to something outside that vouches for a name and groups:

| Who | How they prove who they are | Name Kubernetes sees |
|---|---|---|
| You, in minikube | a client certificate in `~/.kube/config`, signed by the cluster's CA | `minikube-user`, group `system:masters` (= full admin) |
| People on AKS | Entra ID login (`az aks get-credentials` + `kubelogin`) | the Entra user, and their Entra **groups** |
| People on EKS | AWS IAM (`aws eks update-kubeconfig`), mapped via EKS "access entries" | the IAM role/user, mapped to Kubernetes groups |
| Pods, pipelines | a **ServiceAccount** token | `system:serviceaccount:<ns>:<name>` |

ServiceAccounts are the only identities stored **in** the cluster. For people, a RoleBinding just names a user
or group, and whoever the identity provider says has that name gets the permissions. So "giving access
to someone" means adding them to the right **group** in Entra ID/IAM; the binding to the group is set up
once. Check who you are: `kubectl auth whoami`.

**How does the cluster know about Entra groups?** It doesn't look them up. The groups travel **inside the
login token** (OIDC, the same JWT bearer flow as an ASP.NET Core API with `AddJwtBearer`):

1. Once, at setup, the API server is told to trust one issuer: your Entra tenant's URL plus an app ID
   (`--oidc-issuer-url`, `--oidc-client-id`, `--oidc-groups-claim=groups`). On AKS, `--enable-aad` does
   this for you. It downloads the issuer's **public signing keys**; that's its only contact with Entra.
2. You run kubectl. Your kubeconfig's user entry says "run `kubelogin get-token` to get credentials" (an
   **exec plugin**). kubelogin talks to **Entra directly** from your laptop, not through the API server:
   the first time it opens a browser (MFA, Conditional Access); after that it reuses the cached token and
   refreshes it silently, so the browser only reappears when the refresh token expires. With
   `kubelogin convert-kubeconfig -l azurecli` it reuses your `az login` instead; pipelines use a service
   principal or workload identity, with no browser at all.
3. Entra returns a signed JWT holding your user ID and a `groups` claim: the object IDs (GUIDs) of your groups.
4. kubectl sends it with every request (`Authorization: Bearer ...`).
5. The API server checks the signature with the public keys, plus issuer, audience and expiry. If valid it
   believes the claims. RBAC then compares those group GUIDs with the RoleBindings' `subjects`.

Consequences: removing someone from a group takes effect when their token expires (about an hour), not
instantly. And `name:` in a Group subject must be exactly what the token carries (on AKS, the group's
object ID, not its display name).
EKS differs: the token is a signed AWS STS request, which the cluster verifies by calling AWS, and "access
entries" map the IAM role to Kubernetes groups.

**Log in as `viewer` yourself.** `--as` only simulates. To really use the identity, give kubectl its token:

```powershell
$token = kubectl create token viewer -n team-a --duration=1h      # short-lived token, signed by the cluster
kubectl config set-credentials viewer --token=$token              # a "user" entry in YOUR kubeconfig
kubectl config set-context viewer@sched --cluster=sched --user=viewer --namespace=team-a
kubectl --context viewer@sched auth whoami     # Username: system:serviceaccount:team-a:viewer
kubectl --context viewer@sched get pods        # allowed
kubectl --context viewer@sched get secrets     # Error from server (Forbidden): ... cannot list resource "secrets"
```

- The token goes into a variable, never on screen: it **is** the login.
- A kubeconfig "user" is just a set of credentials (a token, a certificate or a login plugin); a context
  ties it to a cluster. This is how you'd hand a pipeline its own limited access.
- Clean up: `kubectl config delete-context viewer@sched; kubectl config delete-user viewer`.

**Interview:** "How does RBAC work?", "How do you give developers read-only access?" ("Kubernetes doesn't
store users; I integrate the cluster with Entra ID/IAM and bind Roles to **groups**, so access is managed
by group membership, not by editing the cluster. Pods and pipelines get ServiceAccounts with only what
they need.")

---

## 7. Debugging dojo

**Goal:** practise finding the root cause of a broken pod from its symptoms. This is the most valuable
section for interviews and for real on-call.

```powershell
kubectl apply -f debugging/broken.yaml
kubectl get pods -n dojo
```

Eight workloads, eight different failures. **Don't read the YAML first.** For each one, use only the
loop below and write down the root cause before you check the answers.

**The loop:**

1. **`kubectl get pods -n dojo -o wide`**: the overview. STATUS (see the table below), READY (`0/1` = the
   container runs but isn't ready for traffic), RESTARTS (climbing = it keeps crashing or being killed),
   NODE (empty = never scheduled).
2. **`kubectl describe pod <name> -n dojo`**: the most useful command. Read three places:
   - **Events** at the bottom: what Kubernetes tried and what went wrong (scheduling, image pull, probes).
   - **Last State**: if the container died: `Reason` (e.g. `OOMKilled`, `Error`) and `Exit Code`.
   - **Liveness / Readiness** lines: what is checked, on which port and path.
3. **`kubectl logs <name> -n dojo`** shows the app's own output. Add **`--previous`** for the output of
   the *last crashed* attempt: after a crash, plain `logs` shows the new attempt, which may not have
   printed anything yet.
4. **`kubectl get events -n dojo --sort-by=.lastTimestamp`**: all Events in the namespace, oldest first.
   Events are kept for about an hour only.
5. **Look inside:** `kubectl exec -it <name> -n dojo -- sh` opens a shell in the container (`-it` =
   interactive terminal, everything after `--` is the command to run). Many production images have no
   shell at all ("distroless"); then attach a temporary debug container that can see the target's
   processes:
   `kubectl debug -it <name> -n dojo --image=busybox:1.36 --target=<container>`
6. **Resources and Services:**
   - `kubectl top pod -n dojo`: current CPU/memory per pod (from metrics-server).
   - `kubectl get endpointslices -n dojo`: for each Service, the pod IPs it currently sends traffic to.
     A Service with **no endpoints** sends traffic nowhere, even when everything looks green.

**What the STATUS column usually means:**

| STATUS | Usually means | Look at |
|---|---|---|
| `Pending` | No node was chosen: not enough resources, or a placement rule doesn't match | `describe` → Events (scheduler message) |
| `ErrImagePull` / `ImagePullBackOff` | The image can't be downloaded: wrong name/tag, or no access to the registry | `describe` → Events |
| `CreateContainerConfigError` | Something the container needs doesn't exist: a ConfigMap or Secret | `describe` → Events |
| `CrashLoopBackOff` | The app starts and exits, over and over (Kubernetes waits longer between each retry) | `logs --previous`, Last State, exit code |
| `OOMKilled` (in Last State) | Used more memory than its limit; exit code 137 | `describe` → Last State, `top` |
| `Running`, READY `0/1` | Running but the readiness probe fails: gets no traffic | `describe` → Readiness, Events |
| `Running`, RESTARTS climbing | The liveness probe fails, so the kubelet keeps restarting it | `describe` → Liveness, Events |
| `Running`, `1/1`, but requests fail | Nothing is wrong with the pod; look at the Service | `get endpointslices` |

The answers are at the bottom of [`debugging/broken.yaml`](debugging/broken.yaml). The top of that file
also has a glossary explaining every field it uses. In Phase 7 you do the same with `k8sgpt` and compare.

**Clean up:** `kubectl delete namespace dojo`

**Interview:** "A pod is unhealthy. How do you debug it?"

---

## 8. Cluster upgrade drill

See [`upgrade.md`](upgrade.md): simulate an upgrade on minikube, practise draining nodes, and learn the
checklist to talk through in an interview.
