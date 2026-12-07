# Data Platform Challenge: running small jobs on premises

Adrian Fedoreanu

![Architecture](architecture.jpg)

Diagram source: [`architecture.mmd`](architecture.mmd). Workload criteria and
cost data: [`workload-selection.md`](workload-selection.md). Pilot plan:
[`pilot-plan.md`](pilot-plan.md).

## Recommendation

Pilot one or two small jobs on an existing on-prem VM, but leave UC OSS out of
the data path. Before moving anything, price the same jobs on cheaper cloud
compute, because that is the real baseline.

1. Cheaper cloud compute comes first. Serverless jobs run in
   performance-optimized mode by default. Standard mode uses fewer DBUs for jobs
   that can wait 4 to 6 minutes to start. Classic single-node job clusters are
   another option. Plain Python jobs can also run outside Databricks in Azure,
   on Container Apps jobs or AKS, writing to the same ADLS with a managed
   identity: no firewall changes, no on-prem operations. If these close most of
   the gap, there is nothing to move.
2. Use one catalog. Azure Databricks can federate only a fixed list of
   catalogs (Hive metastores, Snowflake, OneLake and a few others), and UC OSS
   is not on it. I found no documented Delta Sharing between UC OSS and
   Databricks either. Running UC OSS would mean a second catalog with its own
   grants, and every table registered twice. Databricks Unity Catalog already
   lets external engines create, read and write external Delta tables through
   credential vending, so the on-prem job can use it directly. UC OSS becomes
   worth it only if on-prem tools other than Databricks need a catalog for
   on-prem data.
3. The data stays in ADLS. The files live in an ADLS Gen2 container that Unity
   Catalog knows as an external location. The catalog maps a table name to a
   path and holds the grants, but it does not move files. Delta makes the
   hand-off safe: a commit is atomic, so Databricks never reads half a run, and
   time travel undoes a bad run.

## Data path

1. Once, the data team registers a new external table in Unity Catalog on a
   path under the external location. The Databricks job keeps its own table.
2. The job reads its sources on premises.
3. It gets an Entra ID token. The host has no identity Entra trusts by default,
   so use the managed identity of an Azure Arc-enabled server, or a
   certificate on a service principal; never a client secret.
4. It asks Unity Catalog for a short-lived credential scoped to its table.
   This needs external data access enabled on the metastore and
   `EXTERNAL USE SCHEMA` on one schema.
5. It writes Parquet files and the Delta commit to ADLS through the private
   endpoint. Each table has one writer.
6. Consumers read a view. Rollback repoints the view at the Databricks table.

If vending does not work with the Python Delta writer on Azure, the fallback is
a service principal with Storage Blob Data Contributor on that one container.
This works, but the grants then sit outside the catalog. A downstream trigger,
when needed, can be a Databricks table-update or file-arrival trigger.

## Infrastructure and controls

- **Runtime:** a container on an existing, patched Linux VM, run by a systemd
  timer or the current scheduler. Kubernetes only if an on-prem cluster with
  an operations team already exists; building one for a pilot costs more than
  the savings. A Mac mini is fine for a week-long spike on test data, not for
  the pilot: it has no redundancy or server support and sits outside the
  managed fleet.
- **Network:** outbound HTTPS only, through ExpressRoute or the proxy. The
  allowlist holds the workspace URL, the storage `dfs` endpoint and
  `login.microsoftonline.com`. Nothing calls into the data centre, and
  private-endpoint DNS must resolve on premises.
- **Secrets:** none on disk where avoidable (Arc managed identity, or a
  certificate held in Key Vault or the on-prem vault).
- **Monitoring:** exit code, duration and rows written go to existing
  monitoring. A Databricks alert checks the last commit time, which catches a
  job that never started.
- **Recovery:** jobs are idempotent per date partition and can be rerun. The VM
  setup is code, and the same container can run on Databricks.
- **Ownership:** the data team owns the job and the table, the infrastructure
  team owns the VM, and security and network own the identity and firewall
  rules. Each is named before go-live.

## Assumptions

Azure Databricks with Unity Catalog on ADLS Gen2, an ExpressRoute or VPN link,
and spare VM capacity. Questions for the platform, network, security and data
teams are in the [pilot plan](pilot-plan.md#questions-for-the-teams).

## What could go wrong

The proposal gets more expensive if jobs read cloud data back on premises,
because Azure charges egress, or if operations hours are left out of the
comparison. It gets less reliable with a single VM and two runtimes whose
library versions drift apart. It gets less secure if a long-lived storage
secret ends up on the host. Databricks lineage also stops at the table, since
it does not see the on-prem job.

## Sources

- [Azure Databricks: connect to external databases and catalogs](https://learn.microsoft.com/en-us/azure/databricks/query-federation/)
- [Azure Databricks: access Databricks data using external systems](https://learn.microsoft.com/en-us/azure/databricks/external-access/)
- [Azure Databricks: credential vending](https://learn.microsoft.com/en-us/azure/databricks/external-access/credential-vending)
- [Azure Databricks: run jobs on serverless compute](https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs)
- [Unity Catalog OSS documentation](https://unitycatalog.io/docs/)
