# Azure Route Tables in ARO

## What is a Route Table?

For ARO (Azure Red Hat OpenShift), Route Tables are one of the most important Azure networking components because they determine where traffic goes after it leaves a subnet.

A Route Table tells Azure where traffic should go.

```text
Route Table = Where should traffic be sent?
```

## Common Next Hop Types
- Internet
- Virtual Appliance
- Virtual Network Gateway
- VNet Peering

# Default Routes in ARO
Without custom routes Azure provides:
- VNet local traffic
- Internet route
- System routes

In our scenario all internet traffic (0.0.0.0) goes through palo firewall as mentioned in route table 

# what is virtual appliances ?
In Azure, a Virtual Appliance is simply a network device running as a VM that inspects, routes, filters, or secures traffic.

Common examples:

- Azure Firewall
- Palo Alto Networks VM-Series
- Fortinet FortiGate
- Check Point CloudGuard
- Cisco Secure Firewall
- Custom Linux router/NAT VM
- 
# When you see a route table entry like:

- Destination	  Next Hop Type
- 0.0.0.0/0	    Virtual Appliance

# it means:

ARO Worker
    ↓
Route Table
    ↓
Firewall/Router VM
    ↓
Internet

# instead of:

ARO Worker
    ↓
Internet directly

