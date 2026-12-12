Why Both Records Are Needed

# API Record

Used for:

- oc login
- oc get pods
- kubectl commands

If broken:
```text
Unable to resolve host
Unable to connect to API
```
# apps Record

Used for:

- Applications
- OpenShift Console
- OAuth
- Grafana
- Dynatrace UI

If broken:
```text
Route not accessible
Application unreachable
```
even though pods are healthy.

Typical Private ARO Example

# Private DNS Zone
 ```text
api.aro-perf.company.local
          ↓
10.10.1.5
```
```text
*.apps.aro-perf.company.local
          ↓
10.10.2.5
```
```text
Traffic:

## API

Laptop
 ↓
DNS
 ↓
api.aro-perf.company.local
 ↓
Internal Load Balancer
 ↓
Control Plane
```
```text
## Application

Browser
 ↓
DNS
 ↓
myapp.apps.aro-perf.company.local
 ↓
Ingress Load Balancer
 ↓
Router Pod
 ↓
Application Pod
```
