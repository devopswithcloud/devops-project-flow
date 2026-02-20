
---

# Complex Production Incident – i27Helpdesk on GKE

##  Environment

Application: **i27Helpdesk** (microservices-based support/ticketing platform)

Infrastructure:

* Kubernetes Platform: **Google Kubernetes Engine**
* Load Balancer: **Google Cloud Load Balancing**
* Database: **Cloud SQL**
* Cache: **Memorystore**
* Monitoring: **Cloud Monitoring**

Architecture:

* Auth Service
* Ticket Service
* Comment Service
* Notification Service
* API Gateway
* MySQL backend
* Redis caching

---

## Incident Summary

During peak training hours (~11:20 AM), when multiple students were raising tickets:

* 502/504 errors started appearing
* Ticket creation API latency crossed 15 seconds
* Pods in Ticket Service started restarting
* Users unable to create or update tickets

Impact:
~60% of i27Helpdesk users were affected.

---

## Diagnosis

### Step 1 – Checked Pods

```bash
kubectl get pods -n prod
```

Observed:

* Ticket-service pods in CrashLoopBackOff
* OOMKilled events

```bash
kubectl describe pod <ticket-pod>
```

Output showed:

```
Reason: OOMKilled
```

---

### Step 2 – Checked Autoscaling

HPA was configured only on CPU.

Memory usage was spiking, but scaling was not triggered.

---

### Step 3 – Checked Cloud SQL

Inside **Cloud SQL**:

* Connection pool exhaustion
* Many idle connections not released properly
* DB nearing max connection threshold

---

## Root Cause

The issue was multi-layered:

1️⃣ A memory leak in Ticket Service

* Redis client connections not properly closed

2️⃣ HPA misconfigured

* Scaling based only on CPU

3️⃣ Retry storm during pod restarts

* Caused DB connection saturation

Flow of failure:

Memory leak → OOMKill → Pod restarts → Retry traffic spike → DB saturation → 502 errors from Load Balancer

---

## Immediate Mitigation

* Rolled back Ticket Service deployment
* Manually scaled replicas
* Temporarily increased memory limits
* Restarted excessive DB connections

System stabilized within ~40 minutes.

---

## How We Ensured It Didn’t Happen Again

This is where we improved i27Helpdesk reliability.

---

### ✅ 1️⃣ Fixed Application Layer

* Proper Redis client lifecycle handling
* Fixed DB connection pool close logic
* Added connection timeout and max lifetime
* Added graceful shutdown in pods

Now memory does not grow uncontrollably.

---

### ✅ 2️⃣ Improved GKE Autoscaling

Updated HPA in **Google Kubernetes Engine**:

* Added memory-based scaling
* Adjusted CPU thresholds
* Increased minimum replicas during training hours
* Enabled Cluster Autoscaler

Now scaling matches actual bottleneck.

---

### ✅ 3️⃣ Strengthened Monitoring

Using **Cloud Monitoring**:

Added alerts for:

* Memory > 70%
* DB connections > 80%
* Error rate > 2%
* Latency spike

Now issues are detected before major impact.

---

### ✅ 4️⃣ Safer Deployment Strategy

For i27Helpdesk:

* Implemented Canary Deployment
* Added automated rollback if error rate increases
* Added health-based deployment gating

If instability detected → deployment automatically reverted.

---

### ✅ 5️⃣ Load Testing Before Production


---

# 🎤 Interview-Ready Final Answer

If interviewer asks:

> “What preventive measures did you implement after the incident?”

You say:

> “Since this was impacting our i27Helpdesk production workload, we addressed it at multiple levels. We fixed the memory leak in the Ticket Service, corrected DB connection handling, updated GKE HPA to scale on memory, strengthened monitoring alerts, and introduced canary deployments with automated rollback. We also added load testing gates before production. After implementing these changes, we have not seen recurrence.”

