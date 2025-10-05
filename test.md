# # Azure Multi-Region Disaster Recovery & Business Continuity Design

* **Primary Region: North Europe (northeurope) → DR Region: West Europe (westeurope)**
* **Target resources: AKS, Azure Database for PostgreSQL (Flexible Server)** 
* **Azure Virtual Machines (ASR), Azure Data Factory (ADF)****
* **Strategy: Warm-Hot Standby with automated failover (GitOps + IaC)**
* **Target SLA: RTO ≤ 30 minutes, RPO ≤ 15 minutes (tunable per workload)**


# # 1 — Executive summary & objectives

Objective: Provide a resilient, testable, and cost-aware multi-region DR architecture for workloads running in North Europe, with West Europe as the DR target. Achieve automated failover with measurable RTO ≤ 30 minutes and RPO ≤ 15 minutes for business-critical services.

Business outcomes:

Minimize customer downtime and data loss.

Automate failover/failback to reduce human error and MTTR.

Keep incremental cost moderate (warm-hot strategy) while meeting SLAs.

Make the solution reproducible via IaC and documented for audit/compliance.

# **2 — Assumptions & constraints**

Current production is fully in North Europe. DR region will be West Europe (recommended Microsoft paired region pattern).

Network latency between regions is acceptable for asynchronous DB replication; synchronous cross-region DB replication is not natively available for Flexible Server.

Budget: preference for cost-efficient warm-hot vs full active-active. If business requires sub-minute RPO, active-active + application-level synchronous replication is required (significantly costlier).

GitOps (ArgoCD/Flux) and IaC (Bicep/Terraform) are available for deployment automation.

Azure Front Door (Standard/Premium) preferred for global entry, health probes and fast failover.

# **3 — Design principles**

Automate everything: failover, tests, notifications, failback.

Single source of truth: manifests & infra in Git (branches/tags for prod/dr).

Tiered DR: critical workloads (RTO ≤ 30m) get warm-hot resources in DR; non-critical use cold redeploy.

Test frequently: schedule automated drills and record RTO/RPO metrics.

Least privilege & secrets control: Key Vault, Managed Identities, RBAC.

Cost awareness: keep DR scaled to minimum warm capacity required to meet RTO target; use reserved capacity for predictable savings where applicable.

# **4 — High-Level Design (HLD)**

Logical components & flow (summary):
User traffic → Azure Front Door (global) → Primary AKS (North Europe).
Replication/replicas: PostgreSQL primary → async read replica (West Europe). VM replication via Azure Site Recovery (ASR). CI/CD & artifacts: ACR geo-replication. ADF pipelines stored in Git and a DR ADF instance exists in West Europe. A Logic App / Durable Function orchestrates failover (DB promote → secrets update → AKS scale → Front Door cutover → smoke tests).

Failover trigger: Front Door health probe failures or custom Azure Monitor alert.

Why this HLD? warm-hot balances cost vs RTO; automated promotion and pre-warmed compute shrinks time-to-service.

# **5 — Low-Level Design (LLD) — resource by resource**

Each resource section below includes: recommended config, replication/failover mechanism, backup/retention, monitoring metrics, IaC/CLI snippet, and cost-optimization notes.

**5.1 AKS (Azure Kubernetes Service)**
**5.1.1 Purpose**

Host stateless application services and sidecars (ingress, cert manager). Minimize downtime during region failover.

**5.1.2 Configuration (Primary — North Europe)**

Cluster name: aks-prod-ne

Kubernetes version: pin minor release (e.g., 1.27.x) — upgrade windows controlled by CI.

Network: Azure CNI (advanced), private cluster (API server vnet-integrated).

Nodepools:

system pool: Standard_D4s_v3, 3 nodes (zone distributed: AZ1, AZ2, AZ3)

app pool: Standard_D8s_v3, min=3, max=12, cluster autoscaler enabled

spot pool: Standard_D4s_v3, spot instances for background jobs

Storage: Azure Files Premium for shared volumes; Managed Disks (SSD) for PVs.

GitOps: ArgoCD connected to git://repo/infra/apps/prod (branch main).

**5.1.3 Configuration (DR — West Europe)**

Cluster name: aks-prod-we

Keep nodepools present but scaled to minimal warm: system=1, app=1 (or ~20–30% of primary).

Autoscaler configured to scale up rapidly (max aligned to production needs).

**5.1.4 Failover approach**

DR cluster pre-provisioned and registered with ArgoCD.

On failover: scale DR nodepools to expected counts, ensure ACR geo-replicated images available, ArgoCD auto-sync applies manifests, service readiness checks pass.

**5.1.5 Backup & persistence**

Use Velero (or AKS Backup) to snapshot PVs daily; store in GZRS.

Secrets in Key Vault (not in cluster). Use External Secrets operator (pulls from Key Vault).

**5.1.6 Monitoring & SLOs**

Metrics: node readiness, pod restarts, pod startup latency, image pull time.

Alerts: UnavailableNodes > 0 for >2 minutes; ImagePullBackOff events.

