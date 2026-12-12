# Private DNS in ARO

```text
Key records:
- api.<cluster-domain>
- *.apps.<cluster-domain>
```
In ARO, Private DNS zones are critical because the cluster API and applications are accessed through DNS names rather than IPs.

Typically you'll see two DNS records:

```text
api.<cluster-name>.<base-domain>
*.apps.<cluster-name>.<base-domain>
```

For example:
```text
api.mycluster.contoso.com
*.apps.mycluster.contoso.com
```

# API Record

The API endpoint is used by:

oc login

Example:

api.aro-prod.contoso.com
```text
Flow:

Admin/User
    ↓
DNS Lookup
    ↓
api.aro-prod.contoso.com
    ↓
API Load Balancer IP
    ↓
ARO Control Plane
```text
Verify:

nslookup api.aro-prod.contoso.com

# *.apps Record

This is a wildcard record used by OpenShift Routes.

Suppose you create:

oc create route edge myapp

Route becomes:

myapp.apps.aro-prod.contoso.com

DNS lookup:

myapp.apps.aro-prod.contoso.com

matches:

*.apps.aro-prod.contoso.com

```text
Flow:

User
 ↓
*.apps DNS Record
 ↓
Ingress Load Balancer
 ↓
OpenShift Router
 ↓
Pod
```text
