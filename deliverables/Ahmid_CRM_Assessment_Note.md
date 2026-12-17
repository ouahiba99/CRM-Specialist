# Assessment – CRM Specialist | CAPAGO Alger

**Candidate:** Ahmid · **Role:** Contact Center CRM Specialist · **Date:** 20/12/2025

## Executive Summary (≤ 10 lines)

- **Priority 1:** Reduce appointment no-shows and cancellations through a targeted reminder sequence triggered by `NO_SHOW_RISK_FLAGGED`.
- **Priority 2:** Fix the CRM execution gap — a significant share of `campaign_view` lines stays `PLANNED` even when priority is high.
- **Major risk:** Outbound contacts without reliable consent or beyond contact caps → `contact_policy_breach_flag`, loss of trust and compliance exposure.
- **Action to stop:** Low-priority `COURTESY_CALL` lines aimed at files already `ATTENDED`.
- **Action to launch:** The "No-show prevention J-48h / J-24h" multichannel intervention (WhatsApp → SMS → call).
- **Request to Data / Product / Operations:** A timestamped `consent_status` reference table and a campaign → outcome join key (`campaign_view` ↔ `phone_calls` / `update_request_lines`).

## A. Business Diagnosis

### A1. Three most important business findings

**Finding 1 — No-shows and cancellations are the main leakage point in the customer journey.**

**Confidence:** Medium-high.

**Tables / fields:** `appointments.appointment_status`, `no_show_flag`, `rescheduled_flag`, `reschedule_count`, `service_primary`, `days_from_booking_to_appointment`.

**Observation:** `NO_SHOW` and `CANCELLED` statuses appear across several service types (`STANDARD`, `DIAMOND`, `FRANCE_VISA_SUPPORT`). {FACT} The field `days_from_booking_to_appointment` lets us test the hypothesis that long waits correlate with absences. {HYP}

**Methodological caveat:** The pack is synthetic; the absence of center-level capacity data and seasonality prevents any causal inference. The exact rate must be recomputed on the full table (script in appendix).

**Finding 2 — CRM execution is partially blocked: high-priority lines remain PLANNED.**

**Confidence:** High (directly observable).

**Tables / fields:** `campaign_view.execution_status`, `campaign_name`, `priority_score`, `trigger_name`, `planned_channel`.

**Observation:** `PLANNED` and `EXECUTED` coexist across several campaigns (`COURTESY_CALL`, `PAYMENT_J3`, `DOCUMENT_FEEDBACK`). {FACT} Some high `priority_score` lines (≈ 96–100) remain `PLANNED` while low-score `COURTESY_CALL` lines (≈ 33–42) are `EXECUTED`. {FACT} → execution capacity is not aligned with the priority scoring.

**Methodological caveat:** `campaign_view` is a view, not a transactional log. The lack of a `suppression_reason` field makes it impossible to distinguish an intentional suppression (consent, cap) from a simple execution delay.

**Finding 3 — Data-quality flags in erp_events reveal upstream integrity issues.**

**Confidence:** High (the flags exist explicitly).

**Tables / fields:** `erp_events.record_quality_flag`, `event_name`, `event_source`.

**Observation:** Presence of `DUPLICATE_RISK`, `MISSING_LANG`, `BATCH_ONLY`; e.g. `PAYMENT_CONFIRMED` from ERP5 is flagged `BATCH_ONLY`, some events are `MISSING_LANG`. {FACT}

**Methodological caveat:** Real prevalence is specific to the synthetic dataset; the point is mainly to demonstrate the need for a data-quality dashboard before trusting journey metrics.

### A2. Greatest CRM opportunity over the next 90 days (quantified)

**Opportunity:** no-show prevention on at-risk appointments.

**Calculation logic:** Gain = (Number of eligible appointments) × (Reduction in no-show rate) × (Average value per attended appointment). {HYP}

**Order of magnitude:** if no-shows/cancellations affect ≈ 15–20% of appointments {ASSUMP, to be confirmed by the script}, a 5-point reduction through a targeted reminder sequence would recover ≈ 50 appointments per 1,000, i.e. a direct gain proportional to the service's average ticket.

**Tables / fields:** `appointments.appointment_status`, `no_show_flag`, `campaign_view.trigger_name` (`NO_SHOW_RISK_FLAGGED` already exists), `phone_calls.call_outcome`, `update_request_lines.payment_status`.

**Rationale:** The lever is already identified in the pack (trigger + campaign name `NO_SHOW_RISK`), but its execution is incomplete (Finding 2) → an "off-the-shelf" opportunity: low effort, fast impact.

