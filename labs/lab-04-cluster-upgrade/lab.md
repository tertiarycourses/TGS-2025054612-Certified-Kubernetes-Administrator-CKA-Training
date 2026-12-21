# Lab 4 — Cluster Upgrade with kubeadm

In this lab you upgrade a kubeadm cluster by one minor version, following the recommended
order: control plane first, then workers, draining each node before the kubelet restart.

**Lab environment (recommended):** this lab's own **KillerCoda scenario**, which provisions a **v1.36** single-node cluster so you can upgrade it to **v1.37** for real.
**Alternative:** the [two-node playground](https://killercoda.com/playgrounds/course/kubernetes-playgrounds/two-node) — but it boots at the newest minor, so see [Where to do a real upgrade](#where-to-do-a-real-upgrade) before you start.

> **Which version do I upgrade to?** Nothing in this lab is hard-coded. Step 1 discovers
> what the cluster runs, Step 2 points apt at the next minor and reads the exact package
> version from `apt-cache madison`. If your cluster is already on the newest minor — which
> is what the shared playground gives you — read
> [Where to do a real upgrade](#where-to-do-a-real-upgrade) first.


## What you must be able to show

| Outcome | How you prove it |
|---|---|
| You know the upgrade order | kubeadm binary, `upgrade apply`, drain, kubelet, uncordon — in that order, control plane before workers |
| You can read the cluster's real version | `kubectl get nodes` and `kubeadm version -o short` before and after |
| You can find the installable versions | `apt-cache madison kubeadm` after pointing apt at the right minor |
| You can tell "nothing to upgrade" from "upgrade failed" | `kubeadm upgrade plan` output |
| The node version changed | `kubectl get nodes` shows a **different** `VERSION` than it did in Step 1 |

> **A `--dry-run` never changes a version.** It prints every file it *would* write and ends
> with `Finished dryrunning successfully`, then `kubectl get nodes` still shows the old
> version. That is the flag working as designed, not a failed lab. To see the `VERSION`
> column actually change, you must start from a cluster that is **below** the newest
> release — see [Where to do a real upgrade](#where-to-do-a-real-upgrade).

---

## Step 1 — Check what you are actually running

```bash
kubectl get nodes
kubeadm version -o short
kubelet --version
cat /etc/apt/sources.list.d/kubernetes.list
```

**Expected result:** both nodes `Ready` on the same version, `kubeadm version -o short`
and `kubelet --version` agreeing, and a sources list ending in `core:/stable:/v1.NN/deb`.

Note two things before you touch anything:

- **The Kubernetes apt repo is pinned to one minor version.** The URL ends in
  `core:/stable:/v1.NN/deb`, and apt can install **only** the versions that one minor
  publishes. Asking for a package from a different minor fails like this:

  ```text
  E: Version '1.35.0-1.1' for 'kubeadm' was not found
  ```

  That is not a broken mirror — it is apt telling you the repo is pointed somewhere else.
  Step 2 repoints it.

- **You cannot upgrade downwards.** Compare `kubeadm version -o short` with the target in
  Step 2. If the cluster is already **newer** than the target (the shared two-node
  playground currently ships `v1.37.x`), skip to
  [Where to do a real upgrade](#where-to-do-a-real-upgrade) instead of installing
  older packages over a running cluster.
---

## Step 2 — Point apt at the target minor, then upgrade the kubeadm binary

Set the target to **exactly one minor above** what Step 1 printed — kubeadm supports one
minor step at a time (v1.36 to v1.37, never v1.35 straight to v1.37). The example below
uses `v1.37`: that is the newest published minor, the one the shared playground already
runs, and the target for this lab's KillerCoda scenario, which provisions a **v1.36**
cluster for you:

```bash
TARGET_MINOR=v1.37          # one minor above what Step 1 printed
LIST=/etc/apt/sources.list.d/kubernetes.list
KEYRING=$(grep -oE '/etc/apt/keyrings/[^] ]+\.gpg' $LIST)
echo "list=$LIST keyring=$KEYRING target=$TARGET_MINOR"

sudo sed -i "s|core:/stable:/v1\.[0-9]*|core:/stable:/${TARGET_MINOR}|" $LIST
curl -fsSL https://pkgs.k8s.io/core:/stable:/${TARGET_MINOR}/deb/Release.key \
  | sudo gpg --yes --dearmor -o "$KEYRING"
sudo apt update
apt-cache madison kubeadm | head -3
```

> **Why `$KEYRING` instead of a fixed filename?** The list line names its own keyring in
> `signed-by=`, and the name includes the minor — on this playground it is
> `/etc/apt/keyrings/kubernetes-1-37-apt-keyring.gpg`. Writing the key to any other file
> leaves the repo unverifiable and `apt update` fails, so read the path out of the list
> file rather than assuming it.

`apt-cache madison` lists the exact package strings that minor publishes, newest first —
for example `1.35.1-1.1`. Never guess this value; read it. Capture it, then install:

```bash
PKG=$(apt-cache madison kubeadm | awk '{print $3}' | head -1)
echo "installing kubeadm=$PKG"
sudo apt-mark unhold kubeadm
sudo apt install -y kubeadm=$PKG
sudo apt-mark hold kubeadm
kubeadm version -o short
```

`kubeadm version -o short` must now show the new version. `$PKG` is used again in Step 5,
so keep this shell open — a new tab or `ssh` session starts without it.

---

## Step 3 — Plan and apply on the control plane

```bash
sudo kubeadm upgrade plan
sudo kubeadm upgrade apply $(kubeadm version -o short) -y
```

**Expected result:** `upgrade plan` prints a table of current versus target version for
each component, and `upgrade apply` ends with
`SUCCESS! Your cluster was upgraded to "vX.Y.Z". Enjoy!`.

`upgrade plan` refuses an unsupported jump before anything changes. `upgrade apply` then replaces the static pods in
`/etc/kubernetes/manifests/` one at a time, health-checking between each. On a 1-CPU
playground node this takes several minutes; slow `[upgrade/health]` waits are normal.

---

## Step 4 — Drain the control plane

```bash
kubectl drain controlplane --ignore-daemonsets
```

**Expected result:** `node/controlplane cordoned`, then `node/controlplane drained`, and
`kubectl get nodes` shows `Ready,SchedulingDisabled`.

Drain evicts regular pods so the kubelet restart does not disrupt running workloads.
`--ignore-daemonsets` is required because DaemonSet pods (kube-proxy, the CNI) are
recreated on the node immediately and would otherwise block the drain.

---

## Step 5 — Upgrade kubelet and kubectl on the control plane

```bash
sudo apt-mark unhold kubelet kubectl
sudo apt install -y kubelet=$PKG kubectl=$PKG
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload
sudo systemctl restart kubelet
kubectl uncordon controlplane
```

**Expected result:** the packages install, the kubelet restarts, and
`node/controlplane uncordoned`. Confirm the node now reports the new version:

```bash
kubectl get nodes
```

**Expected result:** the control plane's `VERSION` column shows the version you upgraded
to — the first visible proof the upgrade worked.

Lost `$PKG` (new shell)? Re-read it with
`PKG=$(apt-cache madison kubeadm | awk '{print $3}' | head -1)`.

---

## Step 6 — Repeat on the worker

> **Single-node environment?** The KillerCoda scenario runs one node, which has already
> been upgraded by Step 5 — there is no `node01`, so skip to the verification below.

node01 has its own apt config, so repoint its repo too. On **node01**:

```bash
TARGET_MINOR=v1.37          # one minor above what Step 1 printed
LIST=/etc/apt/sources.list.d/kubernetes.list
KEYRING=$(grep -oE '/etc/apt/keyrings/[^] ]+\.gpg' $LIST)
echo "list=$LIST keyring=$KEYRING target=$TARGET_MINOR"

sudo sed -i "s|core:/stable:/v1\.[0-9]*|core:/stable:/${TARGET_MINOR}|" $LIST
curl -fsSL https://pkgs.k8s.io/core:/stable:/${TARGET_MINOR}/deb/Release.key \
  | sudo gpg --yes --dearmor -o "$KEYRING"
sudo apt update
PKG=$(apt-cache madison kubeadm | awk '{print $3}' | head -1)
sudo apt-mark unhold kubeadm && sudo apt install -y kubeadm=$PKG && sudo apt-mark hold kubeadm
sudo kubeadm upgrade node
```

`kubeadm upgrade node` is the worker-side command: it refreshes the kubelet config from
the cluster instead of upgrading control-plane components.

Back on **controlplane**:

```bash
kubectl drain node01 --ignore-daemonsets --delete-emptydir-data
```

On **node01**:

```bash
sudo apt-mark unhold kubelet kubectl
sudo apt install -y kubelet=$PKG kubectl=$PKG
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload && sudo systemctl restart kubelet
```

On **controlplane**:

```bash
kubectl uncordon node01
kubectl get nodes
```

Both nodes should report the new version.



---

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `E: Version '1.35.0-1.1' for 'kubeadm' was not found` | The apt repo still points at a different minor. Re-run Step 2's `sed` + `apt update`, then read the real string from `apt-cache madison kubeadm`. |
| `kubeadm was already not on hold` | Harmless. `apt-mark unhold` says the package was not pinned. |
| `upgrade plan` says you are on the latest version | Nothing to upgrade. See [Where to do a real upgrade](#where-to-do-a-real-upgrade). |
| `--dry-run` finished but `kubectl get nodes` shows the old version | Correct: a dry run writes nothing. Use Option A (the scenario's v1.36 cluster) to see the version change. |
| `upgrade apply` refuses the version jump | You skipped a minor. Upgrade one minor at a time. |
| Node stays `SchedulingDisabled` after the upgrade | You drained it and never uncordoned it: `kubectl uncordon <node>`. |

---

## Verification

| Check | Expected |
|---|---|
| Step 1 — starting state | both nodes `Ready`, versions agreeing, repo pinned to one minor |
| Step 2 — repo + binary | `apt-cache madison` lists the target; `kubeadm version` shows it |
| Step 3 — plan and apply | `SUCCESS! Your cluster was upgraded` |
| Step 4 — drain | `Ready,SchedulingDisabled` |
| Step 5 — kubelet | node `VERSION` shows the new version after uncordon |
| Step 6 — worker | both nodes on the new version |

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `E: Version '…' for 'kubeadm' was not found` | The apt repo still points at another minor. Re-run Step 2's `sed` and `apt update`. |
| `apt update` fails to verify the repo | The key went to the wrong file — Step 2 reads the keyring path out of `signed-by=`. |
| `upgrade plan` says you are on the latest version | Nothing to upgrade here — see **Where to do a real upgrade**. |
| `upgrade apply` refuses the version jump | You skipped a minor; upgrade one at a time. |
| Node still shows the old version after Step 5 | The kubelet package was not upgraded or not restarted: `sudo systemctl restart kubelet`. |
| Node left `SchedulingDisabled` | You drained and never uncordoned: `kubectl uncordon <node>`. |

---

## What you learned
- The official kubeadm upgrade order: kubeadm binary, `upgrade apply`, drain, kubelet, uncordon.
- That the Kubernetes apt repo is per-minor, and upgrading a minor means repointing it first.
- How to read the exact installable version with `apt-cache madison` instead of guessing.
- Why `apt-mark hold` is unset and re-set around each step.
- How `kubeadm upgrade node` differs from `kubeadm upgrade apply`.
