# Calculation Appendix — filters, groupings, joins, definitions

## 1. Definitions and filtering rules

| Metric | Definition | Filters / rules |
|---|---|---|
| No-show rate | COUNT(`no_show_flag=1`) / COUNT(appointments) | All appointments; segment by `service_primary`, `days_from_booking_to_appointment`. |
| Campaign execution rate | COUNT(`execution_status='EXECUTED'`) / COUNT(*) | By `campaign_name` and `priority_score` band (0–40 / 40–70 / 70–100). |
| Breach rate | AVG(`contact_policy_breach_flag`) | On `phone_calls`; denominator = outbound calls only. |
| Confirmation rate | COUNT(`offer_accepted_flag=1`) / COUNT(offers) | On `update_request_lines` / `phone_calls`. |
| Robust CSAT | Median of `csat_score` + n | Only `ticket_status='resolved'`; by topic and channel. |

## 2. Joins used

- `appointments` ↔ `travel_projects` on `travel_project_uid` (1-n).
- `campaign_view` ↔ `travel_projects` on `travel_project_uid`.
- `phone_calls` ↔ `campaign_view`: join key to be created (key missing → limitation D1.2).
- `update_request_lines` ↔ `travel_projects` on `travel_project_uid`.

## 3. Reproducible script (Python / pandas)

```python
import pandas as pd

# --- Load ---
appointments  = pd.read_csv("appointments.csv")
campaign      = pd.read_csv("campaign_view.csv")
calls         = pd.read_csv("phone_calls.csv")
projects      = pd.read_csv("travel_projects.csv")
tickets       = pd.read_csv("liveagent_tickets.csv")
update_req    = pd.read_csv("update_request_lines.csv")
erp_events    = pd.read_csv("erp_events.csv")

# --- A1: appointment status distribution ---
print(appointments["appointment_status"].value_counts(dropna=False))

# Global and per-service no-show rate
print("Global no-show rate:", appointments["no_show_flag"].mean())
print(appointments.groupby("service_primary")["no_show_flag"].mean())

# Delay / no-show correlation
print(appointments.groupby(
    pd.cut(appointments["days_from_booking_to_appointment"], bins=[0,3,7,15,30,999])
)["no_show_flag"].mean())

# --- A1 / Finding 2: execution by priority band ---
campaign["priority_band"] = pd.cut(campaign["priority_score"], bins=[0,40,70,100])
print(pd.crosstab(campaign["priority_band"], campaign["execution_status"]))
print(pd.crosstab(campaign["campaign_name"], campaign["execution_status"]))

# --- B2: low-priority COURTESY_CALL executed ---
low = campaign[(campaign["campaign_name"]=="COURTESY_CALL") &
               (campaign["priority_score"]<50)]
print(low["execution_status"].value_counts())

# --- A2: size of the "at-risk appointment" segment ---
risk = appointments[
    (appointments["appointment_status"]=="SCHEDULED") &
    ((appointments["no_show_flag"]==1) | (appointments["rescheduled_flag"]==1))
]
print("At-risk segment size:", len(risk))
print("With active opt-in:", len(risk.merge(
    projects[projects[["optin_sms","optin_whatsapp","optin_email"]].any(axis=1)],
    on="travel_project_uid", how="inner")))

# --- D1: breach rate ---
print("Breach rate:", calls["contact_policy_breach_flag"].mean())
print("Breach by channel:", calls.groupby("channel")["contact_policy_breach_flag"].mean())

# --- A3: robust CSAT (resolved tickets only) ---
resolved = tickets[tickets["ticket_status"]=="resolved"]
print(resolved.groupby(["topic","channel"])["csat_score"].agg(["median","count"]))

# --- Finding 3: ERP quality flags ---
print(erp_events["record_quality_flag"].value_counts(dropna=False))
print(pd.crosstab(erp_events["event_name"], erp_events["record_quality_flag"]))
```

## 4. Explicit assumptions

- {ASSUMP} The quoted rates (≈ 15–20% no-show; ≈ 5-point reduction) are sample-based orders of magnitude, to be replaced by the exact values from the script.
- {ASSUMP} Average value per attended appointment is assumed positive and constant per service; to be validated with `update_request_lines`.
- {HYP} The channel hierarchy (WhatsApp > SMS > call > email) is specific to the Algerian context and must be confirmed by the observed delivery/read rates.
