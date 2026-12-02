# ESGN Tender Intelligence — Test Record

| | |
|---|---|
| **Version under test** | v1.0.1 ([`workflows/esgn-tender-intelligence.json`](../workflows/esgn-tender-intelligence.json)), live from execution #130 |
| **Error workflow** | [`workflows/esgn-error-alerts.json`](../workflows/esgn-error-alerts.json) |
| **Statuses** | Passed · Failed · Blocked · Not tested · Retest required |
| **Test data** | Controlled tests used fictional `example.com` URLs only. All test rows were deleted from the sheet on 25 Nov 2026. Rows A12, A13 and the C and D production results come from real scheduled runs. |

## Summary

**Passed: 24 · Failed: 1 · Blocked: 0 · Not tested: 3 · Retest required: 2 · Total: 30**

A test is marked *Passed* only if it was observed at runtime, never because its configuration looked correct.

## A. Routing and notifications

| ID | Test | Status | Date | Evidence |
|---|---|---|---|---|
| A1 | GO item routed by Switch | Passed | 12 Nov 2026 | 1 item on the GO output |
| A2 | GO first-time email sent (SMTP) | Passed | 25 Nov 2026 | SMTP 250 OK; email received |
| A3 | GO timestamp written to sheet with no trailing newline | Passed | 25 Nov 2026 | Clean ISO value in *GO Email Sent At* |
| A4 | GO repeat run suppressed | Passed | 23 & 25 Nov 2026 | IF routed to False; no email |
| A5 | VERIFY first-time email sent (SMTP) | Passed | 25 Nov 2026 | SMTP 250 OK; email in Inbox |
| A6 | VERIFY timestamp written with no trailing newline | Passed | 25 Nov 2026 | Clean ISO value in *VERIFY Email Sent At* |
| A7 | VERIFY repeat run suppressed | Passed | 23 & 25 Nov 2026 | IF routed to False; no email |
| A8 | PARTNER row written, no email | Passed | 25 Nov 2026 | Sheet append, 1 item |
| A9 | NO-GO row written, no email | Passed | 25 Nov 2026 | Sheet append, 1 item |
| A10 | Unrecognised classification → fallback → VERIFY | Not tested | — | Configuration verified in the export audit only |
| A11 | GO email lands in Inbox | Passed | 26 Nov 2026 | Mail filter changed so it no longer skips the Inbox; label kept |
| A12 | Duplicate suppression on real data | Passed | 27 Nov 2026 | Execution #115: a real, already-alerted VERIFY tender (Imo State University) routed to False; no repeat email |
| A13 | Live end-to-end run on real data | Passed | 25 Nov 2026 | 10 scraped → 2 within deadline → 1 VERIFY email and 1 PARTNER row, all correct |

## B. Google Sheets integrity

| ID | Test | Status | Date | Evidence |
|---|---|---|---|---|
| B1 | Append does not blank existing timestamps | Passed | 24 Nov 2026 | Timestamp kept after a re-append of the same URL |
| B2 | Get row(s) filter returns exactly one row by URL | Passed | 23–25 Nov 2026 | 1 item returned on each run |
| B3 | Service-account read and write (no OAuth expiry) | Passed | 24–25 Nov 2026 | Connection test plus live read and write |
| B4 | Sheets write survives a transient network drop | Retest required | 28 Nov 2026 | 18:00 run failed with `ECONNRESET` on an append node (no retry at the time); retry added in v1.0.1 |

## C. Reliability and failure handling

| ID | Test | Status | Date | Evidence |
|---|---|---|---|---|
| C1 | Error workflow sends an alert (sample data) | Passed | 25 Nov 2026 | SMTP 250 OK |
| C2 | Error workflow fires on a real production failure | Passed | 28 Nov 2026 | Real failures at 12:00 (tender-page request "aborted") and 18:00 (Sheets `ECONNRESET`) both sent alert emails |
| C3 | AI Agent retries on a Gemini outage | Not tested | — | An outage (HTTP 503) was observed on 25 Nov, before retry was configured; retry now set to 3 tries, 5 s apart |
| C4 | Update-row retries on a Sheets failure (Finding D) | Not tested | — | Configuration only (3 tries, 5 s apart) |
| C5 | HTTP request retry under site failure | Retest required | 28 Nov 2026 | A hung request outlasted 2 tries (7 min 23 s run); v1.0.1 adds a 30 s timeout and 3 tries |
| C6 | Per-tender failure isolation | **Failed** | 28 Nov 2026 | One aborted tender page stopped the run for all 10 tenders. Accepted V1 limitation, deferred to V2; the next run recovered them |

## D. Deployment and audit

| ID | Test | Status | Date | Evidence |
|---|---|---|---|---|
| D1 | Export audit (12 checks) | Passed | 25 Nov 2026 | 12/12 PASS |
| D2 | No pinned data or secrets in exports | Passed | 25 Nov 2026 | pinData empty; secret scan clean |
| D3 | n8n 3.0 migration report | Passed | 25 Nov 2026 | 0 workflow issues; instance issues not applicable |
| D4 | Scheduled production run end to end | Passed | 26 Nov 2026 | Scheduled execution #114 at 18:00:27 succeeded; #115 succeeded |
| D5 | Scheduled runs fire on time while the host is awake | Passed | 29 Nov 2026 | 00:00, 06:00, 12:00 and 18:00 all on time |
| D6 | n8n restarts automatically after a reboot | Passed | 27 Nov 2026 | Docker Desktop starts at sign-in; container restart policy `unless-stopped` |
| D7 | v1.0.1 published, plus comparison audit | Passed | 1 Dec 2026 | 9/9 PASS against v1.0; execution #130 ran on v1.0.1 |

## Known limitations and decisions

- **Finding D:** if an email sends but every retry of the timestamp update fails, a later run may resend it. This is reduced by retries and the error alert, not removed.
- **One unrecoverable failure stops the run** for every tender in that execution (C6).
- **Fallback:** unrecognised classifications are treated as VERIFY (human review) by design.
- **Reclassification:** a tender reclassified between runs (for example VERIFY → GO) may trigger one email of the new type.
- **Host availability:** scheduled runs depend on the host being awake, and missed runs raise no alert. On 27 Nov the 00:00 run fired late (01:25:59) and the 06:00 run was missed. Runs were also missed on 30 Nov (12:00, 18:00) and 1 Dec (06:00, 12:00). D5 was redefined on 29 Nov to measure on-time runs while the host is awake. Missed runs during power cuts are accepted for the pilot, and they support a hosting decision (UPS or VPS) before V2.
- **Version pinning:** the n8n image uses the `:latest` tag, so it must not be pulled or updated during the pilot. This avoids an unplanned major upgrade.
- **Exports:** live exports carry `active: true`. Never import one into the same instance as the live workflow, because that would duplicate runs and emails. The public copies in this repository are set to `active: false`.
- **Cosmetic:** scraped titles include a trailing `| ETENDERS` suffix from the page title.
- **Evidence of the original defect:** the pre-fix version sent duplicate GO emails for one tender on 7, 8, 10 (twice) and 11 Oct 2026.

## Change log

| Version | Date | Change | Evidence |
|---|---|---|---|
| v1.0 | 25 Nov 2026 | Tested baseline; published 26 Nov | Export audit 12/12 PASS |
| v1.0.1 | 30 Nov 2026 | Retry (3 tries, 5 s apart) on 4 append and 2 get-row nodes; HTTP timeout 30 s, max tries 2 → 3 | Triggered by the 28 Nov failures; comparison audit 9/9 PASS |
