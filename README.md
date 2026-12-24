# Automated Kubernetes Cluster Deployment on RHEL 9 with Ansible

An automated, idempotent Ansible project to bootstrap a production-style multi-node **Kubernetes cluster (v1.29)** on **RHEL 9** from scratch. It handles OS prerequisites, container runtime setup (`containerd` with CRI & `SystemdCgroup`), control-plane initialization, automatic worker node joining, and **Calico CNI** networking—with zero manual copy-pasting.

---

## Architecture Overview

```mermaid
flowchart TB
    subgraph ControlNode["Ansible Control Node (master-node)"]
        AP["ansible-playbook playbook.yaml"]
    end

    subgraph Cluster["Kubernetes Cluster (RHEL 9)"]
        subgraph Master["Master Node (master / 172.31.12.139)"]
            CP["kube-apiserver / etcd / scheduler / controller"]
            CAL["Calico CNI (v3.29.0)"]
            CRI_M["containerd (CRI + SystemdCgroup)"]
        end

        subgraph Workers["Worker Nodes"]
            W1["worker_1 (kubelet + kube-proxy + containerd)"]
            W2["worker_2 (kubelet + kube-proxy + containerd)"]
        end
    end

    AP -- "1. common role" --> Master
    AP -- "1. common role" --> Workers
    AP -- "2. master role (kubeadm init + Calico)" --> Master
    Master -- "3. set_fact: k8s_join_command" --> AP
    AP -- "4. worker-role (kubeadm join)" --> Workers
    W1 <--> CP
    W2 <--> CP
```

---

## Execution Flow

The playbook runs three roles sequentially so that every prerequisite is met before cluster initialization, and the `kubeadm join` token is passed dynamically in memory from the master to the workers.

```mermaid
sequenceDiagram
    autonumber
    participant A as Ansible (playbook.yaml)
    participant C as All Nodes (common)
    participant M as Master Node (master)
    participant W as Worker Nodes (worker-role)

    A->>C: Update packages & remove podman-docker
    A->>C: Install Docker CE / containerd.io & set SELinux permissive
    A->>C: Load overlay & br_netfilter + apply sysctl params
    A->>C: Configure containerd (enable CRI & SystemdCgroup=true)
    A->>C: Add K8s v1.29 repo & install kubelet, kubeadm, kubectl
    Note over C: meta: flush_handlers applies sysctl & restarts containerd

    A->>M: Run kubeadm init (Pod CIDR 192.168.0.0/16)
    A->>M: Configure ~/.kube/config
    A->>M: Download & apply Calico CNI v3.29.0
    A->>M: Generate join command via kubeadm token create
    M-->>A: Save join command via set_fact (hostvars)

    A->>W: Execute kubeadm join using hostvars['master']['k8s_join_command']
    W-->>M: Nodes register and become Ready via Calico
```

---

## Project Structure

```text
ansible-k8s/
├── inventory.ini
├── playbook.yaml
└── roles/
    ├── common/
    │   ├── defaults/
    │   │   └── main.yml        # Centralized variables (K8s version, packages, kernel modules)
    │   ├── handlers/
    │   │   └── main.yml        # Handlers for sysctl reload & containerd restart
    │   └── tasks/
    │       └── main.yml        # OS prep, containerd CRI setup, K8s repo & packages
    ├── master/
    │   ├── vars/
    │   │   └── main.yml        # Control-plane IP, CIDR, kubeconfig user settings
    │   └── tasks/
    │       └── main.yml        # kubeadm init, kubeconfig, Calico CNI, dynamic join fact
    └── worker-role/
        └── tasks/
            └── main.yml        # Dynamic kubeadm join via hostvars
```

---

## Prerequisites

* **Operating System:** RHEL 9 (Control Plane + Worker Nodes).
* **Control Node:** Ansible installed (`ansible-core`) with SSH access (and passwordless sudo/root) to all worker nodes.
* **Networking:** Nodes must be able to reach each other over their private IPs (port `6443` open on the master for the Kubernetes API server, plus Calico/VXLAN ports).
* **Hardware:** Minimum 2 vCPU & 2 GB RAM per node recommended for `kubeadm`.

---

## Configuration

### 1. Update `inventory.ini`
Define your `master` and `worker_nodes` groups:

```ini
[master]
master ansible_host=172.31.12.139 ansible_connection=local

[worker_nodes]
worker_1 ansible_host=<WORKER_1_PRIVATE_IP>
worker_2 ansible_host=<WORKER_2_PRIVATE_IP>
```

### 2. Review Variables
* **`roles/common/defaults/main.yml`** — Adjust `k8s_version` (default: `v1.29`), package lists, or kernel modules.
* **`roles/master/vars/main.yml`** — Set `k8s_master_ip` to your control plane's private IP and `k8s_pod_network_cidr` (default: `192.168.0.0/16` for Calico).

---

## Usage

Run the entire cluster deployment with a single command:

```bash
ansible-playbook -i inventory.ini playbook.yaml
```

### Run Specific Stages (Optional)
If you want to target specific parts of the cluster later using tags:

```bash
# Run only the master play
ansible-playbook -i inventory.ini playbook.yaml --tags "master"

# Run only the worker play
ansible-playbook -i inventory.ini playbook.yaml --tags "worker"
```

---

## Verification

Once the playbook finishes, run the following on the master node to confirm all nodes have joined and are `Ready`:

```bash
kubectl get nodes -o wide
kubectl get pods -n kube-system
```

Expected output:

```text
NAME           STATUS   ROLES           AGE   VERSION
master-node    Ready    control-plane   5m    v1.29.x
worker1-node   Ready    <none>          3m    v1.29.x
worker2-node   Ready    <none>          3m    v1.29.x
```

---

## Key Highlights & Design Decisions

* **Zero Manual Intervention:** Uses `kubeadm token create --print-join-command` combined with `set_fact` and `hostvars` to automatically pass the join command from `master` to `worker_nodes` in memory.
* **Idempotent Initialization:** Uses `creates: /etc/kubernetes/admin.conf` and `creates: /etc/kubernetes/kubelet.conf` so re-running the playbook will safely skip already-initialized nodes.
* **RHEL 9 Conflict Resolution:** Explicitly removes `podman-docker` before installing `docker-ce` and `containerd.io`.
* **Production-Ready CRI Setup:** Generates the default `containerd` config to enable the CRI plugin and switches `SystemdCgroup = true` to match `kubelet`.
* **Package Protection:** Keeps Kubernetes packages (`kubelet`, `kubeadm`, `kubectl`, `cri-tools`, `kubernetes-cni`) excluded from accidental `dnf update` runs.

---

## Troubleshooting

* **`unknown service runtime.v1.RuntimeService`:** Ensure `containerd` config was generated with the CRI plugin enabled and `SystemdCgroup = true`, and that `containerd` was restarted (`systemctl restart containerd`).
* **`/proc/sys/net/bridge/bridge-nf-call-iptables does not exist`:** Confirm `br_netfilter` is loaded (`lsmod | grep br_netfilter`) and run `sysctl --system`.
* **Nodes stay `NotReady`:** Wait 1–2 minutes for Calico pods to finish pulling and starting, then check with `kubectl get pods -n kube-system`.
