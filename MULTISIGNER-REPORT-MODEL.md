# Multi-Signer Report — Relationship Model

Design document for a third report template (working name `MultiSignerReport.pbip` →
`dist\MultiSignerReport.pbit`) analyzing **multi-signer envelope routing** on eSignature
envelope data: who signs, in what order, where envelopes stall, and which recipients
bounce or decline.

Companion document: [MULTISIGNER-REPORT-SCHEMA.md](MULTISIGNER-REPORT-SCHEMA.md) (per-table
column detail, derivations, measures).

Status: **DESIGN — no implementation started.** Grounded in:

- the connector's shipped `Envelopes` and `Recipients` tables (`DocuSignPowerBI.pq`,
  `EnvelopesRowType` / `RecipientsRowType`);
- five admin CSV exports from the NJEDA production account (Nov 2026) used as a data census;
- live Agreements-UI screenshots confirming delivery failures, auto-voids, and stalled
  sequential routing.

---

## 1. Source decision

**Connector-fed** (`DocuSignPowerBI.Contents(Environment, AccountId)`), same as the other two
reports. Rationale (from the CSV/screenshot review):

1. The admin CSV exports cover only a ~3-week window; the account holds 6+ months.
2. Recipient-level state (delivery failure / `AutoResponded`) is live operational data that
   goes stale in a CSV the day it is exported.
3. Auto-void detail is cleaner from the API than from inferring the 19:36 EST void-job
   timestamp fingerprint.

One optional CSV-fed table remains: **Identity Verification events** (`FactIDV`) — the
connector has no IDV endpoint today, and the admin "Application-wide Identity Verification
Report" CSV is the only source. It is modeled as a detachable leaf: the report must load
and render with that table empty.

---

## 2. Model shape

Star-ish schema with **two fact grains** (envelope and envelope-recipient), conformed
dimensions on recipient-person, sender, date, and status.

```mermaid
erDiagram
    DimDate ||--o{ FactEnvelope : "SentDate (active)"
    DimDate ||--o{ FactRecipient : "SentDate (active)"
    DimSender ||--o{ FactEnvelope : "SenderKey"
    DimEnvelopeStatus ||--o{ FactEnvelope : "Status"
    FactEnvelope ||--o{ FactRecipient : "EnvelopeId"
    DimRecipientPerson ||--o{ FactRecipient : "PersonKey (clean email)"
    FactEnvelope ||--o{ FactIDV : "EnvelopeId (optional, CSV-fed)"
    DimRecipientPerson {
        string PersonKey PK "lower-cased trimmed email"
        string DisplayName "modal name for that email"
    }
    FactEnvelope {
        string EnvelopeId PK
        string SenderKey FK
        string Status FK
        datetime SentDateTime
        datetime CompletedDateTime
        boolean IsAutoExpired
        string AttemptGroupKey
    }
    FactRecipient {
        string EnvelopeId FK
        string RecipientId
        string PersonKey FK
        number RoutingOrder
        string RecipientStatus
        boolean HasDeliveryFailure
    }
    FactIDV {
        string EnvelopeId FK
        string RecipientEmail
        datetime EventDateTime
        boolean AuthenticationSuccess
    }
```

## 3. Relationships

| # | From (many) | To (one) | Cardinality | Filter direction | Active | Notes |
|---|---|---|---|---|---|---|
| 1 | `FactRecipient[EnvelopeId]` | `FactEnvelope[EnvelopeId]` | *:1 | Single (FactEnvelope → FactRecipient) | Yes | The backbone. Mirrors `Recipients→Envelopes` in DocuSignReport. |
| 2 | `FactRecipient[PersonKey]` | `DimRecipientPerson[PersonKey]` | *:1 | Single | Yes | Email-keyed, **not** name-keyed — see §4.1. |
| 3 | `FactEnvelope[SenderKey]` | `DimSender[SenderKey]` | *:1 | Single | Yes | Requires connector gap fix (no sender columns today — see SCHEMA §7). |
| 4 | `FactEnvelope[Status]` | `DimEnvelopeStatus[Status]` | *:1 | Single | Yes | 6-row manual dimension; carries sort order + funnel stage. |
| 5 | `FactEnvelope[SentDateKey]` | `DimDate[DateKey]` | *:1 | Single | Yes | Primary date axis = sent date. |
| 6 | `FactEnvelope[CompletedDateKey]` | `DimDate[DateKey]` | *:1 | Single | **No** | Inactive; activated via `USERELATIONSHIP` in "Completed in period" measures. |
| 7 | `FactRecipient[SentDateKey]` | `DimDate[DateKey]` | *:1 | Single | Yes | |
| 8 | `FactRecipient[SignedDateKey]` | `DimDate[DateKey]` | *:1 | Single | **No** | Inactive role-playing date. |
| 9 | `FactIDV[EnvelopeId]` | `FactEnvelope[EnvelopeId]` | *:1 | Single | Yes | Optional table; relationship tolerates unmatched rows (IDV CSV contains envelope IDs outside the envelope window). |

