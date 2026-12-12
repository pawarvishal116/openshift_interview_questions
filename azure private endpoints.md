Please check service endpoints doc before to compare.

# Private Endpoint
ARO Worker Subnet
        ↓
Private IP
10.x.x.x
        ↓
Storage Account

# The Azure service gets a private IP inside the VNet.

Example:

mystorage.privatelink.blob.core.windows.net

More secure and increasingly preferred.
