# OpenShift Network Policies

NetworkPolicies control ingress and egress traffic to pods. If no policy selects a pod, traffic is allowed by default.

# What is the default behavior if there is NO NetworkPolicy?

If a namespace has no NetworkPolicy selecting a pod, then the default behavior is:
✅ All pods can talk to all other pods (subject to routing/firewall rules)
✅ All namespaces can talk to those pods
✅ Pods can send traffic out (egress)
✅ Services and Routes work normally

In other words:
Default = Allow All

