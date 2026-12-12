# Cluster upgrade drill

## Simulate it

Start an old cluster, deploy something with a PDB, then upgrade and watch:

```powershell
# "Current" = the version minikube installs by default (its start output says "Kubernetes 1.37.0 is now available").
# Start ONE minor below it, because real upgrades go one minor at a time (see the checklist below).
minikube start -p upg --nodes 2 --kubernetes-version=v1.36.0
kubectl config use-context upg
kubectl get nodes        # BOTH upg and upg-m02 must be Ready before you go on. Note the VERSION column.
kubectl get pods -n kube-system   # expect coredns, kube-proxy x2, kindnet x2 (the CNI) besides the static pods
kubectl apply -f scheduling/04-topology-spread.yaml -f scheduling/05-pdb.yaml

# In a second terminal, prove zero downtime:
kubectl get pods -w

# Option A, the automatic way: minikube upgrades everything for you, hiding the steps.
# Do EITHER this OR the by-hand upgrade further down (option B), not both.
minikube start -p upg --kubernetes-version=v1.37.0
kubectl get nodes
```

**If a node stays `NotReady` with "cni plugin not initialized"** and kube-system has only the four control-plane
static pods (no coredns, kube-proxy or kindnet), the FIRST `minikube start` was interrupted or failed halfway:
`kubeadm init` had started the control plane, but the later steps (install CNI, kube-proxy, CoreDNS, join the second
node) never ran. Running `minikube start` again does not finish them: it sees an existing profile, does a quick
"restart" of the control plane and ignores `--nodes` ("You cannot change the number of nodes for an existing
cluster"). A half-built throwaway cluster is not worth repairing, so start again from nothing:

```powershell
minikube delete -p upg
minikube start -p upg --nodes 2 --kubernetes-version=v1.36.0
```

**If `minikube start` fails with `wait-control-plane: failed while waiting for the kubelet to start`**, look at the
kubelet itself: `minikube ssh -p upg "sudo journalctl -u kubelet --no-pager -n 30"`. If it says
`Failed to start cAdvisor: inotify_init: too many open files`, the cause is **other clusters still running**. Every
minikube node is a Docker container, and they all share ONE Linux kernel (the WSL2 VM). That kernel allows only 128
inotify instances per user (`fs.inotify.max_user_instances`). A kubelet, containerd and many pods each take some,
so the 3-node `sched` cluster can use up the shared pool and leave the new node's kubelet with none. Fix either way:

```powershell
minikube stop -p sched                     # simplest: free the pool (and the RAM)
# or raise the shared kernel limit (lasts until `wsl --shutdown` or reboot):
wsl -u root sysctl -w fs.inotify.max_user_instances=8192
```

To make the higher limit permanent, add `kernelCommandLine = sysctl.fs.inotify.max_user_instances=8192` under
`[wsl2]` in `%UserProfile%\.wslconfig`, then run `wsl --shutdown`. Afterwards `minikube delete -p upg` and start again: the
failed attempt leaves a half-built cluster behind. Interview angle: containers are not VMs. They share the host
kernel, so kernel-wide limits (inotify, PIDs, conntrack) are shared between all of them. This is the same reason
real nodes tune `sysctl`s for busy workloads.

*Why NotReady:* the kubelet reports Ready only when the container runtime says its network is ready, and that needs a
CNI config in `/etc/cni/net.d`. No CNI means no pod IPs, so the node gets the `node.kubernetes.io/not-ready` taint and
every normal pod stays Pending. Only static pods (which use the node's own network) run. Interview angle: "a node is
NotReady right after creation" is very often "the CNI isn't installed or its pods are crashing".

*kubectl version skew:* kubectl supports the API server's minor ±1. Your kubectl is 1.37, so it's fine for a 1.36
cluster. For a much older cluster use `minikube kubectl -p upg -- get pods`, which downloads the matching kubectl.

## Option B: upgrade by hand, the kubeadm way

minikube hides the steps. Self-managed clusters (kubeadm) make you do them, and AKS/EKS do the same steps for you
behind one command, so do it once by hand. Each minikube node is a container you can `minikube ssh` into, just
like SSH into a VM.

**The order is the whole point: control plane FIRST, then workers, one node at a time.** Version skew rule: a
kubelet may be older than the API server but never newer. Upgrading a worker first would give a 1.37 kubelet talking
to a 1.36 API server.

The per-node routine is always the same 4 steps: **drain → upgrade the binaries → restart the kubelet → uncordon.**

Two commands need to know where things are in minikube:
- The kubelet binary lives in `/var/lib/minikube/binaries/<version>/`. On a normal kubeadm VM you would install it with
  `apt install kubelet=1.37.*` instead.
- systemd starts it through the drop-in `/etc/systemd/system/kubelet.service.d/10-kubeadm.conf`, which contains that
  path. Find it with `systemctl show kubelet -p DropInPaths`.

### 0. Start state

```powershell
kubectl get nodes                # both v1.36.0, both Ready (uncordon upg-m02 if you drained it while practising)
kubectl uncordon upg-m02
kubectl get pods -o wide         # where are the spread pods now?
```

Uncordoning does NOT move pods back. The scheduler only places NEW pods and never moves running ones (that is the job
of the separate "descheduler" project). So after an earlier drain, all pods may still sit on `upg`. The next drain
will spread them out again.

### 1. Control plane node `upg`

Step 1a: upgrade the control-plane components (API server, controller-manager, scheduler and etcd are static pods,
so kubeadm rewrites their manifests; it also upgrades kube-proxy and CoreDNS):

```powershell
minikube ssh -p upg
```
```bash
# inside the node (bash). Run line by line, or paste the whole block: bash runs each line in turn.
# Line 1: two commands, ";" separates them. V=v1.37.0 sets a variable (NO spaces around "="), $V reads it.
# Line 2: a one-line for loop that runs curl three times, with $b = kubeadm, then kubelet, then kubectl.
#         curl -s silent, -L follow redirects (dl.k8s.io redirects to a CDN), -O save under the URL's file name.
# NOT /tmp: in the node it is mounted "noexec" (check: mount | grep ' /tmp '), so Linux refuses to run any program
# from it, even as root ("sudo: unable to execute ./kubeadm: Permission denied"). Common hardening, so an
# attacker can't drop a binary into a writable temp dir and run it. The home directory has no such flag.
V=v1.37.0; mkdir -p ~/upgrade && cd ~/upgrade
for b in kubeadm kubelet kubectl; do curl -sLO https://dl.k8s.io/release/$V/bin/linux/amd64/$b; done
chmod +x kubeadm kubelet kubectl
sudo ./kubeadm upgrade plan          # read-only: what would change, is the cluster healthy enough
# kubeadm's preflight runs `kubelet --version` to check that the CURRENT kubelet is within skew of the target.
# minikube keeps kubelet out of $PATH (in /var/lib/minikube/binaries/<version>/), so without this you get
# "[ERROR SystemVerification]: couldn't get kubelet version". `sudo env PATH=...` because sudo resets PATH.
# Prefer this over --ignore-preflight-errors=SystemVerification, which would skip the check instead of passing it.
sudo env PATH="/var/lib/minikube/binaries/v1.36.0:$PATH" ./kubeadm upgrade apply $V   # answer y to the prompt
exit
```

While the API server restarts, `kubectl` fails for a few seconds, but your `get pods -w` app pods keep running.
**Interview point: the data plane does not need the control plane to keep serving.** Pods, kube-proxy rules and CNI
routes are already on the nodes. A control plane outage stops CHANGES (deploys, scaling, rescheduling), not traffic.

Step 1b: upgrade the kubelet on that node. The kubelet restarts, so drain first:

```powershell
kubectl drain upg --ignore-daemonsets --delete-emptydir-data --force
# --force: minikube's storage-provisioner is a BARE pod (no Deployment/ReplicaSet/DaemonSet owns it). Drain refuses by
# default ("cannot delete Pods that declare no controller"): evicting it deletes it FOREVER, since no controller
# recreates it anywhere. --force accepts that. We use no PVCs in this drill; bring it back afterwards with
#   minikube addons disable storage-provisioner -p upg; minikube addons enable storage-provisioner -p upg
# Interview point: never run bare pods in production. They block or are lost in every drain, upgrade and node failure.
# Watch the second terminal: pods move to upg-m02 at most 2 at a time (PDB minAvailable 4 of 6).
# Static pods (API server etc.) are NOT evicted: drain skips mirror pods, the kubelet owns them.
minikube ssh -p upg
```
```bash
V=v1.37.0
sudo mkdir -p /var/lib/minikube/binaries/$V
sudo cp ~/upgrade/kubeadm ~/upgrade/kubelet ~/upgrade/kubectl /var/lib/minikube/binaries/$V/
sudo sed -i "s#binaries/v1.36.0#binaries/$V#" /etc/systemd/system/kubelet.service.d/10-kubeadm.conf
sudo systemctl daemon-reload && sudo systemctl restart kubelet
exit
```
```powershell
kubectl uncordon upg
kubectl get nodes      # upg: v1.37.0, upg-m02: v1.36.0. A legal skew: the kubelet is older, never newer.
```

### 2. Worker node `upg-m02`

Same routine, except a worker runs `kubeadm upgrade node`. It only refreshes the local kubelet config from the
cluster, because there are no control-plane pods to upgrade:

```powershell
kubectl drain upg-m02 --ignore-daemonsets --delete-emptydir-data   # pods go back to upg, 2 at a time
minikube ssh -p upg -n upg-m02
```
```bash
V=v1.37.0; mkdir -p ~/upgrade && cd ~/upgrade     # not /tmp: noexec, see step 1a
for b in kubeadm kubelet; do curl -sLO https://dl.k8s.io/release/$V/bin/linux/amd64/$b; done
chmod +x kubeadm kubelet
sudo env PATH="/var/lib/minikube/binaries/v1.36.0:$PATH" ./kubeadm upgrade node   # PATH: see step 1a
sudo mkdir -p /var/lib/minikube/binaries/$V && sudo cp kubeadm kubelet /var/lib/minikube/binaries/$V/
sudo sed -i "s#binaries/v1.36.0#binaries/$V#" /etc/systemd/system/kubelet.service.d/10-kubeadm.conf
sudo systemctl daemon-reload && sudo systemctl restart kubelet
exit
```
```powershell
kubectl uncordon upg-m02
kubectl get nodes                  # both v1.37.0
kubectl get pods -n kube-system    # all Running; kube-proxy and coredns images now 1.37-era
```

Afterwards, minikube's own profile still says v1.36.0, because you went behind its back. That is the same kind of
drift as `kubectl set image` versus Git. A later `minikube start -p upg` could get confused, so delete the cluster
when the drill is done: `minikube delete -p upg`.

### How the same thing looks on AKS / EKS

Nobody SSHes into nodes there. The steps are identical, but the platform runs them:
- **Control plane:** `az aks upgrade --control-plane-only` / `aws eks update-cluster-version`. The provider upgrades
  the API servers; you can't see or touch them.
- **Nodes: replaced, not patched in place.** The provider adds a NEW node with the new version (surge), then cordons
  and drains an old one (respecting your PDBs, the same drain you just ran) and deletes it, one by one.
  (`az aks nodepool upgrade --max-surge 33%`, EKS managed node group update). Or blue-green: create a whole new node
  pool, drain the old pool, delete it.
- **What can go wrong is the same:** a PDB that allows 0 disruptions (single replica + `minAvailable: 1`) blocks the
  drain, and the upgrade stalls or times out.

### Replace or upgrade in place?

In the cloud the default today is **replace**: nodes are cattle, not pets. It is the same idea as containers: you
never patch a running container, you ship a new image and replace it. Here the "image" is the node OS image
(AKS node image, EKS AMI), with the new kubelet already baked in.

| | Replace (surge / blue-green) | In place (what option B did) |
|---|---|---|
| How | new node with new version joins, old one is drained and deleted | drain, swap binaries, restart kubelet, uncordon |
| Why pick it | every node starts from a known, tested image: no leftover drift. OS patches come along for free. Rollback = stop and keep the old nodes | no spare capacity needed, node keeps its local disks and IP |
| Cost | extra nodes during the upgrade (VM quota, IPs in the subnet) | each node is a "pet" with its own history; a failed half-upgrade leaves you repairing a node |
| Where | AKS (`--max-surge`), EKS managed node groups, GKE surge or blue-green, Karpenter (replaces "drifted" nodes automatically) | bare metal / on-prem kubeadm (you can't conjure a new physical server), edge, labs |

What is still upgraded in place: the **control plane** on managed clusters (the provider does it, you only see the
version change). Both ways need the same thing from your workloads: replicas >= 2, PDBs, readiness probes, no bare
pods, nothing important on a node's local disk.

## The checklist to say in the interview

**Before**
1. Read release notes and the **deprecated API removals** for the target version. Scan manifests and Helm charts:
   `kubectl get --raw /metrics | Select-String apiserver_requested_deprecated_apis` or tools like `pluto` / `kubent`.
2. Check **version skew**: control plane first; kubelets may lag the API server by up to 3 minors (since 1.28), never be newer. Upgrade **one minor at a time**.
3. Check compatibility of add-ons: CNI, CSI drivers, ingress controller, cert-manager, Argo CD, Prometheus operator.
4. Backups: etcd snapshot (self-managed) or Velero for workloads and PVs. GitOps repo is your config backup.
5. Every critical workload has **replicas >= 2, a PDB, readiness probes, anti-affinity/topology spread**. Otherwise drain causes downtime or gets stuck.
6. Do it in dev/staging first. Pick a low-traffic window, announce it.

**During**
1. Control plane first (managed services do this for you).
2. Nodes: **surge/blue-green node pools** preferred (add new nodes, cordon and drain old ones, delete them) over in-place.
3. Watch: pods pending, PDB-blocked drains, error rate and latency dashboards.

**After**
1. Upgrade node pools, add-ons, client tools (`kubectl` within one minor).
2. Verify: `kubectl get nodes`, all system pods healthy, smoke tests, alerts quiet.
3. Rollback plan: control plane downgrades are generally not supported, which is why the "before" part matters.
