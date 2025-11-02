অবশ্যই! 💪 নিচে তোমার জন্য পুরো Kubernetes cluster upgrade প্রক্রিয়াটা একটা সুন্দরভাবে ফরম্যাট করা **`README.md`** ফাইল আকারে সাজিয়ে দিলাম —
তুমি এটা কপি করে তোমার প্রজেক্ট বা নোটে `README.md` নামে রেখে দিতে পারো।

---

````markdown
# 🚀 Kubernetes Cluster Upgrade Guide (v1.33 → v1.34.1)

This guide explains **real-life Kubernetes upgrade steps** for a cluster created with **kubeadm** — including both **Controlplane (Master)** and **Worker Nodes**.

---

## 🧭 Overview

### What will be upgraded:
- `kubeadm`
- `kubelet`
- `kubectl`
- Cluster components (API Server, Controller Manager, Scheduler, etcd)

---

## ⚙️ Step-by-Step Upgrade Process

### 🟩 STEP 1: Check Current Cluster Version
**(Run in Controlplane)**
```bash
kubectl get nodes
kubectl version --short
````

---

### 🟩 STEP 2: Check Available kubeadm Versions

**(Run in Controlplane)**

```bash
sudo apt update
apt-cache madison kubeadm
```

Example output:

```
kubeadm | 1.34.1-1.1 | https://pkgs.k8s.io/core:/stable:/v1.34/deb  Packages
kubeadm | 1.34.0-1.1 | https://pkgs.k8s.io/core:/stable:/v1.34/deb  Packages
```

---

### 🟩 STEP 3: Upgrade kubeadm (Controlplane)

**(Run in Controlplane)**

```bash
sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm=1.34.1-1.1
sudo apt-mark hold kubeadm
kubeadm version
```

---

### 🟩 STEP 4: Plan the Upgrade

**(Run in Controlplane)**

```bash
sudo kubeadm upgrade plan
```

---

### 🟩 STEP 5: Apply the Upgrade

**(Run in Controlplane)**

```bash
sudo kubeadm upgrade apply v1.34.1
```

This upgrades:

* kube-apiserver
* controller-manager
* scheduler
* etcd

---

### 🟩 STEP 6: Upgrade kubelet and kubectl (Controlplane)

**(Run in Controlplane)**

```bash
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=1.34.1-1.1 kubectl=1.34.1-1.1
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

---

### 🟩 STEP 7: Verify Controlplane Node

**(Run in Controlplane)**

```bash
kubectl get nodes
kubectl version --short
```

✅ Controlplane should now show version `v1.34.1`.

---

## 🧱 WORKER NODE UPGRADE (One by One)

### 🟨 STEP 8: Drain the Worker Node

**(Run in Controlplane)**

```bash
kubectl drain worker-node1 --ignore-daemonsets
```

---

### 🟨 STEP 9: SSH into Worker Node

**(Run from your terminal)**

```bash
ssh ubuntu@<worker-node1-ip>
```

---

### 🟨 STEP 10: Upgrade kubeadm (Worker)

**(Run in Worker Node)**

```bash
sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm=1.34.1-1.1
sudo apt-mark hold kubeadm
sudo kubeadm upgrade node
```

---

### 🟨 STEP 11: Upgrade kubelet and kubectl (Worker)

**(Run in Worker Node)**

```bash
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=1.34.1-1.1 kubectl=1.34.1-1.1
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

---

### 🟨 STEP 12: Exit from Worker Node

**(Run in Worker Node)**

```bash
exit
```

---

### 🟨 STEP 13: Uncordon the Worker Node

**(Run in Controlplane)**

```bash
kubectl uncordon worker-node1
```

---

### 🟨 STEP 14: Verify Cluster Status

**(Run in Controlplane)**

```bash
kubectl get nodes -o wide
```

✅ All nodes should show `Ready` and version `v1.34.1`.

---

### 🟨 STEP 15: Repeat for Remaining Worker Nodes

Perform the same process for each worker node one by one.

---

## 🧠 Real-Life Tips

* ⚠️ Always upgrade **one minor version at a time** (e.g., 1.33 → 1.34)
* 📦 Take **etcd backup** before upgrading:

  ```bash
  ETCDCTL_API=3 etcdctl snapshot save snapshot.db
  ```
* 🔄 Upgrade **Controlplane first**, then **Worker nodes**
* 🚫 Never upgrade all nodes at once — always **one worker at a time**

---

## ✅ Final Verification

**(Run in Controlplane)**

```bash
kubectl get nodes
kubectl get pods -A
```

All nodes should be in `Ready` state and running `v1.34.1`.

---

## 🏁 Done!

🎉 Your Kubernetes cluster is now successfully upgraded to **v1.34.1**.

```

---

চাও কি আমি এই `README.md` ফাইলটা তোমার জন্য `.md` ফরম্যাটে তৈরি করে ডাউনলোড লিংক দিই (যাতে তুমি সরাসরি সেভ করতে পারো)?
```
