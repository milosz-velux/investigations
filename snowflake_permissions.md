# Snowflake permissions — REFLECT platform, current schema

Source: Terraform in `data-platform-infrastructure/reflect/modules/{snowflake-core-base,snowflake-core,snowflake-database-roles}`, read off `main` 2026-12-10. Not a design doc — this is "what's actually deployed," reverse-engineered from the TF.

## 1. Account-role hierarchy (built once, `snowflake-core-base`)

```mermaid
flowchart BT
    ACCOUNTADMIN & ORGADMIN
    REFLECT_ADMINS -->|only role granted ACCOUNTADMIN/ORGADMIN| ACCOUNTADMIN

    SYSADMIN
    LOADERS --> SYSADMIN
    TRANSFORMERS --> SYSADMIN
    REPORTERS --> SYSADMIN
    DBT_CLOUD_METADATA_REPORTER & POWER_BI_REPORTER & SYNQ_REPORTER --> SYSADMIN
    CONFLUENT_CLOUD_LOADER & DLT_LOADER & SUPERMETRICS_LOADER & SNOWFLAKE_CONNECTOR_LOADER --> SYSADMIN
    REFLECT_GATEWAY & GENAI_HUB --> SYSADMIN
    REFLECT_HERMES --> TRANSFORMERS

    SNOWFLAKE_CORTEX_USER["SNOWFLAKE.CORTEX_USER (db role)"] --> REFLECT_CORTEX_USERS
    REFLECT_CORTEX_USERS --> SYSADMIN
```

- `REFLECT_HERMES` rides the same role devs use for dbt modeling — cross-domain dev-write/prod-read, no raw write.
- `GENERAL` is a pure access-control primitive: no developers/analysts, no raw/transform workloads. It exists only so `GENERAL_DATA_PRODUCTS_REPORTER` can be granted account-wide to `DYN_ALL_VELUX_USERS` — i.e. "every employee gets the docs-agent reporter tier."

## 2. Per-domain functional roles (`snowflake-core`, one instantiation per domain via `domain_configs/<d>.yml`)

Naming: plain workload role = `<domain>_<role>` (`vdp_loader`, `vdp_transformer`); solution-scoped = `<domain>_<workload>_<role>` (`vdp_aiqa_reporter`). The role list per workload comes from `domain_configs/<d>.yml`.

```mermaid
flowchart BT
    subgraph Per-domain d
        d_loader["&lt;d&gt;_loader"]
        d_transformer["&lt;d&gt;_transformer"]
        d_reporter["&lt;d&gt;_reporter"]
        d_wl_transformer["&lt;d&gt;_&lt;workload&gt;_transformer"]
        d_wl_reporter["&lt;d&gt;_&lt;workload&gt;_reporter"]

        d_loader --> LOADERS --> SCHEMACHANGE["SCHEMACHANGE_&lt;D&gt;_LOADER"] --> SYSADMIN
        d_transformer --> TRANSFORMERS --> DBTCLOUD["DBT_CLOUD_&lt;D&gt;_TRANSFORMER"] --> SYSADMIN
        d_transformer --> STREAMLIT["STREAMLIT_&lt;D&gt;_TRANSFORMER"] --> SYSADMIN
        DBTCLOUD --> MLOPS["MLOPS_&lt;D&gt;_TRANSFORMER"]
        d_reporter --> d_transformer
        d_reporter --> REPORTERS --> POWERBI[POWER_BI_REPORTER] --> SYSADMIN
        d_reporter --> REFLECT_GATEWAY
        d_wl_reporter --> d_wl_transformer
        d_wl_transformer --> d_transformer
    end
```

AAD/Entra (SCIM) bridge — these groups are **not created by this Terraform**, only granted into:

| AAD group | Grants into |
|---|---|
| `REFLECT_<DOMAIN>_DEVELOPERS` | `<domain>_loader` + `<domain>_transformer` (for `vdp`: also directly into `LOADERS`/`TRANSFORMERS` umbrellas) |
| `REFLECT_<DOMAIN>_ANALYSTS` | only the `data_products` reporter role — never other solution reporters (for `vdp`: also `REPORTERS` umbrella) |
| `REFLECT_<SOLUTION>S` | that solution's own reporter/transformer role |

