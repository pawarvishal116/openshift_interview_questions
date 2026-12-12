# ARO Network Architecture

## Overview

Azure Red Hat OpenShift (ARO) networking consists of two layers:

1. Azure Network Layer
2. OpenShift Network Layer

```text
Azure Layer
├── VNet
├── Subnets -------------> Master subnet and Worker subnet
├── NSG
├── Route Tables
├── Firewall
├── Load Balancers -------> Internal Load balancer and Ingress load balancer 
|
|                                        
└── Private DNS

OpenShift Layer
├── OVN-Kubernetes
├── Pods
├── Services
├── Routes
├── Network Policies
└── Ingress Controllers
```

## Typical Architecture

```text
Azure VNet
│
├── Master Subnet
│   ├── API Server
│   ├── Scheduler
│   └── Controller Manager
│
└── Worker Subnet
    ├── Worker Nodes
    ├── Application Pods
    ├── Router Pods
    └── OVN-Kubernetes
```

## Example: ARO Pod Accessing an External API

```text
Pod
 ↓
Worker Node
 ↓
Worker Subnet
 ↓
NSG
 ↓
Route Table
 ↓
Azure Firewall
 ↓
Internet
```

## Traffic to Applications
Customer accesses:
```text
https://myapp.apps.company.com
```

Flow:
```text
Internet
 ↓
Azure Load Balancer
 ↓
Worker Node
 ↓
Router Pod
 ↓
Application Pod

The worker subnet NSG must allow:

TCP 443
```
