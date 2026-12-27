# RoboShop EKS Case Study: End-to-End Troubleshooting and Stabilization of RoboShop on AWS EKS

## Table of Contents

- [Project Architecture and Environment](#project-architecture-and-environment)
- [Troubleshooting Summary](#troubleshooting-summary)
- [Issue 1](#issue-1-helm-statefulset-and-pvc-errors)
- [Issue 2](#issue-2-helm-dig-template-error)
- [Issue 3](#issue-3-database-service-discovery-and-clusterip)
- [Issue 4](#issue-4-mysql-schema-missing-shipping-api-returned-503)
- [Issue 5](#issue-5-mysql-oomkilled-during-sql-import)
- [Issue 6](#issue-6-shipping-checkout-returned-http-404)
- [Issue 7](#issue-7-redis-cart-ttl-expiration)
- [Issue 8](#issue-8-helm-configuration-drift-and-aws-costs)
- [Final Health Check](#final-end-to-end-health-check)
- [Interview-Ready Explanation](#interview-ready-explanation)
- [Lessons Learned](#important-lessons-learned)

**Project:** RoboShop Microservices Application
**Technology:** AWS EKS, Kubernetes, Helm, MySQL, MongoDB, Redis, RabbitMQ, Docker, Linux
**Namespace:** roboshop
**Repository:** k8s-roboshop-helm
**Workload types:** StatefulSets and Deployments
**Final result:** Database services became operational, MySQL schema issues were resolved, and the Cart → Shipping → Payment checkout flow completed successfully.
This case study is organized as a practical troubleshooting runbook. For each problem, we will cover:  
What error occurred?  
What does the error mean?  
What caused it?  
How was it investigated?  
What fixed it?  
How was the fix verified?  
What can we learn for future troubleshooting?  
> **Important:** The errors, causes, and outcomes below come from your supplied troubleshooting summary. Commands marked as additional diagnostics are reusable recommendations rather than a claim that you executed them during the incident.

## Project Architecture and Environment

### Infrastructure

The RoboShop application was deployed on AWS EKS.  
| Component | Technology | Purpose |
| --- | --- | --- |
| Kubernetes cluster | AWS EKS | Runs containerized applications |
| Worker nodes | EC2 t3.small | Provides compute resources |
| Deployment tool | Helm | Manages Kubernetes application releases |
| Database | MySQL | Stores shipping-related data |
| Database | MongoDB | Stores application data |
| Cache | Redis | Stores cart information |
| Message broker | RabbitMQ | Supports asynchronous messaging |
| Application services | Kubernetes Deployments | Runs RoboShop microservices |
| Namespace | roboshop | Isolates application resources |

### Application Components

### Stateful components:

MySQL  
MongoDB  
Redis  
RabbitMQ  
### Stateless components:

Catalogue  
User  
Cart  
Shipping  
Payment  
Web  
**The main business workflow investigated was:**

Customer → Web → Cart → Shipping → Payment  
A successful checkout requires the application services to communicate correctly and the necessary data to remain available throughout the transaction.  
## Troubleshooting Summary

| No. | Problem | Root cause | Resolution |
| --- | --- | --- | --- |
| 1 | StatefulSet upgrade failed | YAML formatting and immutable PVC specification | Corrected templates and aligned StatefulSet storage configuration |
| 2 | Helm template error | Unsafe dig lookup | Corrected template logic |
| 3 | Database connectivity issues | Missing ClusterIP service configuration | Created ClusterIP services |
| 4 | Shipping API returned 503 | Missing MySQL tables | Imported SQL schema and data |
| 5 | MySQL OOMKilled | Memory limit insufficient during SQL import | Increased memory limit and split import |
| 6 | Shipping returned 404 | Cart record unavailable | Investigated application route and Redis |
| 7 | Cart disappeared | Redis cart TTL expired or key was absent | Recreated cart and completed checkout |
| 8 | Configuration drift risk | Live changes not yet reflected in Git | Identified changes to persist in Helm charts |

## Issue 1: Helm StatefulSet and PVC Errors

### Problem

While upgrading the MySQL Helm release, errors occurred involving:  
YAML indentation  
StatefulSet configuration  
Immutable volumeClaimTemplates  
### What does this mean?

Kubernetes StatefulSets are commonly used for applications requiring persistent storage.  
For example, MySQL needs its data to survive container restarts.  
**A StatefulSet can request persistent storage using:**

```yaml
volumeClaimTemplates:
  - metadata:
      name: mysql-data
    spec:
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 5Gi
```

Kubernetes restricts changes to certain StatefulSet fields after creation.  
Changing the existing volumeClaimTemplates specification through a normal Helm upgrade can therefore fail.  
### Troubleshooting

#### Step 1: Check the StatefulSet

**Run on the EC2 bastion:**

```bash
kubectl get statefulset -n roboshop
```

#### Step 2: Inspect MySQL

```bash
kubectl describe statefulset mysql -n roboshop
```

#### Step 3: Check PVCs

```bash
kubectl get pvc -n roboshop
```

#### Step 4: Validate Helm templates

**From the Helm chart directory:**

```bash
helm lint .
```

```bash
helm template mysql . -n roboshop
```

### Resolution

The chart indentation was corrected, and the StatefulSet/PVC configuration was aligned with the existing storage resources.  
Where immutable-field changes require recreation, the StatefulSet must be handled carefully.  
Never delete a PVC containing important database data without confirming the recovery plan.  
### Verification

```bash
kubectl get statefulset mysql -n roboshop
```

```bash
kubectl get pvc -n roboshop
```

```bash
kubectl get pods -n roboshop
```

### Expected result:

MySQL StatefulSet is ready.  
PVC is bound.  
MySQL pod is running.  
### Key learning

A Helm upgrade cannot modify every Kubernetes resource field.  
For stateful applications, always inspect storage configuration before modifying a running release.  
## Issue 2: Helm dig Template Error

### Problem

Helm upgrades failed because of a template rendering problem involving dig.  
### What is dig?

In Helm templates, dig retrieves a value from nested dictionaries.  
**For example:**

```yaml
{{ dig "service" "port" 3306 .Values }}
```

**This attempts to retrieve:**

```yaml
service:
port: 3306
```

If the key is missing, the default is 3306.  
However, template evaluation can fail if the input is not a compatible dictionary or an intermediate value has an unexpected type.  
### Troubleshooting

#### Step 1: Run Helm lint

```bash
helm lint .
```

#### Step 2: Render the templates

```bash
helm template mysql . -n roboshop --debug
```

#### Step 3: Inspect values

```bash
cat values.yaml
```

#### Step 4: Compare template references with values

**For example:**

```yaml
service:
port: 3306
```

**Template:**

```yaml
port: {{ .Values.service.port }}
```

### Resolution

The unsafe template lookup was corrected.  
The exact replacement expression was not included in the supplied incident notes, so it should be copied from the corrected Git version rather than reconstructed as historical fact.  
### Verification

```bash
helm lint .
```

```bash
helm template mysql . -n roboshop
```

```bash
helm status mysql -n roboshop
```

### Key learning

Always validate Helm charts before deployment.  
**Recommended workflow:**

```bash
helm lint .
helm template mysql . -n roboshop
helm upgrade --install mysql . -n roboshop
```

## Issue 3: Database Service Discovery and ClusterIP

### Problem

The database workloads had headless services, but the application also needed stable ClusterIP service names.  
Route53 configuration for opsify.online. was postponed while internal Kubernetes connectivity was established.  
### Understanding the difference

**Headless Service**

```yaml
spec:
clusterIP: None
```

A headless service supports DNS-based discovery of individual backing pods.  
**ClusterIP Service**

```yaml
spec:
type: ClusterIP
```

A normal ClusterIP service provides a stable virtual IP for accessing its selected pods.  
Both service types can be useful for stateful applications.  
### Resolution

**A new file was introduced:**

service-clusterip.yaml  
**ClusterIP configuration was added for:**

MySQL  
MongoDB  
Redis  
RabbitMQ  
The corresponding Helm values were updated.  
### Troubleshooting Commands

#### Step 1: List services

```bash
kubectl get svc -n roboshop
```

#### Step 2: Inspect service endpoints

```bash
kubectl get endpoints -n roboshop
```

#### Step 3: Inspect a specific service

```bash
kubectl describe svc mysql -n roboshop
```

#### Step 4: Check service selectors

```bash
kubectl get svc mysql -n roboshop -o yaml
```

Verify that the service selector matches the labels on the intended MySQL pods.  
### Verification

```bash
kubectl get svc,endpoints -n roboshop | grep -E 'mysql|mongodb|redis|rabbitmq'
```

### Expected result:

Database ClusterIP services exist.  
Services have the expected endpoints.  
Internal DNS resolution succeeds.  
### Key learning

A running pod does not automatically mean that other applications can reach it.  
**Always verify:**

Pod readiness  
Service existence  
Service selectors  
Endpoint availability  
DNS resolution  
Application connectivity  
## Issue 4: MySQL Schema Missing, Shipping API Returned 503

### Problem

The shipping application failed when accessing its database.  
### Observed error

```bash
GET /codes -> 503
```

**Database error:**

Table 'cities.codes' doesn't exist  
What does HTTP 503 mean?  
HTTP 503 means the service is currently unable to handle the request.  
In this incident, the shipping application could not successfully retrieve the required database information.  
### Root Cause

The MySQL pod was using an existing persistent volume.  
**MySQL container initialization scripts located in:**

```bash
/docker-entrypoint-initdb.d/
```

normally execute when the database data directory is initialized for the first time.  
Because the database directory already contained data, the initialization scripts were skipped.  
Consequently, the required schema and tables were missing.  
### Troubleshooting

#### Step 1: Check MySQL pod

```bash
kubectl get pod mysql-0 -n roboshop
```

#### Step 2: Inspect MySQL logs

```bash
kubectl logs mysql-0 -n roboshop
```

#### Step 3: Connect to MySQL

```bash
kubectl exec -it mysql-0 -n roboshop -- mysql -uroot -p
```

#### Step 4: Inspect databases

**Inside MySQL:**

```sql
SHOW DATABASES;
```

```sql
USE cities;
```

```sql
SHOW TABLES;
```

The missing codes table explained why the application query failed.  
#### Step 5: Locate initialization files

```bash
kubectl exec -n roboshop mysql-0 -- ls -lh /docker-entrypoint-initdb.d/
```

**The required files were available inside the container:**

```bash
master-data.sql
app-user.sql
```

### Resolution

The SQL files were loaded manually to restore the required database objects and application user configuration.  
The import subsequently exposed a separate memory issue, covered in Issue 5.  
### Verification

```bash
kubectl exec -n roboshop mysql-0 -- mysql -uroot -p -e "SHOW TABLES FROM cities;"
```

**Check record counts:**

```sql
SELECT COUNT(*) FROM cities.codes;
```

```sql
SELECT COUNT(*) FROM cities.cities;
```

The supplied incident summary confirms that the /codes endpoint subsequently returned HTTP 200.  
### Key learning

A database pod can be Running while the application database is incomplete.  
Kubernetes health and application data health are different things.  
**Always verify:**

Database connectivity  
Required databases  
Required tables  
Record counts  
Application user permissions  
## Issue 5: MySQL OOMKilled During SQL Import

### Problem

During the SQL import, MySQL stopped unexpectedly.  
### Observed errors

```bash
Exit Code: 137
Reason: OOMKilled
```

**Another error appeared:**

```bash
ERROR 2002
```

### What happened?

**The MySQL container had a memory limit of:**

```yaml
memory: 512Mi
```

The SQL import was approximately 60 MB.  
During the import, MySQL's memory consumption exceeded its configured limit.  
Kubernetes terminated the container.  
> **Important:** A 60 MB SQL file does not mean the import requires only 60 MB of memory. Database processing, indexes, buffers, and existing memory usage also matter.

### Troubleshooting

#### Step 1: Inspect pod status

```bash
kubectl describe pod mysql-0 -n roboshop
```

**Look for:**

```bash
Reason: OOMKilled
Exit Code: 137
```

#### Step 2: Check previous container logs

```bash
kubectl logs mysql-0 -n roboshop --previous
```

#### Step 3: Check resource usage

```bash
kubectl top pod mysql-0 -n roboshop
```

#### Step 4: Inspect configured limits

```bash
kubectl get pod mysql-0 -n roboshop -o jsonpath='{.spec.containers[*].resources}'
```

### Resolution

**The MySQL memory limit was increased from:**

```yaml
memory: 512Mi
```

**to:**

```yaml
memory: 1Gi
```

The SQL import was divided into smaller portions using split -l.  
**Example:**

```bash
split -l 10000 master-data.sql sql-part-
```

> **Caution:** Splitting SQL by line count is safe only when the resulting chunks preserve complete SQL statements and required execution order. It is not a universally safe technique for arbitrary dumps.

**The import was performed over TCP using:**

```bash
mysql -h 127.0.0.1 -uroot -p
```

This avoided reliance on the local Unix socket during connectivity testing.  
### Verification

```bash
kubectl get pod mysql-0 -n roboshop
```

```bash
kubectl describe pod mysql-0 -n roboshop
```

**Verify grants:**

```sql
SHOW GRANTS FOR 'shipping'@'%';
```

**Verify data:**

```sql
SELECT COUNT(*) FROM cities.codes;
```

### Final observation

MySQL returned to Running state, and the required data and permissions were verified.  
### Key learning

OOMKilled is a resource problem, not necessarily an application code problem.  
**When troubleshooting exit code 137:**

Inspect container termination reason.  
Check resource limits.  
Review memory consumption.  
Examine the workload that triggered the failure.  
Adjust resources appropriately.  
Persist the changes in Helm.  
Verify the workload again.  
## Issue 6: Shipping Checkout Returned HTTP 404

### Problem

During checkout, the shipping service failed to confirm an order.  
### Observed error

Could not confirm shipping: cart not found  
**API response:**

```bash
POST /shipping/gopi -> 404
```

### Initial hypothesis

The first suspicion was an incorrect application route.  
**For example:**

Wrong API endpoint  
Incorrect URL  
Missing route  
Wrong application version  
However, the investigation showed that the route existed.  
### Troubleshooting

#### Step 1: Inspect shipping application code

**Inside the shipping container:**

```bash
cat /app/server.js
```

The route handler was present.  
The application returned HTTP 404 when the cart lookup returned no cart.  
#### Step 2: Inspect application environment

```bash
kubectl exec -n roboshop deployment/shipping -- printenv CART_ENDPOINT
```

**Observed configuration:**

```bash
CART_ENDPOINT=cart:8080
```

This configuration was correct.  
#### Step 3: Check Cart Service

```bash
kubectl get svc cart -n roboshop
```

```bash
kubectl get pods -n roboshop
```

#### Step 4: Investigate Redis

The cart application depended on Redis for cart information.  
This shifted the investigation from routing to application data.  
### Root Cause

The shipping application attempted to load a cart that was no longer available.  
The application route itself was not the problem.  
### Key learning

HTTP 404 does not always mean an API route is missing.  
It can also mean that the requested business resource does not exist.  
**In this case:**

404 = Cart not found  
The response message and application code were more informative than the HTTP status alone.  
## Issue 7: Redis Cart TTL Expiration

### Problem

The cart disappeared between troubleshooting sessions.  
**Redis investigation showed:**

```bash
DBSIZE 1
```

**The remaining key was:**

```bash
anonymous-counter
```

**Checking the cart key:**

```bash
TTL gopi
```

**Returned:**

```bash
-2
```

What does TTL -2 mean?  
**Redis TTL responses include:**

| Result | Meaning |
| --- | --- |
| Positive number | Remaining lifetime in seconds |
| -1 | Key exists without expiration |
| -2 | Key does not exist |

**Therefore:**

```bash
TTL gopi = -2
```

meant the key was absent at the time of inspection.  
### Root Cause

The application used a one-hour Redis cart expiration.  
The investigation involved delays between checkout attempts.  
By the time shipping attempted to retrieve the cart, it was no longer available.  
The TTL configuration and successful retest support expiration as the likely explanation, although TTL -2 alone cannot prove whether a key expired, was deleted, or was never created.  
### Troubleshooting

#### Step 1: Locate Redis pod

```bash
kubectl get pods -n roboshop -l component=redis
```

#### Step 2: Connect to Redis

```bash
kubectl exec -it redis-0 -n roboshop -- redis-cli
```

#### Step 3: Check database size

```bash
DBSIZE
```

#### Step 4: Inspect keys

```bash
SCAN 0
```

#### Step 5: Check cart TTL

```bash
TTL gopi
```

**If the cart is absent:**

```bash
(integer) -2
```

If the cart exists with expiration, Redis returns a positive number.  
### Resolution

A new cart was created through the RoboShop UI.  
**The checkout workflow was then completed without a long pause:**

Add product to cart.  
Open checkout.  
Confirm shipping.  
Complete payment.  
### Verification

The complete checkout flow succeeded.  
### Key learning

Temporary application data can disappear even when Redis itself is healthy.  
**When investigating missing sessions or carts, check:**

Redis connectivity  
Key existence  
Key naming  
TTL  
Application expiration settings  
Time elapsed between requests  
## Issue 8: Helm Configuration Drift and AWS Costs

### Problem

Some fixes were applied directly to running Kubernetes resources.  
For example, the MySQL memory limit was increased during troubleshooting.  
However, a live change can be lost when Helm reapplies the values stored in Git.  
Why is this important?  
Consider this situation.  
**Running cluster:**

```yaml
memory: 1Gi
```

**Git repository:**

```yaml
memory: 512Mi
```

A subsequent Helm upgrade may restore the older memory limit.  
This can cause the same OOM problem to return.  
### Resolution

Update the Helm values file to match the validated configuration.  
**Example:**

```yaml
resources:
requests:
memory: 512Mi
limits:
memory: 1Gi
```

These are example values, not a verified final configuration from your cluster.  
### Verification

**Check Helm values:**

```bash
helm get values mysql -n roboshop
```

**Check deployed resources:**

```bash
kubectl get statefulset mysql -n roboshop -o yaml
```

**Check Git changes:**

```bash
git status
```

```bash
git diff
```

**Commit the verified changes:**

```bash
git add .
git commit -m "Document EKS troubleshooting and persist Helm fixes"
```

### AWS Cost Considerations

The cluster used EC2 worker nodes.  
Leaving unnecessary lab resources running can incur AWS charges.  
**For an EKS learning environment, review:**

EC2 instances  
EKS cluster  
Load balancers  
EBS volumes  
NAT gateways  
Other provisioned AWS resources  
Scaling down workloads alone does not necessarily stop EKS cluster or infrastructure charges.  
## Final End-to-End Health Check

After resolving the problems, the following checks help validate the environment.  
### Kubernetes health

```bash
kubectl get nodes
```

```bash
kubectl get pods -n roboshop -o wide
```

```bash
kubectl get deployments,statefulsets -n roboshop
```

### Helm releases

```bash
helm list -n roboshop
```

### Services

```bash
kubectl get svc -n roboshop
```

```bash
kubectl get endpoints -n roboshop
```

### Persistent storage

```bash
kubectl get pvc -n roboshop
```

### Database

```bash
kubectl exec -n roboshop mysql-0 -- mysql -uroot -p -e "SHOW TABLES FROM cities;"
```

### Application logs

```bash
kubectl logs deployment/cart -n roboshop --tail=50
```

```bash
kubectl logs deployment/shipping -n roboshop --tail=50
```

```bash
kubectl logs deployment/payment -n roboshop --tail=50
```

### Checkout test

**Perform one complete test through the UI:**

Add a product.  
Verify the cart.  
Confirm shipping.  
Complete payment.  
Confirm that the expected success response appears.  
Final recorded outcome: The supplied incident summary reports successful checkout through Cart → Shipping → Payment.  
## Interview-Ready Explanation

### Interview question

Tell me about a challenging Kubernetes production-style issue you troubleshot.  
### Sample answer

"In my RoboShop project, I deployed a microservices application on AWS EKS using Helm.  
During deployment, I encountered several issues involving StatefulSets, persistent volumes, service discovery, database initialization, memory limits, and application connectivity.  
Initially, some Helm upgrades failed because of immutable StatefulSet fields and template rendering errors. I corrected the Helm charts and verified the deployments.  
Next, the shipping application returned HTTP 503 because required MySQL tables were missing. I investigated the database and discovered that initialization scripts had not executed because the persistent volume already contained data.  
While importing the required SQL data, MySQL was OOMKilled due to its 512Mi memory limit. I increased the memory limit to 1Gi, completed the import, and verified the tables and application permissions.  
Later, checkout failed with HTTP 404. Instead of assuming the API route was incorrect, I inspected the shipping application code and Redis data.  
I discovered that the cart was missing. Redis TTL checks showed that the cart key no longer existed, consistent with the application's one-hour cart expiration.  
After recreating the cart and completing checkout without unnecessary delays, the Cart, Shipping, and Payment workflow succeeded.  
The experience taught me to troubleshoot Kubernetes systematically across infrastructure, networking, storage, databases, and application layers, rather than relying only on pod status or HTTP error codes."  
## Important Lessons Learned

| Area | Lesson |
| --- | --- |
| Helm | Validate templates before deployment |
| StatefulSets | Understand immutable fields |
| Persistent volumes | Existing data can prevent initialization scripts from rerunning |
| Kubernetes networking | Verify Services and endpoints |
| MySQL | Check schemas, tables, and permissions |
| Resource management | Investigate OOMKilled and exit code 137 |
| HTTP troubleshooting | Read application logs and code before assuming the cause |
| Redis | Check key existence and TTL |
| GitOps practices | Persist successful configuration changes in version control |
| AWS | Review infrastructure costs after lab sessions |

## Recommended GitHub Documentation Structure

**For your k8s-roboshop-helm repository:**

k8s-roboshop-helm/  
│  
├── charts/  
│   ├── mysql/  
│   ├── mongodb/  
│   ├── redis/  
│   └── rabbitmq/  
│  
└── docs/  
├── roboshop-eks-case-study.md  
├── helm-troubleshooting.md  
├── mysql-oom-troubleshooting.md  
├── redis-cart-ttl-troubleshooting.md  
└── kubernetes-health-checks.md  
This is a suggested documentation structure, not a claim about the current repository layout.  
### My recommendation

Keep this master case study as your end-to-end reference, then create smaller troubleshooting documents for individual problems.  
**That gives you two useful resources:**

For interviews: One complete incident story showing your investigation and resolution.  
For future troubleshooting: Short runbooks containing the error, root cause, commands, fix, and verification.  
The biggest takeaway from your work is that a Kubernetes application can have healthy pods and still fail at the business workflow level. Your investigation moved from Helm and infrastructure issues to database correctness and finally application data lifecycle. That is the strongest part of this case study.  