### A3. Two metrics / interpretations to handle with the greatest caution

**`liveagent_tickets.csat_score`**

- **Why:** Scores are missing on unresolved / reopened tickets; small sample sizes per topic / channel; cross-language comparison is biased by case complexity.
- **Robust interpretation:** Compute CSAT only on resolved tickets, segment by topic and channel, report median + count (n) rather than a mean alone.

**`phone_calls.sentiment_score`**

- **Why:** Single scalar, likely model-generated; also present on calls with `contact_policy_breach_flag = 1`, where the negative tone reflects the agent, not customer intent.
- **Robust interpretation:** Systematically cross `sentiment_score` with `call_outcome`, `contact_policy_breach_flag`, and `offer_accepted_flag`; never steer an agent on sentiment alone.

### A4. Issue that is a journey / product / operations issue rather than purely CRM

**Issue:** appointment scheduling friction (booking-to-appointment delays and rescheduling).

**Tables / fields:** `appointments.days_from_booking_to_appointment`, `rescheduled_flag`, `reschedule_count`.

**Why it is not purely CRM:** Delays and rescheduling are driven by center capacity, demand per visa type, and slot allocation rules → Product / Operations levers.

**What CRM can usefully contribute:** Targeted reminders, pre-appointment checklist, one-click reschedule link, early no-show risk detection.

**What should be handled elsewhere:** Capacity planning, slot allocation, service design and SLAs.

## B. Segmentation and Prioritization

### B1. Two priority segments

**Segment 1 — "At-risk appointments"**

- **Criteria:** `appointments.appointment_status = SCHEDULED` AND (`no_show_flag = 1` OR `rescheduled_flag = 1`) AND appointment ≤ 7 days AND active opt-in.
- **Size / opportunity:** Medium; directly tied to revenue leakage.
- **Reachability:** High (`travel_projects.optin_sms`, `optin_whatsapp`, `optin_email`).
- **Friction:** Low-medium (a reminder does not require a new action).
- **Implementation effort:** Low (trigger `NO_SHOW_RISK_FLAGGED` already exists).
- **Probability of impact:** Medium-high.

**Segment 2 — "Expiring payment window"**

- **Criteria:** `update_request_lines.payment_status = EXPIRED` OR `travel_projects.payment_window_deadline_ts ≤ 3 days` AND `payment_status ≠ CONFIRMED`.
- **Size / opportunity:** Medium; direct revenue recovery.
- **Reachability:** Medium-high (existing `PAYMENT_J3` campaign).
- **Friction:** Medium (a payment action is required).
- **Effort:** Low.
- **Probability of impact:** Medium.

### B2. Action to stop, significantly reduce, or put on hold

Stop or significantly reduce low-priority `COURTESY_CALL` lines aimed at files already `ATTENDED`.

**Evidence:** `campaign_view` shows `COURTESY_CALL` lines at `priority_score` ≈ 33–42 in `EXECUTED`, while priority `PAYMENT_J3` lines remain `PLANNED`. {FACT}

**Why:** Reallocating execution capacity to no-show prevention and payment reminders increases ROI and reduces customer fatigue.

### B3. When agent, language, or channel should influence activation

- **Language:** If `travel_projects.language_preferred ≠ agents.language_profile`, route to an agent in the correct language. `liveagent_tickets.language_used` shows Arabic, French, and English are active → plan AR (including Algerian dialect for voice) / FR / EN routing.
- **Agent continuity:** If `phone_calls.same_agent_as_previous_flag = 1` or `dedicated_agent_match_flag = 1`, keep the dedicated agent to avoid re-explaining the case.
- **Service skill:** Route by `service_primary` (`FRANCE_VISA_SUPPORT`, `DIAMOND`, `STANDARD`) to the right team at the Algiers center.
- **Channel:** Only use channels allowed by opt-ins; in the Algerian context, prioritize WhatsApp Business > SMS > call > email {HYP, to be validated against observed delivery/open rates}.

## C. CRM Intervention Design

### C1. Detailed intervention — Segment 1 "At-risk appointments"

