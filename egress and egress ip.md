# Egress and EgressIP

Egress is outbound traffic from pods. EgressIP provides a fixed source IP for a namespace.

OpenShift EgressIP
OpenShift provides EgressIP feature.

#Purpose:

```text
Specific Namespace
      ↓
Uses Fixed Source IP
```
Example:
```text
payments namespace
must always appear as:
10.10.1.100

when calling external systems.
```

# Without EgressIP
```text
Pod1 → Node1 IP
Pod2 → Node2 IP

Source IP changes depending on node.

Example:
Pod moved to another node
Source IP changes.
Some external firewalls dislike this.
```

# With EgressIP
```text
Namespace
      ↓
EgressIP
10.10.1.100

Now every request leaves as:

10.10.1.100

regardless of node placement.

EgressIP Flow
Pod
 ↓
OVN-Kubernetes
 ↓
EgressIP
10.10.1.100
 ↓
Firewall
 ↓
Destination
```

# Check EgressIPs
oc get egressip -A

Example:

- NAME           EGRESSIPS
- payment-egress 10.10.1.100

Describe:

oc describe egressip payment-egress
Why Companies Use EgressIP

Common examples:
```text
## Partner API

Partner says:

Whitelist:
10.10.1.100

Only this IP is allowed.
```

```text
## Database Firewall

Azure SQL:

Allow:
10.10.1.100
```

```text
## Apigee

Apigee may require:

Source IP must be fixed.

EgressIP achieves this.
```
