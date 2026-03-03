# Plan: kusto-env-detail Skill

## Context

After running `/kusto-env-summary`, the user gets high-level environment metadata and a `resourceKusto` value containing Kusto connection variables. Currently there's no easy way to run the follow-up diagnostic queries that use those connection variables. This skill automates 10 diagnostic Kusto queries that provide architecture types, lifecycle operations, migration jobs, workflow properties, and more.

## Files to Create

```
C:\Users\chenlu\.claude\skills\kusto-env-detail\
├── skill.md                    # Skill definition (~120 lines)
└── references/
    └── queries.kql             # 10 query templates with section markers
```

## skill.md Structure

Follow the exact pattern from `kusto-env-summary/SKILL.md`:

**Frontmatter:**
```yaml
---
name: kusto-env-detail
description: >
  Run detailed Kusto diagnostic queries for a Power Platform / Dataverse environment
  using the resourceKusto connection variables from kusto-env-summary output. Covers
  resource events, architecture types (Flow RP, WFM FE, Runtime), RiskSDP island moves,
  lifecycle operations, migration jobs, MTA workflow properties, communication events,
  and Logic App workflow properties. Use when the user says "env detail",
  "environment detail", "kusto env detail", or wants deeper diagnostics after running
  env-summary.
---
```

**Workflow steps:**
1. **Obtain resourceKusto** — Retrieve from current session's env-summary output. Parse to extract `_environmentId`, `_cluster`, `_database`, `_resourceCluster`, `_resourceDatabase`, `_logicAppCluster`, `_logicAppDatabase`.
2. **Load query templates** — Read `references/queries.kql`, split by `//== Q<N>:` markers.
3. **Build preamble** — The `resourceKusto` value + additional `let` variables (`_environmentSuffix`, `_traceStartTime`, `_traceEndTime`, `_resourceStartTime`, `_resourceEndTime`).
4. **Execute queries** — 10 separate `mcp__azure__kusto` calls. Each = preamble + query body. Always set `tenant: 72f988bf-86f1-41af-91ab-2d7cd011db47`.
5. **Format results** — Single-row → vertical Column/Value table. Multi-row → columnar table. No results → `_No results returned._`
6. **Save to file** — Write to `{_environmentId}-env-detail.md` in current working directory.
7. **Display and declare** — Show full results in console. Output `Env Detail {QueryName}` declarations.

**Connection routing table:**

| Query | Name | Cluster | Database |
|-------|------|---------|----------|
| Q1 | ResourceEvents | `_resourceCluster` | `_resourceDatabase` |
| Q2 | Flow RP Arch Type | `_cluster` | `_database` |
| Q3 | WFM FE Arch Type | `_cluster` | `_database` |
| Q4 | Runtime Arch Type | `_cluster` | `_database` |
| Q5 | RiskSDP Island Move | `https://capaeprodglobal.kusto.windows.net` | `capaeprod` |
| Q6 | Lifecycle Operations | `_resourceCluster` | `_resourceDatabase` |
| Q7 | Migration Jobs | `_cluster` | `_database` |
| Q8 | MTA WorkflowProperties | `_cluster` | `_database` |
| Q9 | CommunicationEvents | `_cluster` | `_database` |
| Q10 | LA WorkflowProperties | `_logicAppCluster` | `_logicAppDatabase` |

## queries.kql Structure

Single file with 10 sections delimited by `//== Q<N>: <Name> ==` markers. Each query is stored WITHOUT `cluster().database()` prefix (we connect directly to the target). Uses the user's exact KQL from the original combined query.

**Preamble** (prepended at runtime, NOT in the file):
```kql
{resourceKusto}
let _environmentSuffix = split(_environmentId, "-")[-1];
let _traceStartTime = ago(2d);
let _traceEndTime = now();
let _resourceStartTime = ago(28d);
let _resourceEndTime = now();
```

**10 queries** (exact KQL from user, stripped of `cluster().database()` prefix):
- Q1: ResourceEvents (EnvironmentState) — 2d lookback
- Q2: Flow RP Arch Type (TraceEvents, GetSelfHostArchitectureType) — 2d
- Q3: WFM FE Arch Type (TraceEvents, SetEnvironmentInformation) — 2d
- Q4: Runtime Arch Type (TraceEvents, PAutoBgExtn/RuntimeService) — 2d
- Q5: RiskSDP Island Move (RiskSDP_IslandMoveOperations) — no time filter
- Q6: Lifecycle Operations (ResourceEvents, EnvironmentLifecycleOperationState) — 28d
- Q7: Migration Jobs (BJSJobHistory, MTAMoveFlow/CmkMigration) — 28d
- Q8: MTA WorkflowProperties (TraceEvents, WorkflowProperties) — 2d
- Q9: CommunicationEvents (CommunicationEvents, Incoming/End) — 2d
- Q10: LA WorkflowProperties (WorkflowProperties, flow counts) — 2d

## Output Format

### File: `{GUID}-env-detail.md`
```markdown
# Environment Detail

**Environment ID:** `{GUID}`
**Query Date:** {YYYY-MM-DD}

---

### Q1: ResourceEvents
| Column | Value |
|--------|-------|
| env_time | ... |
...

### Q5: RiskSDP Island Move
_No results returned._

### Q7: Migration Jobs
| callback | arg_min_env_time | ... |
|----------|-----------------|-----|
| MTAMoveFlow... | 2026-... | ... |
```

### Session declarations
```
Env Detail ResourceEvents: env_time=..., resourceState=..., ...
Env Detail FlowRPArchType: returnedArchType=..., isOnSelfHost=..., ...
Env Detail RiskSDPIslandMove: (no results)
Env Detail MigrationJobs[0]: callback=..., count_=..., ...
```

## Error Handling

- **Missing resourceKusto**: Stop, ask user to run `/kusto-env-summary` first.
- **Single query failure**: Mark section as `_Query failed: {error}_`, continue with remaining.
- **Timeout**: Retry once, then mark as failed and continue.
- **All queries fail**: Report common error (likely auth), don't write partial file.

## Verification

1. Run `/kusto-env-summary <GUID>` to get resourceKusto
2. Run `/kusto-env-detail` and verify all 10 queries execute
3. Check `{GUID}-env-detail.md` is written with all sections
4. Verify session declarations are output for each query result
