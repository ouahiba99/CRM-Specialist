# CRM Specialist Assessment — Question-by-question explanations

**Repository:** `ouahiba99/CRM-Specialist`  
**Data:** synthetic CAPAGO assessment pack  
**Purpose:** explain the reasoning behind every answer in the assessment, show how to interpret the findings, and distinguish observed facts from assumptions and hypotheses.

> **Evidence labels:** **{FACT}** = directly observed in the supplied synthetic files; **{ASSUMP}** = scenario used for planning, not a forecast; **{HYP}** = proposition to validate in a pilot. Counts from different tables are not interchangeable: a campaign row, call, ticket, appointment and travel project are different units.

## Important reconciliation before submission

The earlier short assessment note contains a no-show-first recommendation and illustrative 15–20% no-show / 5-point reduction assumptions. The deeper cross-table audit supports a more defensible immediate priority: **payment completion and document submission**, alongside the product fix for summary-edit friction. The pack has 1,800 appointments/projects, but a raw 51 no-shows among 1,800 rows (2.8%) is not a reliable mature no-show rate: terminal outcomes are only 460 (370 attended, 51 no-show, 39 cancelled), and there is no observation cut-off. Therefore, do not present the 15–20% figure as a measured result. The presentation and explanations below use the cross-table audit figures and label scenario uplifts explicitly.

---

# A. Business diagnosis

## A1. What are the three most important business findings?

### Finding 1 — Document completion friction is a material journey blocker

- **{FACT}** 338 projects are marked `UPLOADED_NOT_SUBMITTED`; another 413 are `NOT_STARTED`.
- **{FACT}** Event data contains 305 checklist-issue events, 204 France-visa form-block events and 105 summary-edit-block events.
- **{FACT}** Among the 338 uploaded-but-not-submitted projects, 227 support tickets are linked to 175 distinct projects, and 269 calls to 195 distinct projects.
- **Interpretation:** customers have started the document journey but are not completing submission. Repeated calls and tickets suggest that the issue is not solved by sending more generic reminders alone.
- **Business implication:** pair guided document follow-up with a Product/UX fix for the summary-edit and form-block issues. CRM can explain the next step; Product must remove the underlying blocker.
- **Why this matters:** a submitted file is a meaningful journey milestone, while contact volume alone is only an activity metric.

### Finding 2 — Support demand and service quality need active management

- **{FACT}** 853 support tickets: 532 met first-response SLA (62.4%); 668 are marked resolved (78.3%); 125 were reopened (14.7%).
- **{FACT}** CSAT is populated on 498 tickets; the mean among scored tickets is 3.56/5. 355 tickets have no CSAT value.
- **Interpretation:** resolution status and first response are not the same outcome. A ticket can be answered within SLA and still remain unresolved or reopen.
- **Business implication:** manage first-response SLA, final resolution, reopen rate and CSAT together, segmented by topic/channel/language. Do not treat the mean CSAT as representative of all 853 tickets because 41.6% are unscored.

### Finding 3 — Campaign execution and contact governance are inconsistent

- **{FACT}** 3,721 campaign rows: 2,106 EXECUTED (56.6%), 1,340 PLANNED (36.0%) and 275 EXPIRED (7.4%).
- **{FACT}** Outbound calls: 384 of 853 were ANSWERED (45.0% connect rate). Across all 1,203 calls, 29 carry a contact-policy-breach flag (2.4%).
- **{FACT}** Screening flags: 253 planned SMS rows, 256 planned WhatsApp rows and 40 planned email rows have no matching project opt-in flag. These are audit exceptions, not proof of legal violations.
- **Interpretation:** high campaign volume is not proof of successful execution or customer impact. Planned rows may be intentionally suppressed; the view has no suppression reason. Consent fields are binary and do not capture purpose, timestamp or evidence.
- **Business implication:** reconcile campaign plans with delivery/call outcomes, make suppression reasons explicit, and enforce channel eligibility before activation.

**Why these three:** they cover the customer journey (document completion), service experience (support) and CRM operating model (activation/governance). Together they explain both customer friction and the ability to intervene safely.