**NDA carve-out (new, post-`hot.md`, #6493):** domains with `restricted_access: true` (e.g. `po`) are excluded from the account-wide `LOADERS`/`TRANSFORMERS`/`REPORTERS` umbrellas. Consequence: `REFLECT_VDP_DEVELOPERS`, which rides those umbrellas, no longer transitively reaches restricted domains. This isn't documented anywhere in the brain yet.

## 3. Database-role privilege tiers (`snowflake-database-roles`, one 3-tier set per database)

```mermaid
flowchart LR
    RW["&lt;DB&gt;_RW"] --> R["&lt;DB&gt;_R"] --> U["&lt;DB&gt;_U"]
```

| Tier | Grants |
|---|---|
| `_U` | `USAGE` on the database only |
| `_R` | `SELECT`/`REFERENCES` on tables, views, semantic views + `USAGE` on file formats/functions/procedures + `MONITOR` on pipes/dynamic tables + `OPERATE` on tasks + `READ` on stages |
| `_RW` | `MONITOR` + `CREATE SCHEMA` on the database, `ALL PRIVILEGES` on all current **and future** schemas and tables — uncapped; a schema owner can create anything schema-level |

Functional-role → database-role wiring (14 named rule sets, `locals.tf`):

- **Loaders** → raw-dev `_RW` only.
- **Transformers** → analytics/solution-dev `_RW` + raw/analytics-**prod** `_R` — never prod write.
- **Reporters** → prod-solution `_R` for their own solution, plus cross-solution `_U` (same domain, other solutions) when the workload is `data_products`.
- **Prod writes** (e.g. C4C sync-back) go through a separate, non-human-reachable `INTEGRATION_<DOMAIN>_<WORKLOAD>_TRANSFORMER` role with prod-solution `_RW` — deliberately keeps AAD-bound humans off prod write.

## 4. Auth paths

| Path | Who | Mechanism |
|---|---|---|
| RSA key pair | Service users (DBT Cloud, schemachange, Streamlit, MLOps transformers — one per domain/workload) | Fixed `default_role`, `default_secondary_roles_option = NONE` |
| Per-user PAT | Humans | Account-wide `REFLECT_DEFAULT_AUTH_POLICY`; `NETWORK_POLICY_EVALUATION = ENFORCED_NOT_REQUIRED` (PAT works off-VPN — explicitly to support Claude Code); `max_expiry_in_days = 365` |
| AAD/SSO default role | SCIM-provisioned humans | A scheduled proc (`RECONCILE_AAD_USER_DEFAULTS`, owned by `ACCOUNTADMIN`) back-fills `DEFAULT_WAREHOUSE`/`DEFAULT_SECONDARY_ROLES` where SCIM left them null — otherwise Cortex Agent sessions fail with no active warehouse |

## 5. Cortex access — **correction to `reflect-brain/docs/hot.md`**

`hot.md` currently says *"Only `REFLECT_VDP_DEVELOPERS` wired today."* The code (`cortex.tf`) shows **three** live paths into `REFLECT_CORTEX_USERS`:

```mermaid
flowchart LR
    VDP[REFLECT_VDP_DEVELOPERS] --> CU[REFLECT_CORTEX_USERS]
    CODEX["AAD-SSO-CHATGPT-CODEX\n(shared Entra group, Workday training + VP approval, #7041)"] --> CU
    CC["CLAUDE_CODE_DEVELOPERS\n(SECURITYADMIN-owned, no REFLECT_ prefix)"] -->|broker-managed, per-user| CU
    CU --> SYSADMIN
```

`CLAUDE_CODE_DEVELOPERS` replaces the old SCIM `REFLECT_CC_DEVELOPERS` path; migration deadline 2027-01-15. This memory is now updated — see `reflect-brain/docs/hot.md`.

## 6. Access broker (`access_broker.tf`, `GOVERNANCE.ACCESS` schema)

```mermaid
flowchart LR
    U[Human, via portal] -->|REQUEST_ACCESS| INTENT[ENTITLEMENT_INTENT\npending]
    APPROVER[Registered approver] -->|APPROVE_ACCESS| INTENT
    INTENT -->|grants role, path='portal'| ROLE[Native SECURITYADMIN-owned\nfunctional role]
    ROLE -->|REVOKE_ACCESS\nTTL expiry| INTENT
    TASK["NOTIFY_ACCESS_REQUESTS\n(serverless task, every 5 min, prod only)"] -->|emails approvers| APPROVER
    ALL[Every proc] -.EXECUTE AS OWNER = SECURITYADMIN.-> ROLE
```

- Tables: `GRANTABLE_ROLES` (registry: role, domain, kind, self-service flag, approvers, max TTL, risk tier), `ENTITLEMENT_INTENT` (lifecycle), `AUDIT_LOG`, `DEPARTMENT_POLICIES` (seeded, unused — pending Workday feed #4807), `CONFIG`.
- Guardrails live **in the proc body** (allowlist + self-service flag + hardcoded admin denylist), not in grants — callers get `USAGE` on the procs only, never `GRANT` themselves.
- `REVOKE_ACCESS` (#4978) only un-grants the broker's own `path='portal'` direct grants — it never touches the Entra/SCIM path.
- Only grants native SECURITYADMIN-owned roles, never SCIM/AAD roles — deliberate, so the broker never fights Azure group-membership reconciliation.

## 7. Warehouses / resource monitors

One `snowflake_resource_monitor` per **workload** (not per role): `<workload>_MONTHLY`, credit quota from `domain_configs/<d>.yml`, notify at 50/75/90%, suspend at 100%, suspend-immediate at 105%. Notifies only `REFLECT_ADMINS` (business-contact emails fail Snowflake's real-user validation). Warehouse `USAGE`+`MONITOR` granted per functional role via `map_functional_role_warehouse`.

## 8. Other scoped/incomplete items worth knowing

- `VDP_TRANSFORMER` alone also gets `GOVERNANCE.COST_MONITOR_R` + `GOVERNANCE.PRICING_R` (explicit `domain == "vdp"` filter, #5638 — "only vdp reads pricing today, widen the filter to add a domain").
- `REFLECT_GATEWAY` has a special-cased **dev**-only solution-DB reader grant that bypasses the normal prod-only reporter chain, so dev Cortex Agents/MCP servers are discoverable before prod promotion.
- NDA-gated domains (`restricted_access: true`) are a recent carve-out (#6493) not yet reflected in brain docs.

## Caveats

- Read off `main`; doesn't account for uncommitted/open PRs against these modules.
- Diagrams are a simplification of the TF `for_each`/locals logic, not a 1:1 grant dump — verify against the actual `.tf` files before treating any single grant as authoritative for an access decision.
