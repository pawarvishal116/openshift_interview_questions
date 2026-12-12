The confusion is understandable because Azure Route Tables and NSGs both affect traffic, but they perform different jobs.

The most important point is:

```test
Azure Route Table decides WHERE traffic should go. NSG decides WHETHER traffic is allowed.
They are not two network devices that packets physically pass through one after another. Both are enforced by Azure's virtual networking infrastructure.
```

# 1. Example: ARO Pod Accessing the Internet

Suppose your ARO environment has:

## Component	IP
- ARO Worker Subnet	10.10.2.0/24
- Worker Node	10.10.2.10
- Azure Firewall	10.10.1.4
- Destination	8.8.8.8

Your worker subnet has:

Route Table

Destination: 0.0.0.0/0
Next hop: VirtualAppliance
Next-hop IP: 10.10.1.4

NSG

Outbound TCP 443: Allow

```text
## Logical traffic flow

Pod initiates a connection to an external destination on TCP 443.
OpenShift networking processes the traffic, including any applicable egress NetworkPolicy and source NAT.
Azure NSG evaluates whether outbound traffic is permitted.
Azure routing determines the next hop using effective routes.
Azure Firewall receives the traffic and evaluates its firewall rules.
If permitted, the firewall forwards the traffic to the destination.
```

The NSG evaluation and route lookup are both Azure networking functions. This numbered sequence is a troubleshooting model, not a guaranteed physical packet-processing order.


#  What happens for incoming traffic?

Suppose a user accesses:

https://myapp.apps.cluster.example.com

For a typical ARO application exposed through an Azure Load Balancer:

DNS resolves the application hostname to the ingress load balancer IP.
Traffic reaches the Azure Load Balancer.
Azure Load Balancer selects a backend worker.
Azure evaluates applicable NSG rules.
Traffic reaches the OpenShift router.
The router forwards traffic to the application backend.
OpenShift NetworkPolicy determines whether the destination pod accepts that traffic.