**5.1.7 IaC / CLI samples (skeleton)**
# scale DR app pool (example)
az aks nodepool scale \
  --resource-group rg-prod-we \
  --cluster-name aks-prod-we \
  --name app \
  --node-count 4


Bicep skeleton for AKS nodepool omitted here for brevity — include module aks.bicep parameterized by region and node counts.

**5.1.8 Cost optimization**

Keep DR app pool minimal, use auto-scale. Pre-pull images (DaemonSet) to reduce startup time. Use spot for noncritical workloads.

**5.2 Azure Database for PostgreSQL — Flexible Server**
**5.2.1 Purpose**

Primary transactional datastore.

**5.2.2 Configuration (Primary — North Europe)**

Resource name: pg-prod-ne

Tier: General Purpose (GP_Gen5_4) or Memory Optimized if required by workload.

High availability: Zone-redundant HA enabled (if supported & required).

Storage: 512 GB (adjust by metrics), auto storage increase enabled.

Backups: PITR enabled (14 days default; tune per policy). Backups stored GZRS for cross-region durability.

**5.2.3 Replication (DR — West Europe**)

Create cross-region read replica: pg-prod-rep-we. This is asynchronous physical replication → RPO determined by replication lag.

Replica sizing: start with smaller SKU (GP_Gen5_2) for cost savings, ensure promotion time tested.

**5.2.4 Failover & promotion**

Promote replica via CLI/automation:

az postgres flexible-server replica promote \
  --name pg-prod-rep-we \
  --resource-group rg-prod-we


After promotion, update Key Vault connection strings and trigger app reload.

**5.2.5 Backups & PITR**

Enable PITR; schedule full backups as per RPO/RTO requirements.

**5.2.6 Monitoring & alerts**

Monitor replication lag (pg_stat_replication or Azure metric). Alert if lag > 15 minutes (business threshold).

Monitor CPU, I/O, and storage.

**5.2.7 Cost optimization & tradeoffs**

Replica cost vs RPO: smaller replica reduces cost but increases risk if it can’t catch up quickly.

For RPO ≈ 0, you need synchronous or application-level replication (not natively available for Flexible Server across regions) — consider VM-based PostgreSQL cluster (Patroni) at higher cost.

**5.3 Azure Virtual Machines (IaaS) — ASR**
**5.3.1 Purpose**

Legacy or infra VMs that cannot be containerized.

**5.3.2 Configuration & replication**

Use Azure Site Recovery (ASR) to replicate critical VMs from northeurope → westeurope.

Create Recovery Services Vault in DR RG, configure replication policies, map networks, and create Recovery Plans grouping VMs in start order.

**5.3.3 Failover orchestration**

Use ASR Recovery Plan to perform orchestration (start DB VM(s) first then app/others) and run post-script actions (mount disks, start services).

Test failover using ASR test failover capability.

**5.3.4 Backups**

Use Azure Backup for VM backup (daily incremental + weekly full) in addition to ASR if long retention required.

**5.3.5 Monitoring & alerts**

Monitor ASR replication health and RPO per VM. Alert on replication health or on increased replication window.

**5.3.6 Cost optimization**

Only protect critical VMs via ASR; noncritical VMs use image + redeploy pattern for DR (faster and cheaper reproduction).

**5.4 Azure Data Factory (ADF)**
**5.4.1 Purpose**

Orchestrate ETL/ELT and data movement pipelines.

**5.4.2 Setup**

Primary: adf-prod-ne linked to Git (Azure Repos/GitHub).

DR: adf-prod-we exists and links to same Git repository. Keep triggers disabled on DR until failover (or run DR pipelines in read-only validation).

**5.4.3 Self-Hosted Integration Runtime (SHIR)**

If SHIR is required for on-prem or private connectivity, run at least 2 SHIR nodes in DR region (or protect SHIR VM via ASR). Ensure SHIR can be registered to DR ADF instance.

**5.4.4 Failover & restore**

On failover: redeploy ARM templates from Git to DR ADF (or enable DR triggers if preconfigured). Update linked services/secrets to use DR Key Vault endpoints.

**5.4.5 Monitoring & alerts**

Alerts for failed pipeline runs, SHIR heartbeat missing, linked service connectivity issues.

# **6 — Networking, DNS & Security (LLD)**
**6.1 Network topology**

VNets:

vnet-prod-ne 10.10.0.0/16 with subnets: aks, app, db, private-endpoints.

vnet-prod-we 10.20.0.0/16 mirrored topology in DR.

Hub & Spoke: use a hub VNet per region for common services (firewall, NAT, monitoring).

Private Endpoints: Use private endpoints for Postgres, Storage, Key Vault.

**6.2 Global traffic & DNS**

Azure Front Door (Std/Premium) as global ingress. Configure backend pools: ne priority=1, we priority=2. Health probes: 10s interval, 3 probes threshold → ~30s cutover.

Use Azure Private DNS for Private Link zones and link to VNets.

**6.3 Security**

Key Vault: soft-delete & purge protection; separate vault per region or replicate secrets via runbook.

Network security: NSGs, Azure Firewall, restrict inbound only to Front Door / Application Gateway.

