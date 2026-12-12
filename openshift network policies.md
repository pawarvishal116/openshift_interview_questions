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

# Key Kubernetes/OpenShift Principle

NetworkPolicies are evaluated per target pod, not per namespace.

Think of it as:

"Who is allowed to talk TO this pod?"

not

"What are the rules for this namespace?"

A namespace can contain 100 deployments and a policy may affect only 1 deployment if only that deployment's labels match the podSelector.

E.g like if we have added network policy for one of deployment in namespace then allow or deny rule apply to that deployment only as rule mentioned . if we have mentioned like deployment will get request from particular namespace and particular deployment then that request only work . 
