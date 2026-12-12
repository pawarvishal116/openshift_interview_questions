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