| Component | Specification |
|---|---|
| Eligibility | `appointment_status = SCHEDULED` AND (`no_show_flag = 1` OR `rescheduled_flag = 1`) AND appointment ≤ 7 days AND (`optin_whatsapp = 1` OR `optin_sms = 1` OR `optin_email = 1`). |
| Trigger event | `NO_SHOW_RISK_FLAGGED` (already present in `campaign_view.trigger_name`). |
| Timing | J-48h then J-24h before the appointment; send window 9:00–18:00 Algiers time, excluding Friday afternoon and public holidays. |
| Primary channel | WhatsApp Business (minimal friction, very high read rates in Algeria). |
| Backup channel | SMS if not delivered / not read within 12h; outbound call if still unanswered at J-24h (1 attempt max). |
| Exclusion criteria | `appointment_status ∈ {CANCELLED, ATTENDED}`; `payment_status = EXPIRED` (handled by Segment 2); no opt-in; `contact_policy_breach_flag = 1` in the last 7 days; contact cap reached. |
| Content logic | "Your CAPAGO appointment on [date/time] at [center] is confirmed. Reply 1 to confirm, 2 to reschedule." + document checklist link if `document_status = UPLOADED_NOT_SUBMITTED`. |
| Frequency / cap | Max 2 messages per appointment; max 1 voice attempt; respect `contact_cap_window_7d`; no more than 2 contacts / 7 days across all campaigns. |
| Success metrics | Primary: no-show rate reduction. Secondary: confirmation rate, reschedule rate, `offer_accepted_flag`, breach rate = 0. |

### C2. Why this approach is better than simply increasing message volume

Increasing volume without targeting would mean contacting files already ATTENDED, without opt-in, or beyond the cap → rising `contact_policy_breach_flag`, customer fatigue, and compliance risk. The proposed intervention is event-triggered, consent-gated, capped, and focused on the sub-segment with the highest marginal impact: it maximizes gain per contact and protects the customer relationship.

### C3. Pre-deployment checks

- **Targeting:** Verify `no_show_flag` / `rescheduled_flag` are populated and not defaulted; check the NULL rate.
- **Routing:** Agent availability by language and by center (`agents.language_profile`, `service_primary`).
- **Contact pressure:** Effective enforcement of `contact_cap_window_7d` and `contact_policy_breach_flag` history.
- **Suppression:** Strict exclusion of non-opt-ins (`optin_*` = 0).
- **Execution audit:** Reconcile `campaign_view.execution_status` against `phone_calls.call_outcome` to detect orphaned `PLANNED` lines.

## D. Data, Systems, and Measurement

### D1. Three most important limitations of the current data setup

1. **No reliable consent reference.**  
   `travel_projects.optin_*` are binary, with no timestamp and no scope (marketing vs service). Impact: cannot prove consent per channel → compliance exposure and `contact_policy_breach_flag` risk.

2. **No campaign → outcome join.**  
   `campaign_view.execution_status` has no key to `phone_calls.call_id` / `liveagent_tickets.ticket_id`; `update_request_lines.attribution_campaign_name` is partial. Impact: cannot attribute revenue or resolution to a specific campaign.

3. **Quality flags are not operationally actionable.**  
   `erp_events.record_quality_flag` (`DUPLICATE_RISK`, `MISSING_LANG`, `BATCH_ONLY`) exists but has no owner, threshold, or remediation workflow. Impact: journey metrics are biased by duplicates and incomplete events.

### D2. Minimum data / systems improvement to implement first

**Business requirement:** A single, auditable `consent_status` reference table (channel, scope, timestamp, source).

**Fields / events:** `travel_project_uid`, channel (`WHATSAPP / SMS / EMAIL / VOICE`), scope (`marketing / service`), `consent_flag`, `consent_ts`, `source_system`.

**Team dependencies:** Data Engineering (source integration), Legal/Compliance (scope rules), CRM Ops (enforcement and control).

**Expected benefits:** Removes manual opt-in checks, reduces breaches, enables compliant activation at scale, provides a reliable measurement base.

### D3. Measuring incremental impact without an industrialized holdout

- **Pre/post with matched cohorts:** Compare the no-show rate of triggered files vs. a matched control group (same center, same `service_primary`, same lead time) drawn from eligible but uncontacted files (cap reached, delayed timing).
- **Difference-in-differences:** Adjust with prior-period no-show rates to neutralize seasonality.
- **"Quasi-natural" holdout:** Use files that hit `contact_cap_window_7d` as a quasi-control group.
- **Guardrail metrics:** Monitor `contact_policy_breach_flag` and `csat_score` to detect any unintended negative effect.

## E. Executive Summary (final restatement)

The synthetic pack highlights two immediate CRM levers: no-show prevention and campaign execution discipline. The main risk is contacting customers without reliable consent or beyond contact caps. We should stop executing low-priority `COURTESY_CALL` lines and launch the `NO_SHOW_RISK_FLAGGED` intervention at J-48h / J-24h. The single request to Data / Product / Operations is a timestamped `consent_status` reference table and a campaign → outcome join key: without these two elements, reliable measurement and compliant activation at scale are not possible.
