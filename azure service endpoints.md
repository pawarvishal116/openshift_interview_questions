# Azure Service Endpoints

Service Endpoints allow Azure services such as Storage, Key Vault and SQL to recognize traffic coming from a specific subnet.

# What are Azure Service Endpoints?

An Azure Service Endpoint extends your VNet identity to Azure PaaS services.

# Without Service Endpoints:

ARO Worker Subnet
       ↓
Public Internet
       ↓
Azure Storage Account

# With Service Endpoints:

ARO Worker Subnet
       ↓
Azure Backbone Network
       ↓
Azure Storage Account

Traffic stays on Microsoft's network and the Azure service can identify the source subnet.

# Common Azure Services Supporting Service Endpoints

Examples:

Microsoft.Storage
Microsoft.KeyVault
Microsoft.Sql
Microsoft.EventHub
Microsoft.ServiceBus
Microsoft.ContainerRegistry
Microsoft.CosmosDB


# How it relates to ARO

Suppose your application running on an ARO worker node needs access to:

Storage Account
Key Vault
Azure SQL Database

You can:

# Option 1 - Allow Public Access
ARO -> Internet -> Storage Account

Less secure.

# Option 2 - Service Endpoint
ARO Worker Subnet
       ↓
Service Endpoint
       ↓
Storage Account

Then lock down the Storage Account so only the ARO worker subnet can access it.

# Traffic flow:

Pod
 ↓
Worker Node
 ↓
Worker Subnet
 ↓
Storage Endpoint
 ↓
Storage Account
