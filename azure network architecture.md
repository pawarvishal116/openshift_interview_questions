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
├── Load Balancers -------> Internal Load balancer and Public load balancer 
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

