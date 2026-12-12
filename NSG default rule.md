These are the six default Azure Network Security Group (NSG) rules. They are automatically created by Azure.

For your ARO master and worker subnets, understanding these rules is important because they determine which traffic Azure allows by default.

# 1. Inbound NSG Rules

Inbound means traffic coming into the subnet or network interface.
```text
Priority	Rule	Source	Destination	Action
65000	AllowVnetInBound	VirtualNetwork	VirtualNetwork	Allow
65001	AllowAzureLoadBalancerInBound	AzureLoadBalancer	Any	Allow
65500	DenyAllInBound	Any	Any	Deny
```

## Rule 65000: AllowVnetInBound

This rule allows traffic between resources covered by the VirtualNetwork service tag.

For example, suppose your ARO has:

Master subnet: 10.10.1.0/24
Worker subnet: 10.10.2.0/24

By default, this rule allows:

Source	Destination	Result
Worker 1	Worker 2	✅ Allowed
Worker	Master	✅ Allowed
Master	Worker	✅ Allowed
Master	Master	✅ Allowed

Important: VirtualNetwork is not limited to the local VNet. It can include peered VNet prefixes, connected on-premises prefixes, and other prefixes represented by effective Azure routing.

Therefore, traffic from another ARO cluster in a peered VNet may also match this rule.

However, routing, remote NSGs, firewalls, and OpenShift NetworkPolicies can still block it.

## Rule 65001: AllowAzureLoadBalancerInBound

This allows traffic from the Azure Load Balancer infrastructure.

It is primarily needed for Azure Load Balancer health probes.

For example:

Your ARO ingress load balancer needs to determine whether its backend worker nodes are healthy.

The load balancer sends health probes, and this rule permits them.

Important: This rule does not automatically allow internet users to access applications through the load balancer. 
Client traffic still needs to satisfy applicable NSG rules.

## Rule 65500: DenyAllInBound

This denies inbound traffic that did not match an earlier allow rule.

Example:

An external client attempts to connect directly to a worker node on TCP 8080.

If no earlier rule allows that connection:

Result: Denied.

# 2. Outbound NSG Rules

Outbound means traffic leaving the subnet or network interface.
```text
Priority	Rule	Source	Destination	Action
65000	AllowVnetOutBound	VirtualNetwork	VirtualNetwork	Allow
65001	AllowInternetOutBound	Any	Internet	Allow
65500	DenyAllOutBound	Any	Any	Deny
```
## Rule 65000: AllowVnetOutBound

This allows outbound traffic to destinations included in the VirtualNetwork service tag.

For example:

Worker → Master
Worker → Worker
Worker → Peered VNet, if its prefixes are included in the tag

## Rule 65001: AllowInternetOutBound

This allows outbound traffic to destinations represented by Azure's Internet service tag.

For example, an ARO worker needs to pull an image from:

quay.io

The outbound NSG may permit the connection through this rule.

However, this rule does not guarantee internet connectivity.

You still need:

A valid route
A working outbound method, such as NAT Gateway or Azure Firewall
Any applicable firewall permissions
DNS resolution

## Rule 65500: DenyAllOutBound

This blocks outbound traffic that has not matched an earlier allow rule.

## How NSG Priority Works

Azure evaluates NSG rules from the lowest priority number to the highest. The first matching rule wins.

For example, suppose you add:

Priority	Rule	Destination	Port	Action
100	DenyWorkerToMaster	Master subnet	6443	Deny
65000	AllowVnetOutBound	VirtualNetwork	Any	Allow

Traffic from a worker to the master subnet on TCP 6443 matches priority 100 first.

Result: Denied, even though the default rule at priority 65000 would otherwise allow it.

This is why custom NSG rules can disrupt ARO networking.

4. What These Rules Mean for Your ARO

If your worker subnet has only these six default rules:

Traffic	Default NSG behavior
Worker → Worker	Allowed
Worker → Master	Allowed
Master → Worker	Allowed
Worker → Internet	Allowed by NSG
Internet → Worker directly	Denied
Azure Load Balancer health probes → Worker	Allowed
Peered VNet → Worker	Potentially allowed through VirtualNetwork tag

These results assume there are no additional custom NSG rules and the traffic matches the indicated service tags.

One particularly important point: Azure NSGs are stateful. If a worker initiates an allowed outbound connection, 
its return traffic is normally allowed automatically.

5. How to Check Your Actual ARO NSG Rules

First, identify the NSG associated with your worker subnet:

az network vnet subnet show \
  --resource-group <rg> \
  --vnet-name <vnet> \
  --name <worker-subnet> \
  --query "networkSecurityGroup.id" \
  -o tsv

List custom rules:

az network nsg rule list \
  --resource-group <rg> \
  --nsg-name <nsg-name> \
  -o table

List default rules:

az network nsg show \
  --resource-group <rg> \
  --name <nsg-name> \
  --query "defaultSecurityRules" \
  -o table
