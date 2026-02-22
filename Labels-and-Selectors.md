# Labels and Selectors in Kubernetes

## Table of Contents
1. [Overview](#overview)
2. [What are Labels](#what-are-labels)
3. [Label Best Practices](#label-best-practices)
4. [What are Selectors](#what-are-selectors)
5. [Selector Types](#selector-types)
6. [Practical Examples](#practical-examples)
7. [Advanced Selection with Expressions](#advanced-selection-with-expressions)
8. [kubectl Commands for Labels and Selectors](#kubectl-commands-for-labels-and-selectors)

---

## Overview

Labels and Selectors are fundamental Kubernetes concepts for organizing, grouping, and selecting resources. They work together to enable powerful resource management and organization at scale.

```
┌──────────────────────────────────────────────────────┐
│ Labels: key-value pairs attached to resources        │
│ Selectors: queries to find resources with labels     │
│                                                      │
│ Example:                                            │
│ Label:   app=nginx, env=production, tier=frontend   │
│ Selector: app=nginx AND env=production              │
└──────────────────────────────────────────────────────┘
```

---

## What are Labels

### Definition

Labels are **key-value pairs attached to Kubernetes objects** (pods, nodes, services, etc.) that identify attributes meaningful and relevant to users. They are used to organize and group objects.

### Label Characteristics

- **Key-value pairs**: `key: value`
- **Metadata**: Non-identifying information about resources
- **Flexible**: Any number of labels per object
- **Immutable selectors**: Cannot be changed after pod creation (for pod selectors)
- **Queries**: Used for selecting groups of resources

### Label Syntax Rules

```
Labels must comply with these rules:

1. Keys:
   - Max 63 characters
   - Can contain letters, numbers, hyphens (-), underscores (_), dots (.)
   - Must start and end with alphanumeric
   - Optional prefix: subdomain/key (max 253 chars including subdomain)

2. Values:
   - Max 63 characters
   - Can contain letters, numbers, hyphens (-), underscores (_), dots (.)
   - Must start and end with alphanumeric
   - Can be empty string

Examples of valid labels:
✅ app: nginx
✅ version: v1.0
✅ tier: backend
✅ environment: production-east
✅ kubernetes.io/os: linux
✅ team_name: backend-squad

Examples of invalid labels:
❌ _app: nginx (starts with underscore)
❌ app-: nginx (value ends with dash)
❌ App (missing value)
❌ env=prod (uses = instead of :)
```

### Common Label Examples

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  labels:
    app: myapp                    # Application name
    version: v1.0                 # Application version
    tier: frontend                # Application tier/layer
    environment: production       # Deployment environment
    team: backend-squad           # Team ownership
    cost-center: engineering      # Billing/cost tracking
    release: stable               # Release version
    component: api                # Component type
spec:
  containers:
  - name: app
    image: myapp:1.0
```

---

## Label Best Practices

### 1. **Use Consistent Naming Conventions**

```yaml
# ✅ GOOD - Consistent, descriptive labels
metadata:
  labels:
    app: nginx
    version: v2.0
    tier: frontend
    environment: production

# ❌ BAD - Inconsistent and vague
metadata:
  labels:
    application: nginx
    ver: 2.0
    layer: frontend
    env: prod
```

### 2. **Recommended Standard Labels**

```yaml
# Kubernetes recommends these standard labels
metadata:
  labels:
    app.kubernetes.io/name: myapp              # Application name
    app.kubernetes.io/instance: myapp-prod     # Unique instance identifier
    app.kubernetes.io/version: "1.0"           # Application version
    app.kubernetes.io/component: database      # Component type
    app.kubernetes.io/part-of: myproject       # Part of larger application
    app.kubernetes.io/managed-by: helm         # Managing tool
```

### 3. **Organizational Labels**

```yaml
metadata:
  labels:
    team: backend-squad
    department: engineering
    cost-center: cc-123
    project: microservices-migration
    owner: john.doe@company.com
```

### 4. **Environment and Deployment Labels**

```yaml
metadata:
  labels:
    environment: production  # or: staging, development, testing
    region: us-east-1       # Geographic location
    zone: us-east-1a        # Availability zone
    cluster: prod-cluster   # Cluster identifier
```

### 5. **Operational Labels**

```yaml
metadata:
  labels:
    backup: enabled         # Backup policy
    monitoring: enabled     # Monitoring status
    scaling: auto           # Auto-scaling indicator
    log-level: debug        # Logging level
    sla: critical           # SLA classification
```

---

## What are Selectors

### Definition

Selectors are **queries that use labels to identify and select Kubernetes resources**. They are used to filter, group, and manage resources based on their label values.

### Selector Types

1. **Equality-based Selectors** (Simple)
2. **Set-based Selectors** (Advanced)

Selectors are used in:
- Pod selection in Deployments/ReplicaSets
- Service endpoint selection
- RBAC role binding
- Network policies
- Resource quotas

---

## Selector Types

### 1. Equality-Based Selectors

Equality-based selectors support three operators: `=`, `==`, `!=`

#### Operators:
- `=` or `==`: Label must equal the value (same meaning)
- `!=`: Label must not equal the value

#### Syntax:
```
selector: <label-key>=<label-value>, <label-key>=<label-value>
```

#### Examples:
```bash
# Single label selector - equality
kubectl get pods -l app=nginx

# Multiple labels (AND logic)
kubectl get pods -l app=nginx,tier=frontend

# Not equal selector
kubectl get pods -l app!=nginx

# Mixed operators
kubectl get pods -l app=nginx,environment!=staging
```

#### YAML Example:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  selector:
    matchLabels:
      app: nginx           # Equals operator
      tier: frontend       # Equals operator
  replicas: 3
  template:
    metadata:
      labels:
        app: nginx
        tier: frontend
    spec:
      containers:
      - name: nginx
        image: nginx:latest
```

---

### 2. Set-Based Selectors

Set-based selectors support more operators: `in`, `notin`, `exists`, `!exists`

#### Operators:
- `In`: Label value must be in the provided set
- `NotIn`: Label value must not be in the provided set
- `Exists`: Label key must exist (value ignored)
- `DoesNotExist`: Label key must not exist

#### Syntax (in YAML):
```yaml
selector:
  matchExpressions:
  - key: <label-key>
    operator: In|NotIn|Exists|DoesNotExist
    values: [<value1>, <value2>, ...]  # Required for In/NotIn, omitted for Exists/DoesNotExist
```

#### Examples:

##### In Operator
```yaml
# Select pods where tier is either frontend OR backend
selector:
  matchExpressions:
  - key: tier
    operator: In
    values: ["frontend", "backend"]
```

##### NotIn Operator
```yaml
# Select pods where environment is NOT staging or testing
selector:
  matchExpressions:
  - key: environment
    operator: NotIn
    values: ["staging", "testing"]
```

##### Exists Operator
```yaml
# Select pods that have the 'monitoring' label (regardless of value)
selector:
  matchExpressions:
  - key: monitoring
    operator: Exists
```

##### DoesNotExist Operator
```yaml
# Select pods that don't have the 'deprecated' label
selector:
  matchExpressions:
  - key: deprecated
    operator: DoesNotExist
```

---

## Practical Examples

### Example 1: Basic Pod with Labels

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
    version: v1.14
    tier: frontend
    environment: production
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80
```

### Example 2: Deployment with Label Selectors

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deployment
  labels:
    app: web
    project: myproject
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
      tier: frontend
  template:
    metadata:
      labels:
        app: web
        tier: frontend
        version: v2.0
        environment: production
    spec:
      containers:
      - name: web
        image: myapp:2.0
        ports:
        - containerPort: 8080
```

### Example 3: Service Selecting Pods by Labels

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: web        # Service selects pods with app=web label
    tier: frontend  # AND tier=frontend
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
  type: LoadBalancer
```

### Example 4: ReplicaSet with Advanced Selectors

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
    matchExpressions:
    - key: environment
      operator: In
      values: ["production", "staging"]
    - key: deprecated
      operator: DoesNotExist
  template:
    metadata:
      labels:
        app: frontend
        environment: production
        tier: frontend
    spec:
      containers:
      - name: frontend
        image: frontend:v1.0
```

### Example 5: Job with Complex Label Selectors

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: data-processing
spec:
  selector:
    matchExpressions:
    - key: batch
      operator: Exists
    - key: tier
      operator: In
      values: ["backend", "processing"]
    - key: environment
      operator: NotIn
      values: ["development"]
  template:
    metadata:
      labels:
        batch: "true"
        tier: processing
        environment: production
    spec:
      containers:
      - name: processor
        image: processor:v1.0
      restartPolicy: Never
```

---

## Advanced Selection with Expressions

### Combining Multiple Expressions (AND Logic)

All matchExpressions are combined with AND logic - all conditions must be true.

```yaml
selector:
  matchExpressions:
  - key: app
    operator: In
    values: ["nginx", "apache"]
    # AND
  - key: environment
    operator: In
    values: ["production", "staging"]
    # AND
  - key: maintenance
    operator: DoesNotExist
```

This selects pods where:
- `(app=nginx OR app=apache)` 
- **AND** `(environment=production OR environment=staging)`
- **AND** `maintenance label does not exist`

### Matching Both Labels and Expressions

```yaml
selector:
  matchLabels:              # Implicitly AND'ed with matchExpressions
    app: nginx
  matchExpressions:
  - key: tier
    operator: In
    values: ["frontend", "backend"]
  - key: deprecated
    operator: DoesNotExist
```

This selects pods where:
- `app=nginx`
- **AND** `(tier=frontend OR tier=backend)`
- **AND** `deprecated label does not exist`

### Complex Real-World Example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: production-web-app
spec:
  replicas: 5
  selector:
    matchLabels:
      app: web-app
      managed-by: kubernetes
    matchExpressions:
    # Environment: Production or Staging (NOT testing)
    - key: environment
      operator: In
      values: ["production", "staging"]
    # Tier: Frontend or API (NOT backend)
    - key: tier
      operator: In
      values: ["frontend", "api"]
    # NOT deprecated
    - key: deprecated
      operator: DoesNotExist
    # Must have cost-center label
    - key: cost-center
      operator: Exists
    # Region: Must be us-east or eu-west (NOT ap-south)
    - key: region
      operator: NotIn
      values: ["ap-south"]
  template:
    metadata:
      labels:
        app: web-app
        managed-by: kubernetes
        environment: production
        tier: frontend
        version: v3.0
        cost-center: "engineering"
        region: us-east-1
    spec:
      containers:
      - name: web
        image: web-app:3.0
```

---

## kubectl Commands for Labels and Selectors

### 1. View Labels on Resources

#### Command:
```bash
kubectl get <resource-type> --show-labels
```

#### Examples:
```bash
# Show all pods with their labels
kubectl get pods --show-labels

# Output:
# NAME                    READY   STATUS    RESTARTS   AGE    LABELS
# nginx-app-abc12         1/1     Running   0          5m     app=nginx,tier=frontend,env=prod
# nginx-app-def34         1/1     Running   0          4m     app=nginx,tier=frontend,env=prod
# web-app-ghi56           1/1     Running   0          3m     app=web,tier=backend,env=prod
# web-app-jkl78           1/1     Running   0          2m     app=web,tier=backend,env=staging

# Show nodes with labels
kubectl get nodes --show-labels

# Show deployments with labels
kubectl get deployments --show-labels

# Show all resources across namespaces with labels
kubectl get all --show-labels -A
```

### 2. Add Labels to Resources

#### Command:
```bash
kubectl label <resource-type> <resource-name> <key>=<value> [--overwrite]
```

#### Examples:
```bash
# Add single label to pod
kubectl label pods nginx-app app=nginx

# Output:
# pod/nginx-app labeled

# Add multiple labels
kubectl label pods nginx-app tier=frontend environment=production

# Add label to all pods with existing label
kubectl label pods -l app=nginx version=v2.0

# Add label to all resources in namespace
kubectl label pods --all team=backend-squad

# Overwrite existing label
kubectl label pods nginx-app environment=staging --overwrite

# Add label to nodes (for node affinity)
kubectl label nodes node-1 disk=ssd gpu=true

# Add label to specific namespace
kubectl label pods nginx-app region=us-east-1 -n production
```

### 3. Remove Labels from Resources

#### Command:
```bash
kubectl label <resource-type> <resource-name> <key>-
```

#### Examples:
```bash
# Remove single label (use minus sign)
kubectl label pods nginx-app version-

# Output:
# pod/nginx-app labeled

# Remove multiple labels
kubectl label pods nginx-app tier- environment-

# Remove label from all pods with specific label
kubectl label pods -l app=nginx deprecated-

# Remove label from all resources
kubectl label pods --all temp-
```

### 4. Select Resources with Equality Operators

#### Command:
```bash
kubectl get <resource-type> -l <key>=<value>
kubectl get <resource-type> -l <key>!=<value>
kubectl get <resource-type> -l <key1>=<value1>,<key2>=<value2>
```

#### Examples:
```bash
# Get pods with specific label value (equals)
kubectl get pods -l app=nginx

# Output:
# NAME                READY   STATUS    RESTARTS   AGE
# nginx-app-abc12     1/1     Running   0          5m
# nginx-app-def34     1/1     Running   0          4m

# Get pods where app is NOT nginx (not-equals)
kubectl get pods -l app!=nginx

# Output:
# NAME                READY   STATUS    RESTARTS   AGE
# web-app-ghi56       1/1     Running   0          3m
# web-app-jkl78       1/1     Running   0          2m

# Get pods with multiple labels (AND logic)
kubectl get pods -l app=nginx,tier=frontend

# Output:
# NAME                READY   STATUS    RESTARTS   AGE
# nginx-app-abc12     1/1     Running   0          5m
# nginx-app-def34     1/1     Running   0          4m

# Get pods with mixed operators
kubectl get pods -l app=nginx,environment!=testing

# Get pods in wide format with labels
kubectl get pods -l app=nginx -o wide --show-labels

# Get pods and sort by label
kubectl get pods -l tier=frontend --sort-by=.metadata.labels.version
```

### 5. Select Resources with Set-Based Operators (In)

#### Command:
```bash
kubectl get <resource-type> -l '<key> in (<value1>, <value2>, ...)'
```

#### Examples:
```bash
# Get pods where tier is frontend OR backend
kubectl get pods -l 'tier in (frontend, backend)'

# Output:
# NAME                READY   STATUS    RESTARTS   AGE
# nginx-app-abc12     1/1     Running   0          5m
# nginx-app-def34     1/1     Running   0          4m
# web-app-ghi56       1/1     Running   0          3m
# web-app-jkl78       1/1     Running   0          2m

# Get pods where environment is prod or staging
kubectl get pods -l 'environment in (prod, staging)'

# Get pods where version is v1.0, v2.0, or v3.0
kubectl get pods -l 'version in (v1.0, v2.0, v3.0)'

# Get pods with wide output
kubectl get pods -l 'tier in (frontend, backend)' -o wide

# Get pods in JSON format
kubectl get pods -l 'tier in (frontend, backend)' -o json

# Get pods with custom columns
kubectl get pods -l 'tier in (frontend, backend)' -o custom-columns=NAME:.metadata.name,LABELS:.metadata.labels
```

### 6. Select Resources with Set-Based Operators (NotIn)

#### Command:
```bash
kubectl get <resource-type> -l '<key> notin (<value1>, <value2>, ...)'
```

#### Examples:
```bash
# Get pods where environment is NOT testing or development
kubectl get pods -l 'environment notin (testing, development)'

# Output:
# NAME                READY   STATUS    RESTARTS   AGE
# nginx-app-abc12     1/1     Running   0          5m
# nginx-app-def34     1/1     Running   0          4m
# web-app-ghi56       1/1     Running   0          3m

# Get pods where tier is NOT backend
kubectl get pods -l 'tier notin (backend)'

# Get pods where version is NOT v1.0
kubectl get pods -l 'version notin (v1.0)'

# Combine multiple notins
kubectl get pods -l 'environment notin (testing, development),app=nginx'

# Get pods with detailed output
kubectl get pods -l 'environment notin (testing)' -o wide --show-labels
```

### 7. Select Resources with Exists Operator

#### Command:
```bash
kubectl get <resource-type> -l '<key>'
```

#### Examples:
```bash
# Get pods that have the 'monitoring' label (any value)
kubectl get pods -l 'monitoring'

# Output:
# NAME                READY   STATUS    RESTARTS   AGE
# nginx-app-abc12     1/1     Running   0          5m
# web-app-ghi56       1/1     Running   0          3m

# Get pods that have the 'sla' label
kubectl get pods -l 'sla'

# Combine with other selectors
kubectl get pods -l 'app=nginx,monitoring'

# Get deployments that have cost-center label
kubectl get deployments -l 'cost-center'

# Get nodes that have gpu label
kubectl get nodes -l 'gpu'
```

### 8. Select Resources with DoesNotExist Operator

#### Command:
```bash
kubectl get <resource-type> -l '!<key>'
```

#### Examples:
```bash
# Get pods that don't have the 'deprecated' label
kubectl get pods -l '!deprecated'

# Output:
# NAME                READY   STATUS    RESTARTS   AGE
# nginx-app-abc12     1/1     Running   0          5m
# nginx-app-def34     1/1     Running   0          4m
# web-app-ghi56       1/1     Running   0          3m
# web-app-jkl78       1/1     Running   0          2m

# Get pods without the 'maintenance' label
kubectl get pods -l '!maintenance'

# Combine selectors
kubectl get pods -l 'app=nginx,!deprecated'

# Get deployments without cost-center label
kubectl get deployments -l '!cost-center'

# Get nodes that don't have gpu label
kubectl get nodes -l '!gpu'
```

### 9. Complex Combined Selectors

#### Command:
```bash
kubectl get <resource-type> -l '<condition1>,<condition2>,<condition3>'
```

#### Examples:
```bash
# Select pods where:
# - app is nginx OR web
# - environment is prod OR staging
# - NOT deprecated
# - tier must exist
kubectl get pods -l 'app in (nginx, web),environment in (prod, staging),!deprecated,tier'

# Output:
# NAME                READY   STATUS    RESTARTS   AGE
# nginx-app-abc12     1/1     Running   0          5m
# nginx-app-def34     1/1     Running   0          4m
# web-app-ghi56       1/1     Running   0          3m

# Very complex example
kubectl get pods -l 'tier in (frontend, api),environment notin (testing, dev),!deprecated,team,region!=ap-south'

# Get with verbose output
kubectl get pods -l 'app in (nginx, web),!deprecated' -o wide --show-labels

# Get and describe in detail
kubectl describe pods -l 'app in (nginx, web)'

# Get pods count
kubectl get pods -l 'app in (nginx, web)' --no-headers | wc -l
```

### 10. Delete Resources by Labels

#### Command:
```bash
kubectl delete <resource-type> -l <selector>
```

#### Examples:
```bash
# Delete all pods with app=nginx label
kubectl delete pods -l app=nginx

# Delete all pods where environment=testing
kubectl delete pods -l environment=testing

# Delete pods where tier in (backend, worker)
kubectl delete pods -l 'tier in (backend, worker)'

# Delete deployments without cost-center label
kubectl delete deployments -l '!cost-center'

# Delete pods across all namespaces with label
kubectl delete pods -l app=test-app -A

# Delete with grace period (graceful shutdown)
kubectl delete pods -l tier=backend --grace-period=30
```

### 11. Edit Resources by Labels

#### Command:
```bash
kubectl edit <resource-type> -l <selector>
```

#### Examples:
```bash
# Edit all pods with app=nginx label
kubectl edit pods -l app=nginx

# Patch multiple resources by label
kubectl patch pods -l app=nginx -p '{"spec":{"containers":[{"name":"nginx","image":"nginx:1.17"}]}}'

# Scale multiple resources by label
kubectl scale deployment -l app=web --replicas=5
```

### 12. Get Resource Statistics by Labels

#### Command:
```bash
kubectl get <resource-type> -l <selector> --sort-by=<field>
```

#### Examples:
```bash
# Get pods sorted by creation time
kubectl get pods -l app=nginx --sort-by=.metadata.creationTimestamp

# Get pods sorted by label value
kubectl get pods -l tier=frontend --sort-by=.metadata.labels.version

# Get pods sorted by age (ascending)
kubectl get pods -l app=web -o custom-columns=NAME:.metadata.name,AGE:.metadata.creationTimestamp | sort

# Get pod count by label value
kubectl get pods -l app=nginx --no-headers | wc -l

# Count pods by label
kubectl get pods -l 'app in (nginx, web)' -o json | jq '.items | length'
```

### 13. Watch Changes to Labeled Resources

#### Command:
```bash
kubectl get <resource-type> -l <selector> --watch
```

#### Examples:
```bash
# Watch all pods with app=nginx label
kubectl get pods -l app=nginx --watch

# Watch deployments in production environment
kubectl get deployments -l environment=production --watch

# Watch pod events with labels
kubectl get pods -l app=web -o wide --watch
```

### 14. Export and Modify Resources by Labels

#### Command:
```bash
kubectl get <resource-type> -l <selector> -o yaml > file.yaml
```

#### Examples:
```bash
# Export all pods with app=nginx to YAML
kubectl get pods -l app=nginx -o yaml > nginx-pods.yaml

# Export deployments to JSON
kubectl get deployments -l tier=frontend -o json > frontend-deployments.json

# Export and modify multiple resources
kubectl get pods -l app=web -o yaml | sed 's/v1.0/v2.0/g' | kubectl apply -f -
```

---

## Practical Workflow Examples

### Scenario 1: Multi-Tier Application Deployment

```yaml
# Define labels for different tiers
metadata:
  labels:
    app: e-commerce
    tier: frontend          # Tier identifier
    version: v2.0
    environment: production
    team: frontend-squad
    monitoring: enabled
---
metadata:
  labels:
    app: e-commerce
    tier: database          # Different tier
    version: v2.0
    environment: production
    team: database-squad
    monitoring: enabled
```

```bash
# Get all frontend pods
kubectl get pods -l 'tier in (frontend, api)'

# Get all backend and database pods
kubectl get pods -l 'tier in (backend, database)'

# Get production pods (any tier)
kubectl get pods -l 'environment=production'

# Get non-production resources
kubectl get all -l 'environment notin (production)'

# Monitor frontend pods
kubectl get pods -l 'tier in (frontend, api)' --watch
```

### Scenario 2: Multi-Team Environment Management

```bash
# Get all resources managed by backend-squad
kubectl get all -l 'team=backend-squad'

# Get resources managed by multiple teams
kubectl get pods -l 'team in (backend-squad, devops-team)'

# Get resources for cost center cc-123
kubectl get all -l 'cost-center=cc-123'

# Get all resources owned by john.doe
kubectl get all -l 'owner=john.doe@company.com'

# Delete all temporary resources (deprecated label)
kubectl delete pods -l deprecated=true

# Get all monitored resources
kubectl get all -l 'monitoring=enabled'
```

### Scenario 3: Canary Deployment with Labels

```bash
# Deploy canary version
# Label with: version=v2.0-canary, release=canary

# Get stable production pods
kubectl get pods -l 'environment=production,release!=canary'

# Get canary pods only
kubectl get pods -l 'release=canary'

# Get both canary and stable (monitoring both)
kubectl get pods -l 'environment=production'

# Scale canary deployment
kubectl scale deployment -l 'release=canary' --replicas=5

# Promote canary to stable (change labels)
kubectl label pods -l 'release=canary' release=stable --overwrite
```

### Scenario 4: Emergency Operations

```bash
# Find all critical SLA pods
kubectl get pods -l 'sla=critical' -o wide

# Get all pods on high-maintenance mode
kubectl get pods -l 'maintenance=enabled'

# Get all debug-enabled pods (turn off debug mode)
kubectl patch pods -l 'log-level=debug' -p '{"spec":{"containers":[{"name":"*","env":[{"name":"LOG_LEVEL","value":"info"}]}]}}'

# Cordon nodes with issues
kubectl label nodes -l 'health=degraded' unschedulable=true

# Find and delete failing jobs
kubectl delete jobs -l 'status=failed'
```

---

## Quick Reference

### Label/Selector Operators

| Operator | Syntax | Example | Meaning |
|----------|--------|---------|---------|
| Equals | `key=value` | `app=nginx` | Label equals value |
| Not Equals | `key!=value` | `env!=test` | Label not equals value |
| In | `key in (v1,v2)` | `tier in (frontend,api)` | Label in set |
| NotIn | `key notin (v1,v2)` | `env notin (staging)` | Label not in set |
| Exists | `key` | `monitoring` | Label exists |
| DoesNotExist | `!key` | `!deprecated` | Label doesn't exist |

### Common Label Keys

```
Standard Kubernetes:
- app.kubernetes.io/name
- app.kubernetes.io/version
- app.kubernetes.io/component

Environment:
- environment: production, staging, development
- region: us-east-1, eu-west
- zone: us-east-1a

Organization:
- team: backend-squad
- owner: john.doe@company.com
- project: microservices

Operational:
- tier: frontend, backend, database
- monitoring: enabled, disabled
- sla: critical, important, low
- backup: enabled, disabled
```

---

## Summary

Labels and Selectors are powerful Kubernetes features for:
- ✅ **Organization**: Group related resources
- ✅ **Discovery**: Find resources efficiently
- ✅ **Management**: Perform bulk operations
- ✅ **Automation**: Enable controllers to manage pods
- ✅ **Monitoring**: Track specific resource groups
- ✅ **Cost allocation**: Track spending by team/project

Master labels and selectors to become proficient with Kubernetes resource management!
