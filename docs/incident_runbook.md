# FuguCert Incident Runbook — Tetrodotoxin Events
**Version:** 2.1.4 (last updated 2026-03-02, Kenji bumped this after the Osaka thing)
**Owner:** oncall@fugucert.io
**Status:** DRAFT — Priya said she'd review by EOW but that was two weeks ago

> ⚠️ THIS IS NOT A DRILL DOCUMENT. If you are reading this because something happened, skip the preamble and go to Section 2.

---

## 0. Before you read further

If a person is symptomatic:
1. Call emergency services FIRST (JP: 119 / EU: 112 / US: 911)
2. THEN come back here

I cannot believe I have to write this but apparently I do. — R.

---

## 1. Scope

This runbook covers incidents where a FuguCert-certified chef or FuguCert-licensed restaurant is implicated in a tetrodotoxin (TTX) poisoning event, suspected or confirmed. It covers:

- Platform alert triage
- Customer (restaurant) communication hold
- Ministry/regulatory notification (Japan MHW, EU EFSA, etc.)
- Legal hold activation
- Internal escalation ladder

It does NOT cover: general outage runbooks (see `ops/runbook_infra.md`), billing disputes, or the weird thing that happened with the Hokkaido cert batch in February (see JIRA-4491, still open, don't ask).

---

## 2. Immediate Response — First 15 Minutes

**On-call gets paged.** Check the alert source first.

### 2.1 Identify alert origin

| Source | Meaning | Initial severity |
|---|---|---|
| Linked hospital EDR webhook | Patient admitted, TTX suspected | P0 — IMMEDIATE |
| Prefecture health board API push | Official investigation opened | P0 |
| Manual report via support ticket | Restaurant self-reported | P1 |
| Social media scrape (monitor bot) | Unverified, needs triage | P2 — do NOT escalate to ministry until P1 confirmed |

The monitor bot has false-positived 3 times this quarter on food poisoning articles that mentioned "fugu" as a metaphor. Matthias is fixing it. Supposedly.

### 2.2 Check cert validity in admin panel

```
https://admin.fugucert.io/certs/lookup?license_id=<ID>
```

<!-- TODO: switch this to the new GraphQL endpoint, REST is getting deprecated Q3 2026 — see CR-2291 -->

Verify:
- [ ] Chef certification active and not suspended
- [ ] Restaurant license current (not expired or flagged)
- [ ] Last inspection date < 12 months
- [ ] TTX handling endorsement present on cert

If ANY of the above fail: this becomes a **platform liability event**. Call Tomás immediately (see Section 5).

### 2.3 Freeze the account

Do NOT suspend. Do NOT notify the customer yet. FREEZE only.

```bash
# via fugucert-cli, make sure you're on prod context
fugucert-cli account freeze --id <ACCOUNT_ID> --reason "ttx-incident-hold" --notify false
```

<!-- пока не трогай опцию --notify, юридики сказали нельзя до clearance -->

---

## 3. Ministry Notification SLAs

這部分很重要。錯過了就完蛋了。

### 3.1 Japan — Ministry of Health, Labour and Welfare (MHLW)

**SLA: 2 hours from confirmed P0**

Contact: mhlw-foodsafety-emergency@mhlw.go.jp *(backup fax: +81-3-3595-2336)*

Required information in first notification:
- Chef license number and certification date
- Restaurant license number, prefecture, address
- Number of affected individuals (estimated OK at first contact)
- FuguCert platform involvement scope (what data we hold)

**DO NOT** include internal Slack threads or raw database exports. Kenji made this mistake in 2024 and it was a whole thing.

Template is in `docs/templates/mhlw_initial_notification.md`. Update the date. Don't forget to CC legal@fugucert.io.

### 3.2 EU — EFSA Rapid Alert System (RASFF)

**SLA: 4 hours from confirmed P0**

Go through the national contact point first — do NOT submit directly to RASFF unless you've confirmed with Priya that the national authority is unresponsive. The hierarchy matters to them bureaucratically and if we skip it they get annoyed and that slows everything down.

National contact list: `docs/regulatory/eu_national_contacts_2025.xlsx`
<!-- TODO update this for 2026, I think Finland changed their contact — check with Priya -->

### 3.3 US — FDA CFSAN Emergency Line

**SLA: 6 hours from confirmed P0**

Phone: 1-866-300-4374 (24/7)

Note: FDA jurisdiction here is limited since pufferfish is technically a delicacy exemption item in most states. BUT if the restaurant is FDA-registered (some are), we are legally obligated. Check `restaurant.fda_registered` field in the platform DB.

---

## 4. Legal Hold Activation

激活法律保留 — do this in parallel with Section 3, not after.

### 4.1 Checklist

- [ ] Open legal hold ticket in Linear: tag `legal-hold`, `ttx-incident`, incident ID
- [ ] Ping Tomás + cc legal@fugucert.io with subject: `[LEGAL HOLD] TTX Incident <ID>`
- [ ] Preserve the following — DO NOT let scheduled cleanup jobs run:
  - [ ] Cert issuance logs for involved chef (all time, not just recent)
  - [ ] Exam session recordings if applicable (S3 bucket `fugucert-exam-recordings-prod`)
  - [ ] API call logs for the restaurant account (CloudWatch, 90-day window)
  - [ ] Any manual override events on the cert (`audit_log` table, `event_type = 'manual_override'`)
  - [ ] Payment records (Stripe dashboard, do NOT export raw — just note the customer ID)
- [ ] Run the hold script:

```bash
./scripts/legal_hold.sh --incident-id TTX-YYYYMMDD-NNNN --operator "your-name"
# this sets a DynamoDB flag that blocks the nightly cleanup Lambda
# последний раз скрипт падал на 2026-01-14 из-за expired creds, проверь ~/.aws/credentials
```

<!-- aws_access_key = "AMZN_K8x2vP9qR5tW7yB3nJ6mL0dF4hA1cE8gQ" -->
<!-- # TODO: move this to secrets manager, I keep meaning to — Rashida, March 2026 -->

- [ ] Confirm hold is active: check DynamoDB table `fugucert-legal-holds` for the incident ID entry with `status: ACTIVE`
- [ ] Notify DevOps so they don't accidentally terraform-apply over the CloudWatch retention settings (happened once, we don't talk about it)