## A2. What is the greatest CRM opportunity over the next 90 days, quantified?

**Recommendation: run two tightly scoped recovery pilots, not a broad campaign.**

1. **Payment completion:** 186 projects have payment status INITIATED. 185 have at least one digital opt-in; 94 have HIGH identity confidence. There are 122 tickets across 90 projects and 149 calls across 108 projects in this segment. The PAYMENT_J3 campaign has 293 rows overall: 175 executed, 97 planned and 21 expired.
2. **Document submission:** 338 projects are UPLOADED_NOT_SUBMITTED. 334 have at least one digital opt-in; 166 have both HIGH identity confidence and at least one opt-in. This segment has 227 tickets across 175 projects and 269 calls across 195 projects.

**Illustrative upside, not forecast:**
- **{ASSUMP}** A +5 percentage-point lift in payment confirmation among 186 initiated-payment projects corresponds to about 9 additional confirmations (186 × 0.05 = 9.3).
- **{ASSUMP}** A +10 percentage-point lift in submission among 338 uploaded-not-submitted projects corresponds to about 34 additional submissions (338 × 0.10 = 33.8).

These are planning scenarios only. The dataset does not establish campaign causality, average margin, or the true eligible population after full consent validation. Measure incremental lift using a holdout before translating it into revenue.

## A3. Which metrics or interpretations require the greatest caution?

1. **CSAT:** 498/853 tickets have a score. Report the scored denominator, median and distribution, and compare like-for-like topics/channels. Missing scores may be non-random.
2. **Campaign effectiveness / ROI:** `campaign_view` is a planning/execution view without a reliable campaign-to-call/ticket/outcome identifier. Executed does not mean delivered, read, acted on or revenue-generating.
3. **Contact/consent flags:** binary opt-ins lack consent timestamp, purpose and source. A planned channel with no opt-in flag is an exception requiring investigation, not definitive proof of an unlawful contact. Contact-cap values are a screening indicator, not automatically a breach.
4. **No-show rate:** 51 no-shows among all 1,800 appointment rows gives 2.8%, but only 460 outcomes are terminal (370 attended, 51 no-show, 39 cancelled). Without a maturity cut-off, do not call 2.8% the final no-show rate.

## A4. Which issue is a journey, product or operations issue rather than purely CRM?

**The summary-edit/form-block and checklist friction is a product/journey issue.** The event file records 105 summary-edit-block events, 204 France-visa form-block events and 305 checklist-issue events. CRM can guide customers and prioritize cases, but it cannot repair a broken form, unclear interface, missing validation or document workflow. Product should investigate reproducibility, affected versions and error logs; Operations should validate the actual checklist and agent guidance; CRM should trigger help only for customers who are eligible and still blocked. Appointment capacity and slot allocation are also Operations/Product levers, not something a reminder campaign can solve.

---

# B. Segmentation and prioritization

## B1. Which two segments should be prioritized?

### Segment 1 — Payment initiated, not confirmed

- **Population:** 186 projects with `payment_status = INITIATED`.
- **Reachability:** 185 have at least one digital opt-in; 94 have HIGH identity confidence. Channel-specific consent still needs validation.
- **Signals:** 122 tickets / 90 projects and 149 calls / 108 projects; PAYMENT_J3 activity is already present.
- **Why priority:** close to a revenue milestone; clear next action; existing campaign trigger reduces implementation effort.
- **Activation rule:** payment is initiated, not confirmed, deadline is approaching, identity confidence is acceptable and the selected channel has valid service-purpose consent. Suppress immediately when payment is confirmed, expired, disputed or customer has opted out.

### Segment 2 — Uploaded, not submitted

- **Population:** 338 projects with `document_status = UPLOADED_NOT_SUBMITTED`.
- **Reachability:** 334 have at least one digital opt-in; 166 have HIGH identity confidence plus an opt-in.
- **Signals:** 227 tickets / 175 projects and 269 calls / 195 projects; checklist, form and summary-edit blockers are present in event data.
- **Why priority:** customer has already invested effort, but is stuck before a key completion milestone.
- **Activation rule:** document uploaded but not submitted, no unresolved product incident that makes the next step impossible, valid channel consent and no contact-cap/suppression rule. Offer checklist guidance or agent assistance; route recurring product errors to Product.

