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

## Arguments against (keep it in Prefect/reflect-ingestion)

- **Ops already solved there**: Key Vault secrets, worker image, per-market deployment/schedule objects, monitoring the team already reads. A separate tool rebuilds all of that from zero.
- **Client reuse**: `EwaC4CClient` in #209 subclasses the repo's existing `C4CClient` (auth, paging, retries, completeness checks) — one C4C integration surface, not two codebases independently talking to C4C.
- **Precedent already accepted**: ADR 0008 already lets Prefect-driven integration users write to prod operational tables (C4C voice-assistant sync). Write-back isn't an unprecedented class here, it's the same pattern one hop further.
- **Skill/team fit**: the people building this already work in nesso-prefect/reflect-ingestion; a new stack (Container App / Function + its own CI/secrets) is new surface to own and staff.
- **Safety scaffolding reusable**: `dry_run`, `c4c_env` qa→prod gating, dev-guard — easier to inherit from existing integration-writer conventions than reinvent in a new tool.
- **Shipping speed**: reusing working infra now vs. building new infra under the same deadline — revisit "right home" later once it's proven in prod.
- **Volume may not stay trivial**: 5 markets hourly today; more markets/categories later is still "more of the same," which Prefect already scales/schedules for.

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
