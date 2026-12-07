# Pilot plan

## Week 0: rule out the cheap answers

1. Rank jobs by serverless cost from the system tables, and keep those that
   pass [the fit criteria](workload-selection.md).
2. Run the top candidates in serverless standard mode and on a single-node
   classic cluster for a week. Price one of them on Azure Container Apps jobs
   too. If any of these removes most of the cost, stop here.

## Week 1: prove the data path (spike, test data)

Run these checks on a test schema, a test container and a throwaway VM or
laptop:

- The Python Delta writer (`deltalake`) gets a vended credential from Unity
  Catalog on Azure and commits to an external table.
- Databricks reads that table, and the Delta protocol and table features match.
  The writer must not create features Databricks cannot read, or the reverse.
- Writing through the private endpoint works from the on-prem network, DNS
  included.
- A failed run leaves no partial data visible.

If vending fails, test the fallback: a service principal with Storage Blob Data
Contributor on one container. Security must accept it before the pilot goes on.

## Weeks 2 to 5: shadow run (one or two jobs)

- Pick a job that runs at least daily, reads on-prem sources, needs less than
  about 10 GB of memory and has a non-critical consumer.
- Run it on the VM in a container, writing to a shadow table, while the
  Databricks job keeps writing the real one.
- Each day, compare row counts and a checksum over the key columns.
- For the last week, switch consumers to the on-prem output through the view.
  The Databricks job stays paused, not deleted.

## Acceptance criteria

| Criterion   | Target                                                                                                |
|-------------|-------------------------------------------------------------------------------------------------------|
| Correctness | Output matches the Databricks job on 100% of runs, or every difference is explained                   |
| Reliability | Success rate at least as high as the Databricks job over the same weeks                               |
| Freshness   | Data lands within the current SLA; the freshness alert fires on a skipped run                         |
| Cost        | Fully loaded monthly cost at least 30% below the cheapest cloud option (target to agree with finance) |
| Operations  | Under 2 hours of manual work per month after week 2; runbook and on call in place                     |
| Security    | No long-lived secret on the host; security review passed; access logged in Unity Catalog              |
| Rollback    | Tested once: consumers back on Databricks output within 1 hour                                        |

## Stop when

- Neither vending nor the fallback passes the security review.
- Delta compatibility issues need custom workarounds.
- The savings fall below the target once operations hours are counted.
- Firewall or private DNS changes take longer than the pilot itself.
- An incident affects a consumer.

## Rollback

Unpause the Databricks job and wait for a fresh commit to its table. Then
repoint the view at that table and stop the on-prem job. Remove the
`EXTERNAL USE SCHEMA` grant and the firewall rules, and delete the shadow table
after 30 days.

## Questions for the teams

- **Platform:** serverless spend per job from the system tables, which jobs use
  performance-optimized mode, and whether external data access is enabled.
- **Network:** link bandwidth, private-endpoint DNS on premises, and the
  lead time for firewall changes.
- **Security:** Azure Arc managed identity or certificates for on-prem
  workloads, data classification, and who approves `EXTERNAL USE SCHEMA`.
- **Data:** which jobs read on-prem sources, their SLAs and consumers, and who
  is on call after the move.

## After the pilot

The decision document holds the measured numbers against these criteria. It
recommends moving jobs of this type, keeping them on cheaper cloud compute, or
stopping.