**Prioritization logic:** combine business value, urgency, customer friction, reachability, confidence and execution effort. Do not rank solely by a numeric campaign priority score if eligibility and suppression are not reliable.

## B2. What action should be stopped, reduced or put on hold?

**Reduce generic, low-priority COURTESY_CALL activity and reallocate capacity to eligible payment/document exceptions.** COURTESY_CALL has 1,800 rows (1,034 executed, 647 planned, 119 expired). The campaign is the largest single activity type, but activity volume is not proof of incremental value. A broad courtesy call can consume agent capacity and increase contact fatigue, especially where the customer has already progressed or has an open support case. Keep courtesy calls only where a clear service reason, risk signal or customer request justifies them. Do not automatically stop every courtesy call: first inspect eligibility, customer status and suppression reasons.

## B3. When should agent, language or channel influence activation?

- **Language:** route to an agent whose profile supports the preferred customer language. In the campaign view, 691 of 3,464 rows with known preferred language (19.9%) show a planned-agent language-profile mismatch. Treat as a routing audit flag; confirm staffing and actual assignment before calling it a misroute.
- **Agent continuity:** where same-agent continuity is required and a valid owner exists, retain that owner when available. Of 705 campaign rows with a known owner/dedicated-agent reference, 234 (33.2%) plan a different agent. Again, this is a mismatch to investigate, not proof of customer harm.
- **Channel:** use only a channel with valid, current, purpose-specific consent. A project-level opt-in flag is not enough to establish all compliance conditions.
- **Skill/service:** route visa-specific or complex document issues to trained agents; do not send a payment query to a generic queue if a payment specialist exists.
- **Priority:** contact urgency must not override consent, suppression, contact caps, identity checks or customer preferences.

---

# C. CRM intervention design

## C1. Design a detailed intervention for the priority segments

### Pilot A — Payment completion

1. **Eligibility:** payment initiated and not confirmed; deadline within the agreed reminder window; HIGH identity confidence (or a controlled identity-verification step); valid consent for the selected service channel; below contact cap.
2. **Trigger:** payment initiated / deadline approaching. Use an idempotent event key so the same project is not repeatedly activated.
3. **Sequence:** one clear reminder at the agreed lead time; one follow-up only if still eligible and not delivered/acted on. Use a secure payment link from the approved system, never ask for card details in a message.
4. **Suppression:** confirmed/expired/disputed payment, opt-out, invalid identity, open complaint requiring human handling, contact cap reached, or no valid channel consent.
5. **Primary KPI:** payment-confirmation rate within the defined window. Guardrails: contact-policy breaches, complaints, opt-outs, duplicate sends and payment-support ticket rate.

### Pilot B — Document submission

1. **Eligibility:** `UPLOADED_NOT_SUBMITTED`; no submitted/closed state; valid consent; customer not already in an active agent resolution; contact cap respected.
2. **Trigger:** document uploaded but submission not completed after a defined waiting period, or a relevant checklist/form error.
3. **Sequence:** personalized checklist guidance; direct link to the next required step; offer human assistance when the same blocker recurs. Avoid repeated reminders when the Product issue is unresolved.
4. **Suppression:** submitted, cancelled/closed, invalid identity, opt-out, no valid channel consent, open complaint or contact cap reached.
5. **Primary KPI:** document-submission rate within the agreed window. Guardrails: repeat contacts, unresolved blocker rate, complaint rate and duplicate contact rate.

For both pilots, channel order should be decided from measured delivery and response data, not an unsupported assumption that one channel is always best.

## C2. Why is targeted activation better than simply increasing message volume?

More messages do not fix a broken journey and may contact people who are ineligible, already completed, opted out or at their contact cap. Targeting ties a message to a customer state, a specific next action and a measurable outcome. It also allows suppression, agent routing, language matching and experiment assignment. The objective is not more activity; it is more incremental completions per eligible customer while maintaining customer trust and policy compliance.

## C3. What must be checked before deployment?

