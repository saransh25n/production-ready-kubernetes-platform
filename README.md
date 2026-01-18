# Production-Ready Kubernetes Platform using kubeadm, Ingress, TLS & Tekton

## 📌 Project Overview
This project demonstrates the design, deployment, and validation of a **production-style Kubernetes platform** built using **kubeadm** on Linux systems.

The setup replicates real **on-premises or cloud VM–based Kubernetes environments** and focuses on cluster bootstrap, networking, ingress traffic management, TLS security, and Kubernetes-native CI/CD.

---

## 🏗 Platform Architecture Overview
The platform consists of:
- Kubernetes cluster bootstrapped using kubeadm
- containerd as the Container Runtime Interface (CRI)
- Calico for pod networking
- NGINX Ingress Controller for traffic routing
- cert-manager for TLS/HTTPS
- Tekton for Kubernetes-native CI/CD pipelines

---

## ⚙️ Cluster Bootstrap & System Configuration

### Kubernetes Cluster Setup
- Bootstrapped Kubernetes cluster using **kubeadm**
- Configured **containerd** as the CRI runtime
- Initialized control plane and joined worker nodes

### System-Level Prerequisites
- Disabled swap
- Loaded required kernel modules
- Applied sysctl tuning for networking
- Configured systemd cgroups
- Ensured kubelet stability and runtime compatibility

---

## 🌐 Networking Configuration

### Calico CNI
- Installed and validated **Calico CNI**
- Enabled pod-to-pod networking
- Verified cluster IP routing
- Confirmed node and pod network reachability

---

## 🚦 Ingress Traffic Management

### NGINX Ingress Controller
- Deployed NGINX Ingress Controller
- Configured ingress resources with host-based routing
- Validated traffic flow using NodePort access
- Tested routing behavior across services

---

## 🔐 TLS / HTTPS Implementation

### cert-manager
- Installed cert-manager
- Created ClusterIssuer (self-signed for private cluster)
- Automated TLS certificate issuance
- Validated HTTPS termination at the ingress layer

---

## 🔄 Kubernetes-Native CI/CD with Tekton

### Tekton Pipelines
- Designed Tekton Tasks, Pipelines, and PipelineRuns
- Implemented Kubernetes-native CI/CD workflows
- Executed pipelines directly within the cluster
- Validated pipeline execution and task dependencies

---

## 🧪 Production Debugging & Validation Scenarios

This project involved debugging and validating real production-style issues, including:
- Pods stuck in Pending state due to control-plane taints
- Ingress returning 404 due to routing misconfigurations
- NodePort vs LoadBalancer behavior in kubeadm environments
- Scheduler behavior and node readiness
- Network policy and CNI verification

---

## 🔁 Environment Validation Strategy
- Followed a **kind → kubeadm validation model**
- Ensured Kubernetes manifests and Tekton pipelines behaved identically across environments
- Verified production parity between local dev and kubeadm clusters

---

## 🛠 Tools & Technologies Used
- Kubernetes (kubeadm, kubelet, kubectl)
- containerd
- Calico CNI
- NGINX Ingress Controller
- cert-manager
- Tekton CI/CD
- Linux (Ubuntu 22.04)
- YAML, Git, curl, crictl

---

## 🚀 Project Outcome
- Achieved a fully functional, production-aligned Kubernetes platform
- Validated ingress traffic flow and HTTPS termination
- Successfully executed Kubernetes-native CI/CD pipelines
- Gained strong understanding of production Kubernetes internals and debugging

---

## 📌 Skills Demonstrated
- Kubernetes cluster bootstrap using kubeadm
- Kubernetes networking and ingress
- TLS security with cert-manager
- Kubernetes-native CI/CD using Tekton
- Production-level troubleshooting and validation

---

## 👤 Author
Saransh Anand