Identity: use Managed Identities for AKS workloads to access Key Vault & Storage.

#** 7 — Backup, retention & data protection**

Resource	Backup type	Retention (example)	Notes
PostgreSQL	PITR + full backups	14 days (tune per policy)	GZRS storage recommended
AKS PVs	Velero snapshots	7–14 days	Backups to GZRS
VMs	Azure Backup + ASR replication	30 days	Use vault in DR
ADF	Git	Continuous	Git is primary backup
Key Vault	Soft delete	90 days	Purge protection on

# **8 — Automation & failover runbooks **

The runbooks below are written to be inserted into an on-call runbook platform (Confluence/RunDeck/Playbooks) and automatable by an Azure Logic App / Durable Function. Replace <PLACEHOLDER> values.

8.1 Pre-failover automated checks (0 — 2 min)

Alert trigger: Monitor fires (Front Door backend unhealthy OR northeurope specific outage metric).

Run automated health probe collector: validate primary cluster unreachable for >120s.

Check PostgreSQL replication lag:

# Placeholder: retrieve replication lag via azure monitor metric or pg_stat_replication on primary if reachable


If replication lag > RPO threshold (15m), pause automation and alert DB team for manual decision.

8.2 Automated failover runbook (goal: complete ≤ 30 min)

Step 1 — Promote PostgreSQL replica (2–8 min)

Command:

az postgres flexible-server replica promote \
  --name pg-prod-rep-we \
  --resource-group rg-prod-we


Wait for server status Ready and accept connections. Validate SELECT 1;.

Step 2 — Update secrets (Key Vault) (8–9 min)

Update DB connection string secret in DR Key Vault (or swap Key Vault pointers):

az keyvault secret set --vault-name kv-prod-we --name DbConnectionString --value "<connstring_to_pg-prod-rep-we>"


If apps use External Secrets operator, wait for secret sync.

Step 3 — Scale DR AKS (9–17 min)

Scale nodepools:

az aks nodepool scale \
  --resource-group rg-prod-we \
  --cluster-name aks-prod-we \
  --name app \
  --node-count 6


Ensure nodes register and images are pulled. Use ACR geo-replication to avoid cold pulls.

Step 4 — Sync app manifests (ArgoCD/GitOps) (17–19 min)

Force ArgoCD sync or run kubectl apply -f overlays for DR. Ensure readiness probes green.

Step 5 — Switch traffic (19–20 min)

Update Azure Front Door backend priorities via ARM deployment or REST API to prefer we backends. Use a prebuilt ARM template for idempotent change.

Step 6 — Smoke tests (20–24 min)

Automated smoke tests (HTTP / DB insert / end-to-end business transaction). Example:

/health → HTTP 200

DB transaction: insert/test/rollback

If smoke tests fail, invoke rollback steps (restore Front Door to ne) and escalate.

Step 7 — Post-failover steps (24–30 min)

Scale DR to expected capacity if temporary; update incident with RTO metrics. Start extended validation (ETL, ADF pipelines).

8.3 Failback runbook (manual / semi-automated)

Ensure North Europe is healthy (AKS, DB primary patched/up).

Re-create replication from DR primary back to NE if required (create replica).

Sync data, validate via data checksums / application verification.

Update Key Vaults and AKS manifests.

Update Front Door to route back to NE (switch priorities).

Scale NE cluster to production sizes.

Decommission DR promotion (recreate pg-prod-rep-we as replica).
Failback typically takes longer than failover and requires manual verification.

**# 9 — Monitoring, Alerts & SLOs**
Key metrics & thresholds

Front Door backend health — alert when >3 failed probes in 30s.

Postgres replication lag — alert when > 15 minutes (critical); page DBA.

AKS node readiness — alert when UnavailableNodes > 0 for >2 minutes.

ASR replication health — alert on non-Healthy.

ADF pipeline failure — alert on failed runs for critical pipelines.

Dashboards

RTO dashboard: show detection time → failover start → DB promote → traffic switch → smoke test success.

Replication dashboard: replication lag, last backup time, backup success.

# **10 — DR test plan & cadence**
Test	Frequency	Scope
Automated smoke tests (no cutover)	Weekly	ArgoCD sync + small workloads in DR cluster
Non-prod full failover test	Monthly	Simulated failover on staging environment
Partial production failover (canary)	Quarterly	Failover a single AZ/region subset or service
Full production failover & failback	Semi-annual	Complete runbook execution, failback, and lessons learned

Post-test deliverables: RTO/RPO measurements, incident report, runbook improvements.

# **11 — Cost optimisation & tradeoffs**
Warm-Hot approach (recommended)

Pros: Lower cost than active-active; achieves RTO ≤ 30m if pre-warmed & automated.

Cons: Some ongoing compute cost for DR nodes and replica DB.

Cost levers

Keep DR node pools minimal; autoscale on failover.

Use smaller read replica SKU; only promote on failover.

ASR only for mission-critical VMs; others redeploy.

Use Reserved Instances / Savings Plans for predictable base capacity.

Estimated delta: Expect ~20–35% incremental cost vs pure cold-standby; far less than full active-active.