Deliberately **no** relationship from `FactIDV` to `DimRecipientPerson`: IDV rows carry
their own email and the CSV census showed emails there (e.g. one-off external verifiers)
that never appear as envelope recipients. Join at analysis time via measures instead of
forcing referential integrity.

Deliberately **no** bidirectional filters anywhere. Recipient→Envelope cross-filtering
("show envelopes involving person X") is done with a measure filter
(`CALCULATE(COUNTROWS(FactEnvelope), ...)` pattern), matching the existing reports'
single-direction convention.

## 4. Design decisions and rationale

### 4.1 Person identity = cleaned email, never name

CSV census findings that force this: `Kathleen E Costello` vs `Kathleen E. Costello` (same
person, two name spellings), `Peter Hansen` vs `Peter A. Hansen`, `Kathleen Smith` under
two different emails (two distinct person rows — correct), four display names behind
`hr@njeda.gov`, and `Andiappan Bala Bala` with typo email `abala@dephinedx.com`.

Rule: `PersonKey = Text.Lower(Text.Trim(RecipientEmail))`. `DisplayName` = the most
frequent name for that key. The typo'd `dephinedx.com` row intentionally stays a separate
person — it *is* a different (broken) mailbox, and surfacing it is a feature (bounce page).

### 4.2 Keep per-routing-order rows distinct within an envelope

The same person can be two sequential recipients of one envelope (live example:
`Completion Certificate - AAPWR-0014548`, Henry Price at routing 1 *and* routing 2).
Therefore the `FactRecipient` grain is **(EnvelopeId, RecipientId)** — never dedupe by
email inside an envelope. Email dedupe happens only in `DimRecipientPerson`.

### 4.3 Two void causes, one status

Void timestamps cluster at 19:36:2x–19:36:3x EST across many days (CSV census + UI
screenshots) — an automated expiration job, not humans. `FactEnvelope[IsAutoExpired]`
splits `Voided` into **expired** (signer-engagement problem) vs **manually voided**
(process correction). Derivation rules in SCHEMA §4; upgrade path is the API's
`voidedReason` (connector gap, SCHEMA §7).

### 4.4 Attempts vs logical requests

Staff re-send the same document after declines/bounces (census: `NJZIP3GR PROD-00323778`
sent 3×; `Not Tracking Letter - AAPWR-0014880` sent twice, one minute apart).
`FactEnvelope[AttemptGroupKey]` (normalized subject + first-routing external recipient)
clusters these so the report can show both **attempt-level** and **request-level**
completion rates, and a "possible duplicate sends" ops list.

### 4.5 Delivery failure lives at recipient grain only

The UI shows "Delivery failure" per recipient while the envelope still reads in-progress;
in data this is `RecipientStatus = "autoresponded"`. Hence `HasDeliveryFailure` is a
`FactRecipient` column, and the envelope-level rollup is a measure, not a column.

### 4.6 What this model does *not* reuse from DocuSignReport

DocuSignReport's 8-table model is a flat hub (all tables → Envelopes) with no person
dimension, no date dimension, and no derived flags — fine for an inventory-style report,
insufficient for routing analytics. This model is a separate `.pbip` (same decision as
AgreementsReport: different audience, independent refresh), but reuses: the Eda theme, the
`COALESCE(..., 0)` measure convention, the PBIR pitfalls checklist, and the
`package-distribution.ps1` pipeline.

## 5. Report pages the model must serve

| Page | Primary tables | Key model features exercised |
|---|---|---|
| 1. Overview | FactEnvelope, DimDate, DimEnvelopeStatus | Status funnel, completion rate (attempt & request level), median cycle time, trend by sent week |
| 2. Routing / Bottlenecks | FactRecipient | Avg/median time per routing step, stalled-envelope aging list, step-level decomposition of cycle time |
| 3. Recipients | FactRecipient, DimRecipientPerson | Slowest signers, decliners (+`DeclineReason`), bounce list (`HasDeliveryFailure`) with "fix via Correct button" guidance |
| 4. Senders | FactEnvelope, DimSender | Volume, cycle time, void/decline mix by sender |
| 5. Identity Verification (optional) | FactIDV | IDV volume, success rate, repeat-verification attempts; page renders empty-state when table not loaded |

## 6. Open decisions (need owner sign-off before build)

1. **Completion-rate denominator**: exclude `Voided` entirely, or count auto-expired voids
   as failures? Recommendation: exclude manual voids, count auto-expired as *not completed*
   (they represent signer non-engagement). Both variants are cheap measures.
2. **Connector extension** (SenderName/SenderEmail, VoidedReason/ExpireDateTime on
   Envelopes) — additive columns, same pattern as the F04 Recipients extension. Without it,
   `DimSender` and a reliable `IsAutoExpired` degrade (SCHEMA §7).
3. **IDV page**: ship in v1 as CSV-fed, or defer until an API source exists?
