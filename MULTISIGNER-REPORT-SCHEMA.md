# Multi-Signer Report — Schema Detail

Column-level schema for the tables defined in
[MULTISIGNER-REPORT-MODEL.md](MULTISIGNER-REPORT-MODEL.md). Source-column names refer to
the connector's shipped row types in `DocuSignPowerBI.pq` (`EnvelopesRowType`,
`RecipientsRowType`). "Derived" means computed in the template's Power Query layer (not in
the connector) unless marked otherwise.

Conventions: keys are `text`; all datetimes are as delivered by the connector (API UTC →
`ToDateTime`); every `*DateKey` is a whole-number `yyyymmdd` derived from its datetime for
DimDate joins.

---

## 1. FactEnvelope

Grain: **one row per envelope**. Source: connector `Envelopes` table, filtered to the
report's date window parameter.

| Column | Type | Source / derivation | Notes |
|---|---|---|---|
| EnvelopeId | text, PK | `Envelopes[EnvelopeId]` | |
| AccountId | text | `Envelopes[AccountId]` | Multi-account support, same as existing reports |
| EmailSubject | text | `Envelopes[EmailSubject]` | |
| Status | text, FK | `Envelopes[Status]`, lower-cased then Proper-cased | API emits lowercase (`completed`); normalize once so DimEnvelopeStatus join is exact |
| SenderKey | text, FK | **Connector gap** — see §7; until fixed, constant `"(unknown)"` | |
| CreatedDateTime | datetime | `Envelopes[CreatedDateTime]` | |
| SentDateTime | datetime | `Envelopes[SentDateTime]` | |
| CompletedDateTime | datetime | `Envelopes[CompletedDateTime]` | |
| VoidedDateTime | datetime | `Envelopes[VoidedDateTime]` | |
| LastModifiedDateTime | datetime | `Envelopes[LastModifiedDateTime]` | |
| SentDateKey / CompletedDateKey | number | derived from the datetimes | `null`-safe; CompletedDateKey null while in flight |
| CycleTimeHours | decimal | `CompletedDateTime - SentDateTime` in hours | **Clamp negatives to 0** — census showed self-sign rows completing 1s *before* send |
| IsAutoExpired | boolean | see §4 | Only meaningful when Status = Voided |
| AttemptGroupKey | text | see §5 | Duplicate-send clustering |
| PendingAgeDays | decimal | `now - SentDateTime` when Status in (Sent, Delivered), else null | Drives the stalled-envelope list |

## 2. FactRecipient

Grain: **one row per (EnvelopeId, RecipientId)** — per-routing-order rows for the same
person are kept distinct (MODEL §4.2). Source: connector `Recipients` table (already ships
all needed base columns via the F04 extension).

| Column | Type | Source / derivation | Notes |
|---|---|---|---|
| EnvelopeId | text, FK | `Recipients[EnvelopeId]` | |
| RecipientId | text | `Recipients[RecipientId]` | PK together with EnvelopeId |
| PersonKey | text, FK | `Text.Lower(Text.Trim(RecipientEmail))`; blank email → `"(unknown)"` | Census: blank-name routing-3 placeholder rows exist; keep them (they are future routing steps), bucket under `(unknown)` only if email is also blank |
| RecipientNameRaw | text | `Recipients[RecipientName]` | Kept for drill-through/audit; visuals use DimRecipientPerson[DisplayName] |
| RecipientType | text | `Recipients[RecipientType]` | signer / carbonCopy / certifiedDelivery buckets |
| RecipientRole | text | `Recipients[RecipientRole]` | Template role name when envelope came from a template |
| RoutingOrder | number | `Recipients[RoutingOrder]` | |
| RoutingStepLabel | text | derived: `"Step " & RoutingOrder` capped at `"Step 4+"` | Census shows 1–3 dominant; cap keeps visuals stable |
| RecipientStatus | text | `Recipients[RecipientStatus]`, normalized case | created / sent / delivered / completed / declined / autoresponded |
| SentDateTime / DeliveredDateTime / SignedDateTime / DeclinedDateTime | datetime | pass-through | |
| DeclineReason | text | `Recipients[DeclineReason]` | Recipients page |
| AuthenticationMethod | text | `Recipients[AuthenticationMethod]` | Cross-check against FactIDV |
| CompletionHours | decimal | `Recipients[CompletionHours]`, clamp negatives to 0 | Connector precomputes; clamp is template-side |
| HasDeliveryFailure | boolean | `RecipientStatus = "autoresponded"` | MODEL §4.5; UI "Delivery failure" + Correct button |
| IsExternalParty | boolean | derived: PersonKey domain ∉ internal-domain list | Parameterized list, default `{"njeda.gov","njeda.com","njcsit.gov"}` — separates external signers from internal staff/countersigners in routing analysis |
| SentDateKey / SignedDateKey | number | derived | |