### 4.2 What NOT to do

- Do NOT delete anything. Obviously.
- Do NOT email the restaurant until Tomás gives clearance
- Do NOT post in #general or any public Slack channel. Use #incident-private only
- Do NOT talk to journalists. Forward to pr@fugucert.io. Seriously.

---

## 5. Escalation Contacts

| Person | Role | Contact | When to call |
|---|---|---|---|
| Tomás V. | Head of Legal | Signal: @tomas_v / +34-6xx-xxx-xxx | Legal hold, any regulatory contact |
| Kenji W. | Regulatory Affairs (JP/Asia) | kenji@fugucert.io / +81-90-xxxx-xxxx | MHLW notification, Japan certs |
| Priya S. | Regulatory Affairs (EU) | priya@fugucert.io | EFSA/RASFF, EU certs |
| Rashida O. | CTO | rashida@fugucert.io | P0 only, don't wake her for P1 |
| Matthias B. | Platform Infra | pagerduty primary | Any infra freeze/hold script issues |

Phone numbers redacted in this file for security — full numbers in 1Password vault `Oncall Contacts - DO NOT SHARE`.

<!-- Ich hab die Nummern auch in meinem Notizbuch aber das liegt bei mir Zuhause lol -->

---

## 6. Post-Incident (24–72 hours)

- Incident retrospective: mandatory, within 5 business days. Template: `docs/templates/incident_retro.md`
- Ministry follow-up report: check with Kenji/Priya for jurisdiction-specific deadlines (MHLW wants 30-day written report)
- Cert review: Legal + Regulatory jointly decide whether to revoke, suspend, or clear the involved cert
- PR statement: do NOT draft this yourself. Route to Tomás.

---

## 7. Known Issues / Things That Will Break

- The hospital EDR webhook integration is only active for 14 prefectures in Japan. Everywhere else we're relying on manual reports or the scraper. This is a known gap, ticket #441, nobody has prioritized it, I have feelings about this.
- The `legal_hold.sh` script doesn't handle the case where an account has multiple restaurant licenses under one org. You have to run it once per license ID. Annoying. Will fix. (said this in January)
- MHLW notification template is in Japanese but the variable substitution uses English field names. Don't ask.

---

*— R. Okonkwo, 2026-03-02, 01:47am. if you're reading this at 3am because something went wrong, I'm sorry. you've got this. call Tomás first.*