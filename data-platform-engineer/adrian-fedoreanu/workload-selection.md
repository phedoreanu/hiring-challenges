# Workload selection and cost data

## Good fit for on premises

- Runs on one node: pandas, Polars, DuckDB or plain SQL, with no Spark stage
  that needs more than one machine.
- Small inputs and outputs, a few GB per run, which fit the VM's memory.
- Sources already on premises (ERP, OT historian, file shares). The data then
  crosses the link once, as the finished table.
- Runs often and briefly, so fixed overhead per run makes up a large share of
  its cost.
- Batch with a relaxed SLA (hours, not minutes), idempotent, safe to rerun.
- Few ties to Databricks: no `dbutils`, notebook widgets, DLT, Photon or
  Databricks-only libraries.

## Poor fit

- Needs Spark parallelism, or reads large tables that already sit in ADLS. That
  means egress charges and a slow link for every run.
- Tight SLA, or a critical consumer without a fallback.
- Depends on Unity Catalog row filters, column masks or lineage inside the
  job.
- Needs GPUs or Databricks ML tooling.
- Its data is classified for a restricted network zone that the on-prem host
  is not part of.

## Cost and operational data to collect before claiming savings

Per job, over at least 30 days:

| Data                                                      | Source                                                          |
|-----------------------------------------------------------|-----------------------------------------------------------------|
| DBUs and cost per run, per month                          | `system.billing.usage` joined with `system.billing.list_prices` |
| Run count, duration, queue and start-up time              | `system.lakeflow.job_run_timeline`                              |
| Compute mode (performance-optimized or standard, classic) | Job settings                                                    |
| Peak memory and CPU                                       | Job metrics, or one trial run                                   |
| Bytes read and written, and where they live               | Query history, storage metrics                                  |
| Failure rate and rerun count                              | `system.lakeflow.job_run_timeline`                              |
| SLA and downstream consumers                              | Data team                                                       |

The same job on cheaper cloud compute:

- Serverless standard mode, a classic single-node job cluster, and several small
  jobs merged into one run.
- Outside Databricks: Azure Container Apps jobs or AKS, billed per second of
  CPU and memory.

On premises, fully loaded per month:

- VM share (hardware write-off or internal charge), licences, backup, power.
- Engineering time to port and test the job.
- Operations hours: patching, incidents, on call.
- Network: ExpressRoute share or extra bandwidth, Azure egress if the job reads
  cloud data, private-endpoint charges.
- Security work: identity set-up, firewall changes, reviews.

The claim is the cloud cost minus the full on-prem cost, compared against the
cheapest cloud option rather than the current one.
