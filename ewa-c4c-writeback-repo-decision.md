# EWA → C4C write-back: repo decision

Prep notes for the "Reverse ETL / write-back repo decision" meeting, 2026-11-30.

## What EWA is, today

Email Writing Assistant (Piotr Marek, label `EWA` in
`VELUX/data-platform-data-products`) started as a GenAI Hub chat assistant
that drafts replies to customer emails. It has since grown a second,
automated mode: **reading open C4C service tickets and writing the draft
reply back into C4C itself**, replacing the existing Blue Prism RPA robot.
A human (CIC agent) still reviews and sends — the automation only gets the
ticket to "drafted, awaiting approval."

Key issues:
- [`aia-open-webui#374`](https://github.com/VELUX/aia-open-webui/issues/374) — drafting flow (read ticket → GenAI Hub → unsent draft)
- [`aia-open-webui#376`](https://github.com/VELUX/aia-open-webui/issues/376) — per-market hourly scheduling
- [`aia-open-webui#372`](https://github.com/VELUX/aia-open-webui/issues/372) — credentials/access (C4C + Snowflake)
- [`aia-open-webui#403`](https://github.com/VELUX/aia-open-webui/issues/403) — cross-country routing decision (sales org vs. customer country vs. handling queue), open
- [`aia-open-webui#413`](https://github.com/VELUX/aia-open-webui/issues/413) — structured agent feedback via C4C, new, open
- [`data-platform-data-products#5875`](https://github.com/VELUX/data-platform-data-products/issues/5875) — original C4C OData write-back POC (unsent-draft field codes, auth)
- [`data-platform-data-products#5174`](https://github.com/VELUX/data-platform-data-products/issues/5174) — EWA exposed as an OWUI Pipe (`model: "ewa"`), the API surface RPA/automation calls into

## The repo question

Code was first prototyped in **`nesso-prefect`** (branch
`c4c-integration-ticket-emails-poc` / `c4c-ticket-email-draft-writer`,
Piotr). On 2026-11-20, Filip opened
[`reflect-ingestion#209`](https://github.com/VELUX/reflect-ingestion/pull/209)
— the same logic, moved into `reflect-ingestion`. Open, zero reviews as of
2026-11-26.

This mirrors a decision already made on the *read* side: `nesso-prefect`
PRs [#1294](https://github.com/VELUX/nesso-prefect/pull/1294) /
[#1299](https://github.com/VELUX/nesso-prefect/pull/1299) (C4C email/ticket
text ingestion) were closed 2026-11-03, "Superseded by
[`reflect-ingestion#176`](https://github.com/VELUX/reflect-ingestion/pull/176)"
— the platform's C4C ingestion now lives in `reflect-ingestion`.

**Position argued going into the meeting: neither.** `reflect-ingestion` /
`nesso-prefect` are an **EL** pair — source → ADLS/DLT → Snowflake RAW,
one-directional, volume-shaped, built for paginated extraction and record
retries. The EWA draft-writer does none of that: per ticket it's one read,
one LLM call, one write-back, one status change, one log row. No
transformation, no volume, and the data direction is *reversed* relative to
what either repo is for. The only Snowflake touch
(`SCI_DLT_RAW_<ENV>.EWA.DRAFT_LOG`) is an observability log, not a modeled
data product.

Putting it in either repo repeats the failure mode the platform already
rejected for egress in
[ADR 0011 — publish-then-activate](https://github.com/VELUX/data-platform-data-products)
(see `reflect-brain/docs/decisions/0011-publish-then-activate.md`): logic
that touches an operational system belongs in a thin
integration/activation layer, not folded into the data platform's EL
tooling, "because that's where the scheduler already is."

**Why Prefect got reached for anyway (the real trade-off):** it's not a
data-volume argument, it's ops convenience — Key Vault wiring, a worker
image, per-market deployment/schedule objects, and monitoring the team
already knows how to read. A separate tool has to re-solve secrets +
schedule + monitoring from scratch.

**Candidate alternative:** extend the existing `ewa` OWUI Pipe
(`aia-open-webui`, see #5174) with the write-back step instead of a new
Prefect flow — it already owns the GenAI Hub side of this exact loop, so
"call C4C to save the draft" is one more step in a pipe that already exists,
not a new flow in a data-ingestion repo. Open question for the meeting:
does this still need a cron-like trigger outside chat completions (yes —
nothing calls the pipe per idle ticket today), and if so, where does that
scheduler live if not Prefect.

## Flow (as implemented in `reflect-ingestion#209` / the `nesso-prefect` POC)

```mermaid
flowchart TD
    subgraph trigger["Per market, hourly (staggered :13/:23/:33/:43/:53)"]
        A[Scheduled run starts]
    end

    A --> B["Query open tickets\nServiceRequestCollection\nstatus in (Open=1, Reopen=Y2) + team"]
    B --> C{Any tickets?}
    C -- no --> Z[End run]
    C -- yes --> D["Per ticket:\nread email thread\n(servicerequestinteraction, oldest→newest)"]

    D --> E{"Last message\nfrom customer?"}
    E -- no, VELUX replied last --> Skip[Skip ticket]
    E -- yes --> F["Call GenAI Hub\nmodel 'ewa-&lt;market&gt;' (OWUI Pipe)\npersona + market + thread"]

    F --> G["Draft reply text"]
    G --> H["Write draft to C4C\n3x POST: EMail header (subject tag)\n→ EMailNotes (body, TypeCode 10002)\n→ recipient\nTransmissionStatusCode=1 (not sent)"]

    H --> I["Read back the draft"]
    I --> J{"Confirmed unsent?"}
    J -- "no / sent" --> K["Abort — do NOT change ticket status"]
    J -- yes --> L["PATCH ticket status → Awaiting Approval (Y5)"]

    L --> M["Write one row to\nSCI_DLT_RAW_&lt;ENV&gt;.EWA.DRAFT_LOG"]
    Skip --> M
    K --> M
    M --> Z

    style H fill:#f9d5a7,stroke:#333
    style F fill:#a7d8f9,stroke:#333
    style L fill:#f9a7a7,stroke:#333
```

Notes on the diagram:
- Status `Y5` (Awaiting Approval) removes the ticket from the `1`/`Y2` queue
  filter on the next run — this is the idempotency mechanism, not a
  separate dedupe table.
- A human (CIC agent) reviews the draft in the C4C UI and sends it manually;
  nothing in this flow transmits the email.
- `dry_run` and `c4c_env` (`qa`/`prod`) are explicit per-market switches;
  every market currently ships disabled.

## Open items to raise

- Is `reflect-ingestion#209` the only live implementation now, or does the
  `nesso-prefect` branch still need to be formally closed (mirroring how
  #1294/#1299 were closed in favour of #176)?
- Cross-country routing (#403) — was the 18 Nov discussion held, and what
  was decided?
- If the pipe-based alternative is adopted, who owns the scheduler/trigger
  piece — still an open gap either way.
