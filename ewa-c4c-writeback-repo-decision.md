# EWA → C4C write-back: repo decision

Prep notes for "Reverse ETL / write-back repo decision" meeting, 2026-11-30.

## EWA, in short

- Email Writing Assistant (Piotr Marek, label `EWA`). GenAI Hub chat assistant for drafting replies.
- New mode: reads open C4C tickets, drafts a reply via GenAI Hub, **writes it back into C4C as an unsent draft** — replaces the Blue Prism RPA robot.
- Human (CIC agent) still reviews + sends. Automation only reaches "drafted, awaiting approval."
- Refs: [`aia-open-webui#374`](https://github.com/VELUX/aia-open-webui/issues/374) (flow), [#376](https://github.com/VELUX/aia-open-webui/issues/376) (scheduling), [#372](https://github.com/VELUX/aia-open-webui/issues/372) (creds), [#403](https://github.com/VELUX/aia-open-webui/issues/403) (cross-country routing, open), [#413](https://github.com/VELUX/aia-open-webui/issues/413) (feedback via C4C, new) · [`data-platform-data-products#5875`](https://github.com/VELUX/data-platform-data-products/issues/5875) (OData POC) · [#5174](https://github.com/VELUX/data-platform-data-products/issues/5174) (EWA as OWUI pipe)

## Status quo

- Prototyped in **`nesso-prefect`** (branch `c4c-ticket-email-draft-writer`, Piotr).
- 2026-11-20: Filip moved the same logic into **[`reflect-ingestion#209`](https://github.com/VELUX/reflect-ingestion/pull/209)**. Open, 0 reviews as of 11-26.
- Mirrors the read-side call already made: `nesso-prefect` C4C ingestion PRs [#1294](https://github.com/VELUX/nesso-prefect/pull/1294)/[#1299](https://github.com/VELUX/nesso-prefect/pull/1299) closed 11-03, "superseded by [`reflect-ingestion#176`](https://github.com/VELUX/reflect-ingestion/pull/176)."

## Position: neither repo

- `reflect-ingestion`/`nesso-prefect` = **EL**, one-directional, volume-shaped (paginate, extract, load RAW).
- Draft-writer per ticket: one read, one LLM call, one write-back, one status flip, one log row. No T, no volume, direction reversed.
- Only Snowflake touch is `EWA.DRAFT_LOG` — an observability log, not a modeled product.
- Same failure mode ADR 0011 (publish-then-activate) already rejected for egress: operational-system logic bolted onto the EL stack because that's where the scheduler happens to be.
- Candidate alternative: add the write-back step to the existing **`ewa` OWUI pipe** (#5174) — it already owns the GenAI Hub side of this loop. Open gap either way: something still has to poll/trigger per idle ticket.

## Flow

```mermaid
flowchart TD
    subgraph PREFECT["INFRA: nesso-prefect / reflect-ingestion worker (hourly, per market, staggered)"]
        A[Scheduled run starts]
        C{Any tickets?}
        E{"Last msg\nfrom customer?"}
        Skip[Skip ticket]
        G["Draft reply text"]
        J{"Confirmed unsent?"}
        K["Abort — no status change"]
        Z[End run]
    end

    subgraph C4C["INFRA: SAP C4C (OData API)"]
        B["Query open tickets\n(status Open/Reopen + team)"]
        D["Read email thread"]
        H["Write draft\n(header → notes body → recipient)\nTransmissionStatusCode=1"]
        I["Read back draft"]
        L["PATCH status → Awaiting Approval (Y5)"]
    end

    subgraph GENAI["INFRA: GenAI Hub / OWUI ('ewa' pipe)"]
        F["Call model 'ewa-&lt;market&gt;'\npersona + market + thread"]
    end

    subgraph SNOWFLAKE["INFRA: Snowflake"]
        M["Write 1 row\nSCI_DLT_RAW_&lt;ENV&gt;.EWA.DRAFT_LOG"]
    end

    A --> B --> C
    C -- no --> Z
    C -- yes --> D --> E
    E -- VELUX replied last --> Skip
    E -- yes --> F --> G --> H --> I --> J
    J -- no/sent --> K
    J -- yes --> L
    L --> M
    Skip --> M
    K --> M
    M --> Z
```

- `Y5` (Awaiting Approval) drops the ticket from the queue filter next run — that's the idempotency, no separate dedupe table.
- Nothing in this flow sends the email; a human sends from the C4C UI.
- `dry_run` / `c4c_env` are explicit per-market switches; all markets currently disabled.

## Open items

- Is `#209` the sole live implementation now, or does the `nesso-prefect` branch need formal closure (mirrors #1294/#1299 → #176)?
- Cross-country routing (#403) — was the 11-18 discussion held, outcome?
- If pipe-based: who owns the scheduler/trigger piece — open either way.

## Arguments against using Prefect for this at all

- **Wrong workload shape.** Prefect/nesso-prefect is tuned for batch extracts — paginate, land, retry a record. This is one ticket → one LLM call → one write → one status flip. Request/response, not batch.
- **Polling instead of reacting.** Hourly cron per market is a crude stand-in for "customer replied" — an event the flow has no way to react to directly. That's a trigger-design smell, not a scheduling detail.
- **Wrong risk/retry model.** Prefect's retry story is built for "re-run a failed load, duplicates are fine, downstream dedupes." Here a bad retry can double-post to a live customer-facing system. The safety (`dry_run`, unsent read-back, status-flip gating) is being hand-built *inside* the flow specifically because the orchestrator's own guarantees don't fit — a sign this is the wrong orchestrator.
- **Shared blast radius.** The write-back ships inside the same worker image / deploy pipeline as bulk C4C ingestion (worker chart bump 2.0.33→2.0.34 in #209). A bad ingestion deploy can take down ticket drafting, and vice versa — two unrelated failure domains welded together.
- **Wrong ownership boundary.** Business rules that change often — routing (#403), personas, status codes — would live behind a data-engineering PR process (schemachange, worker image, Prefect deployment YAML) instead of with whoever owns the EWA business logic.
- **Client reuse is a false economy.** `EwaC4CClient` subclassing the EL-oriented `C4CClient` bolts write permissions onto a client built and reviewed for safe reads — raises the blast radius of any ingestion-side bug touching write code by proximity, not by design.
- **No natural kill switch.** Pausing/inspecting one market means editing a Prefect deployment in a data repo, not flipping a flag in a tool built for this use case with per-market visibility.

## Proposed approach: a dedicated application

- A small, purpose-built service owning the whole loop: trigger → read C4C → call GenAI Hub → write C4C → log. Not a data pipeline, not shoehorned into `reflect-ingestion`/`nesso-prefect`.
- Maps directly onto the pattern the platform already accepted for egress (ADR 0011, publish-then-activate): a thin activation layer talks to the operational system; the data platform stays out of it. Boomi plays that role for CPQ/Snow Atlas — EWA needs its own equivalent since there's no iPaaS wired for C4C writes.
- Natural home: extend the existing **`ewa` OWUI pipe** (`aia-open-webui`, #5174) — it already owns GenAI Hub auth, personas, and the SP/ACL plumbing — with a small scheduled companion job, rather than invent a second stack. Alternative: a standalone minimal service (Azure Container App Job) with its own repo/CI, own Key Vault scope limited to EWA+C4C, own deploy cadence independent of data ingestion releases.
- Either way: its own monitoring/kill-switch per market, owned by the team that owns EWA's business rules, with a deploy lifecycle decoupled from bulk C4C ingestion.
- Open question to size this at the meeting: does it need an event-driven trigger (C4C webhook/change feed, if it exists) instead of polling, now that it's not inheriting Prefect's cron-by-default pattern.

## Design: ship it as a `velux_plugins` operational script in `aia-open-webui`

Reuses a pattern this exact repo already proved out for the retention-policy CronJob — operational script baked into the main image, Helm CronJob, 3-gate safety. No new stack, no new repo, and it never touches `nesso-prefect`/`reflect-ingestion`.

```mermaid
flowchart LR
    subgraph AKS["aia-open-webui AKS deployment"]
        CJ["CronJob: ewa-ticket-drafts\n(velux_plugins/scripts/ewa_ticket_drafts/)\nHelm: enabled / suspend flags"]
        PIPE["'ewa' OWUI pipe\n(existing, #5174)"]
    end
    KV["Key Vault\newa-c4c-*-credentials\newa-genai-hub-*-credentials"]
    C4C["SAP C4C OData API"]
    PG["Postgres (existing open-webui DB)\nwebui.vx_ewa_draft_log"]
    LF["Langfuse\n(existing trace plumbing)"]

    CJ -- "reads secrets" --> KV
    CJ -- "query queue / thread / write draft / status patch" --> C4C
    CJ -- "internal call, same cluster" --> PIPE
    CJ -- "1 row per run" --> PG
    CJ -- "run trace" --> LF
```

- **Script**: `velux_plugins/scripts/ewa_ticket_drafts/run.py`. Four calls only — query queue, read thread, write draft, patch status — a dedicated minimal C4C client, *not* a subclass of the ingestion-oriented `C4CClient`. No pagination/retry machinery it doesn't need.
- **GenAI Hub call**: in-cluster call to the already-running `ewa` pipe — reuses its auth, personas, market config as-is; no second integration to GenAI Hub.
- **Scheduling**: Helm CronJob per market (or one job iterating markets), mirrors the retention CronJob's `velux_*.yaml` template. Cadence starts as hourly; swapping to event-driven later (if C4C exposes change notifications) only changes the trigger, not the script body.
- **Safety — same 3-gate convention as retention**: `enabled` (Helm, per market) / `suspend` (K8s) / `dryRun` (script), all default `true`. Flipping a market on/off is a Helm values change, not a data-repo PR.
- **Secrets**: reuse the Key Vault secrets already provisioned for #209 (`ewa-c4c-*-credentials`, `ewa-genai-hub-*-credentials`) — just mounted into this CronJob instead of a Prefect block.
- **Draft log**: no Snowflake. Plain `INSERT` into the Postgres database open-webui already runs in AKS (`webui.vx_ewa_draft_log`), same schema-agnostic `search_path` trick as the retention audit table (`webui.vx_retention_audit`). Local, already-provisioned, no DLT/Snowflake dependency at all for this flow.
- **Observability**: CronJob logs in the existing cluster logging; optional Langfuse trace per run via the plumbing the `ewa` pipe already emits traces through.
- **Deploy lifecycle**: ships with `aia-open-webui` releases, but is its own CronJob/Helm template — a bad `nesso-prefect`/`reflect-ingestion` deploy can't touch it, and a bad change here can't touch bulk C4C ingestion. Directly answers the "shared blast radius" argument above.
- **Ownership**: lives next to the pipe code the EWA/GenAI Hub team already owns — business-rule changes (routing, personas, status codes) are a PR in `aia-open-webui`, reviewed by that team, not a data-engineering PR touching schemachange/worker images.