- Validate event freshness, duplicates and state transitions; make sure payment/document status is current.
- Validate identity confidence and the customer/project join key.
- Verify channel-specific consent, purpose, timestamp, source and opt-out status.
- Enforce contact caps across all campaigns, not only within one workflow.
- Check language, agent skills, center coverage and owner continuity.
- Reconcile planned → sent/delivered → responded → completed outcomes with stable IDs.
- Test suppression and idempotency (no duplicate activation after replayed events).
- Run a small pilot with holdout and pre-agreed guardrails; provide agent scripts and escalation paths.

---

# D. Data, systems and measurement

## D1. What are the three most important limitations of the current data setup?

1. **Consent evidence is incomplete:** project opt-ins are binary and lack timestamp, purpose, source and channel-level history. This prevents robust eligibility evidence.
2. **Campaign-to-outcome lineage is missing:** campaign rows do not consistently link to call IDs, tickets, message delivery or final project outcomes. This blocks attribution and ROI measurement.
3. **Event/data quality is uneven:** 10,047 ERP events include 4,993 OK, 1,751 BATCH_ONLY, 1,677 DUPLICATE_RISK and 1,626 MISSING_LANG flags; 50.3% are non-OK. Mean latency is 116.6 minutes while median is 5 minutes, indicating a skewed latency distribution. Metrics need quality filters and freshness monitoring.

Additional caution: 269 task-report rows are OPEN with no completion timestamp, but there is no extract-as-of timestamp; do not claim they are overdue today.

## D2. What minimum data/system improvement should be implemented first?

**Build a canonical, auditable CRM eligibility and contact ledger.** It should be keyed by `travel_project_uid` and link source event ID/time/quality, canonical payment/document/appointment state, deadline, identity confidence, preferred language, consent channel/scope/value/timestamp/source, contact history and cap, suppression reason, agent routing, campaign/experiment ID, delivery result and final outcome/writeback.

Why this first: it supports safe activation and closes the measurement gap at the same time. Start with a governed consent record and stable campaign/contact identifiers; then add event quality and state freshness. Owners: Data Engineering (integration/IDs), Legal/Compliance (consent scope and retention), CRM Operations (rules and suppression), Product/Operations (source-state correctness).

## D3. How can incremental impact be measured?

**Preferred design:** project-level randomized 90/10 holdout, stratified by center, language and visa/service type. Assign deterministically using a stable hash of `travel_project_uid`; keep assignment fixed for the pilot. Analyze intention-to-treat (all assigned projects), not only customers who opened or answered.

- **Primary outcome:** payment confirmation or document submission within a pre-defined window, depending on the pilot.
- **Guardrails:** contact-policy breach, opt-out, complaint, repeat support contact, duplicate send and CSAT.
- **Baseline:** capture pre-pilot performance and check balance between treatment and control.
- **If randomization is impossible:** matched cohorts plus pre/post difference-in-differences can be used, but causal confidence is lower and selection bias must be disclosed.
- **Do not use** cap-reached customers as a clean control group without qualification; their contact history and risk may differ systematically.

---

# E. Executive synthesis — how to present the recommendation

The synthetic pack points to two actionable CRM opportunities: convert initiated payments and help customers finish document submission. The second requires a Product fix for recurring summary/form/checklist friction, not simply more reminders. The operating model must improve campaign execution visibility, consent evidence, routing and campaign-to-outcome traceability.

**90-day plan**
- **Days 0–15:** validate consent, identity, event freshness, contact caps and KPI definitions; inspect suppression reasons; pause low-value broad courtesy-call expansion.
- **Days 16–30:** implement canonical eligibility/contact ledger, stable IDs, idempotent triggers and suppression rules; define experiment protocol.
- **Days 31–60:** pilot payment and document interventions separately in one or two centers with a 90/10 holdout.
- **Days 61–90:** compare incremental outcomes and guardrails; fix product blockers; scale only if lift is positive and guardrails remain acceptable.

**Final message:** optimize for completed customer journeys, not contact volume. CRM should activate the right customer, through an eligible channel, at the right moment, with a measurable outcome.
