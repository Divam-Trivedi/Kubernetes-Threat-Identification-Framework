# Kubernetes-Threat-Identification-Framework
Implementation of Threat Identification in a Kubernetes setup as a part of Hewlett-Packard Enterprises CTY mentorship programme

## Problem Statement
 -> How to provide a security observability framework that has the capability to identify runtime security issue in the workload managed by Kubernetes
 
 -> How to implement a Proof of Concept (PoC) on a Kubernetes-based setup to enable automated scanning by Falco and Cilium every time a containerized application is added or restarted within the cluster
 
 ## TechStack used
 -> Programming Language: **Python**
 
 -> Container Orchestration Tool: **Kubernetes** (K8s)
 
 -> Security Tools: **Falco**, **Cilium**
 
 -> Data Visualisation platform: **FalcoSidekickUI**, **Prometheus**
 
 ## Cluster Setup
 -> 3 Nodes (2 Master 1 Worker) of **Ubuntu 22.04**
 
 -> 3 Nodes (2 Master 1 Worker) of **CentOS 8**
 
 -> Automation scripts has been given for the above setups using **Paramiko** library