## 3. Dimensions

### DimRecipientPerson — one row per cleaned email

| Column | Type | Derivation |
|---|---|---|
| PersonKey | text, PK | distinct `PersonKey` from FactRecipient |
| DisplayName | text | modal (most frequent) `RecipientNameRaw` for the key |
| EmailDomain | text | text after `@` |
| IsExternalParty | boolean | same rule as fact column |

### DimSender — one row per sender *(blocked on connector gap, §7)*

`SenderKey` (PK, cleaned sender email), `SenderName`, `IsSystemSender` (boolean — census
shows the account-level sender `"New Jersey Economic Development Authority NJEDA"` /
`svccrmflownoreply@njeda.com` behaves differently from human senders and skews averages).

### DimEnvelopeStatus — 6-row manual (enter-data) table

| Status | SortOrder | FunnelStage | IsTerminal |
|---|---|---|---|
| Created | 0 | Pre-send | No |
| Sent | 1 | In flight | No |
| Delivered | 2 | In flight | No |
| Completed | 3 | Done | Yes |
| Declined | 4 | Failed | Yes |
| Voided | 5 | Failed | Yes |

### DimDate — standard DAX calendar

Same construction as AgreementsReport's `Date` table (CALENDAR over the data range ±1y),
with `DateKey (yyyymmdd)`, Year, Month, MonthYear, Week, IsWorkday. One physical table,
role-played via the inactive relationships (MODEL §3 #6/#8).

## 4. Derivation: `IsAutoExpired`

Primary rule (until the connector exposes `voidedReason`): Status = Voided **and**
`VoidedDateTime` local-time-of-day falls in **19:30–19:45 EST**. Census support: 13/13
voided envelopes with a visible void time matched 19:36:2x–19:36:3x across six different
days; manual voids in the window (e.g. the RFP waiver voided 13:14) fall outside it.
Document the rule as heuristic; swap to `voidedReason`/`expireDateTime` when §7 lands.
Time-zone note: the comparison must be done in `America/New_York`, not UTC, or DST will
shift the window.

## 5. Derivation: `AttemptGroupKey`

Goal: cluster re-sends of the same logical request (MODEL §4.4).

```
NormalizedSubject = lower(trim(EmailSubject)) with trailing ".pdf"/".docx" stripped
FirstExternalKey  = PersonKey of the lowest-RoutingOrder recipient with IsExternalParty = true
                    (fallback: lowest-RoutingOrder recipient of any kind)
AttemptGroupKey   = NormalizedSubject & "|" & FirstExternalKey
```

`AttemptNumber` = rank of SentDateTime within the group; `IsLatestAttempt` flag drives
request-level measures. Known limitation: subject edits between re-sends break the
cluster — acceptable, census shows staff re-send with identical subjects.

## 6. Measures catalog (names + logic in words; DAX at build time)

All wrapped in `COALESCE(..., 0)` per repo convention.

| Measure | Logic |
|---|---|
| Envelopes Sent / Completed / Declined / Voided | Row counts by DimEnvelopeStatus filter |
| Completion Rate (Attempts) | Completed ÷ terminal-status envelopes; auto-expired counts in denominator, manual voids excluded (MODEL §6.1 — pending sign-off) |
| Completion Rate (Requests) | Same, over `IsLatestAttempt = TRUE` only |
| Median / Avg Cycle Time (hrs) | Over `CycleTimeHours`, Completed only. Median is the headline (census: 19-day outlier vs 1-minute self-signs) |
| Avg Time per Routing Step | Avg `CompletionHours` by `RoutingStepLabel`, Completed recipients only |
| Step Share of Cycle Time | Step sum of CompletionHours ÷ envelope total — the bottleneck decomposition |
| Stalled Envelopes (>N days) | Count where `PendingAgeDays > N`; N is a what-if parameter, default 5 |
| Waiting-On (person) | For in-flight envelopes: count where this person is the lowest-routing-order non-terminal recipient |
| Delivery Failures | Count of `HasDeliveryFailure` recipients; companion detail list for ops Correct-button fixes |
| Decline Count / Top Decline Reasons | From DeclinedDateTime + DeclineReason |
| Possible Duplicate Sends | AttemptGroups with ≥2 in-flight attempts |
| IDV Success Rate / IDV Events | FactIDV; returns 0 (not error) when table is empty |

## 7. Connector gaps (additive change requests, not template work)

Both follow the F04 precedent (additive columns only; existing reports unaffected):

1. **Envelopes: `SenderName`, `SenderEmail`** — available on the eSignature listing
   (`sender` object / `user_name`,`email` with the right include). Unblocks DimSender.
   Template-side interim: `SenderKey = "(unknown)"`.
2. **Envelopes: `VoidedReason`, `ExpireDateTime`, `ExpireEnabled`** — on the envelope
   resource. Replaces the §4 time-of-day heuristic with ground truth.

Until (1) lands, the Senders report page is deferred — do not build it against the
constant key.

## 8. FactIDV (optional, CSV-fed)

Grain: one row per IDV event. Source: admin export "Application-wide Identity Verification
Report" CSV, refreshed manually.

| Column | Type | Source / notes |
|---|---|---|
| EventDateTime | datetime | `Event Date (Date)` + `(Time)`; strip ` EST`, treat as America/New_York |
| EnvelopeId | text, FK | `Application Transaction ID` |
| RecipientEmail / PersonKey | text | cleaned as in §2 |
| AuthenticationCategory | text | |
| AuthenticationType | text | split on `:` — keep the workflow GUID separately |
| AuthenticationSuccess | boolean | `"True"/"False"` text → boolean |

**CSV ingestion rules (apply to any admin-CSV source, kept here for reuse):** force
`Csv.Document(..., [Encoding = 65001])` — the exports carry a *double* UTF-8 BOM and
mojibake (`OâDea`) when read as Windows-1252; promote headers after stripping the BOM row;
all columns arrive as text and must be typed explicitly; `DD:HH:MM` duration strings (other
admin CSVs) parse as `days*24 + hours + minutes/60` → decimal hours, never as `time`.

## 9. Validation plan (pre-build acceptance checks)

Using the Nov 2026 CSV census as fixtures:

1. Envelope counts by status reconcile to the Envelope Status Report summary
   (98 Completed / 30 Sent / 13 Voided / 4 Declined / 3 Delivered) for the same window.
2. `IsAutoExpired` = true for all 19:36-voided envelopes, false for the 13:14 manual void.
3. Henry Price appears twice in AAPWR-0014548 with distinct RoutingOrders (no collapse).
4. `hr@njeda.gov` resolves to one DimRecipientPerson row with a single DisplayName.
5. Delivery-failure list = exactly the AutoResponded census rows (German Amaya,
   Andiappan Bala Bala).
6. `NJZIP3GR PROD-00323778` forms one AttemptGroup with 3 attempts, latest = Completed.
