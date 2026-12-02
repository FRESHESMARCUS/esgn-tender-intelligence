# ESGN Tender Intelligence

An n8n automation that monitors Nigerian public ICT tenders, uses Google Gemini to classify each opportunity, logs the results to Google Sheets and emails the actionable ones, with timestamp-based duplicate protection.

Built for **ESGN Tech Services**, a Nigerian IT reseller (software licensing, IT hardware and cybersecurity). It has run in a production pilot since **26 November 2026**.

> **Status:** v1.0.1, in production pilot. The test suite covers routing, notifications, data integrity, recovery and deployment, with 30 documented tests:
> - **24 passed.**
> - **1 failed:** C6, per-tender failure isolation. This is an accepted V1 limitation, planned for V2.
> - **2 awaiting retest** after the v1.0.1 hardening: B4 and C5.
> - **3 not yet triggered** in production: A10, C3 and C4.
>
> Full details and evidence are in [docs/test-cases.md](docs/test-cases.md).

---

## The problem

ESGN sells software licences and IT equipment to institutions. Relevant tenders appear on [eTenders Nigeria](https://etenders.com.ng/category/ict-and-software/) among many that don't fit, and checking the site by hand is slow, easy to forget, and means good opportunities get missed or found too late.

## Highlights

- Scrapes, filters and classifies tenders every 6 hours, with no manual effort
- GO / VERIFY / PARTNER / NO-GO classification against ESGN's real capabilities
- Timestamp-based duplicate protection, proven on a real tender in production
- No expiring Google sign-ins: a service account for Sheets and an App Password for SMTP
- Retries and timeouts tuned from real production failures (v1.0.1)
- A separate error workflow that emails the owner when an execution fails
- A full audit trail: findings, fixes, a 30-test record and a version change log

## What the workflow does

Every 6 hours it:

1. Scrapes the **ICT and Software** category of eTenders Nigeria.
2. Opens each tender page and extracts the **submission deadline**.
3. Drops tenders whose deadline has passed.
4. Asks **Gemini** to classify each remaining tender against ESGN's capabilities:

   | Classification | Meaning | Email? |
   |---|---|---|
   | **GO** | Strong fit, worth pursuing | Yes |
   | **VERIFY** | Possibly relevant, needs a human check | Yes |
   | **PARTNER** | Needs a specialist partner | No |
   | **NO-GO** | Not relevant | No |

5. Writes every tender to Google Sheets, matching on URL so the same notice doesn't create duplicate rows.
6. Emails GO and VERIFY tenders, skipping any tender already alerted (see *Duplicate protection* below).
7. If a production execution fails, a separate **error workflow** tries to email the owner the failed node and the error message. See *Monitoring* for what this does and doesn't cover.

## Architecture

```mermaid
flowchart LR
    A[Schedule<br/>every 6 h] --> B[Scrape category page]
    B --> C[Extract tender links]
    C --> D[Open each tender page]
    D --> E[Extract deadline]
    E --> F{Deadline<br/>passed?}
    F -- yes --> X[Drop]
    F -- no --> G[Gemini classification<br/>structured output]
    G --> H{Switch}
    H -- GO --> I1[Sheets: append/update by URL]
    H -- VERIFY --> I2[Sheets: append/update by URL]
    H -- PARTNER --> I3[Sheets: append/update]
    H -- NO-GO --> I4[Sheets: append/update]
    H -- unknown --> FB[Treat as VERIFY] --> I2
    I1 --> J1[Read row back] --> K1{Already<br/>emailed?}
    I2 --> J2[Read row back] --> K2{Already<br/>emailed?}
    K1 -- no --> L1[SMTP: GO alert] --> M1[Write GO timestamp]
    K2 -- no --> L2[SMTP: VERIFY alert] --> M2[Write VERIFY timestamp]
    K1 -- yes --> S1[Skip]
    K2 -- yes --> S2[Skip]
```

A separate **Error Alerts** workflow (Error Trigger → SMTP) runs whenever a production execution fails.

**Stack:** n8n 2.42 (self-hosted, Docker) · Google Gemini · Google Sheets (service account) · Gmail SMTP (App Password)

## Duplicate protection

The first version emailed the same tender on every run. Between 7 and 11 October 2026, one tender produced **five identical GO alerts**. The audit traced this to two causes:

- The "already emailed?" check read the output of the append step, and **that output never includes the stored timestamp columns**, so the check always saw "empty".
- Trailing newline characters in some expressions were being written into the sheet.

The fix reads the row back from the sheet before checking, and only sends the email when that row's timestamp is empty. After a successful send, it writes the timestamp.

This is **duplicate protection, not guaranteed exactly-once delivery.** A repeat email is still possible if:
- an email is sent but every retry of the timestamp write fails;
- a tender is reclassified between runs (for example VERIFY → GO), which produces one email of the new type;
- two executions overlap and both read an empty timestamp. The 6-hour schedule makes this unlikely.

## Production evidence

| Date | Evidence |
|---|---|
| 25 Nov 2026 | Full live run on real tenders: 10 scraped, 2 within deadline, 1 VERIFY email and 1 PARTNER row written correctly |
| 26 Nov 2026 | First scheduled production run succeeded (execution #114) |
| 27 Nov 2026 | A real VERIFY tender that had already been alerted was correctly skipped, with no repeat email (execution #115) |
| 28 Nov 2026 | Two real failures caused by network drops each produced an alert email naming the failed node |
| 29 Nov 2026 | All four scheduled runs (00:00, 06:00, 12:00, 18:00) fired on time |
| 30 Nov – 1 Dec 2026 | v1.0.1 published; comparison audit 9/9 PASS; first scheduled run on v1.0.1 succeeded (execution #130) |

## Reliability work

| Problem found | Fix | Evidence |
|---|---|---|
| Google OAuth tokens expired about every 7 days (unverified app in "Testing" mode) | Sheets moved to a **service account**; email moved to **SMTP + App Password** | No expiring Google sign-ins remain |
| Execution failures went unnoticed | **Error workflow** with email alerts | Real failures on 28 Nov both produced alerts |
| A brief network drop (`ECONNRESET`) stopped a run | **v1.0.1:** retries (3 tries, 5 s apart) on all Sheets read and write nodes | Comparison audit 9/9 PASS |
| A hung tender page tied up a run for 7 minutes | **v1.0.1:** 30 s HTTP timeout, 3 tries | Comparison audit 9/9 PASS |
| Unexpected AI classification values had no route | Switch fallback → VERIFY (human review) | Configuration audited |

Email nodes are deliberately **not** retried. If an email was actually sent but its confirmation was lost, a retry would send a duplicate.

## Monitoring

| Situation | Detected? |
|---|---|
| A production execution fails (node error, retries exhausted) | ✅ An alert email is sent by the error workflow |
| The scraper silently returns 0 tenders (for example after the site layout changes) | ❌ The run still counts as successful, so no alert is sent |
| A scheduled run doesn't happen (host asleep, offline or powered off) | ❌ Nothing runs, so nothing alerts |
| SMTP itself fails | ❌ The error alerts use the same SMTP connection |

Closing these gaps (a zero-results check, an external "heartbeat" monitor and a second alert channel) is planned work.

## Known limitations

- **One unrecoverable failure stops the run for all tenders in it** (test C6). The next run recovers them.
- **Deduplication matches on URL only.** The same notice published under a different URL, or on another platform, would be treated as new.
- **The host is a laptop.** Scheduled runs are missed while it sleeps or during power cuts. This is accepted for the pilot. Docker Desktop starts at sign-in and the container restarts automatically, but Windows sign-in, power and connectivity are still dependencies.
- **No automated backup of n8n data yet.** Tested workflow exports are kept, but credentials and execution history are not backed up.
- **AI classification quality hasn't been formally reviewed yet.** That review is scheduled after 1–2 weeks of pilot data.
- **Scraped titles keep a trailing `| ETENDERS` suffix** from the page title. This is cosmetic.

## Repository contents

| Path | What it is |
|---|---|
| `workflows/esgn-tender-intelligence.json` | Main workflow (sanitised n8n export) |
| `workflows/esgn-error-alerts.json` | Error-alert workflow (sanitised) |
| `docs/audit-report.md` | Audit findings, fixes and evidence |
| `docs/test-cases.md` | Full test record (30 tests) |
| `docs/lessons-learned.md` | What this project taught about running n8n in production |

The exports are **sanitised**: Sheet IDs, email addresses, credential references, workflow IDs, webhook IDs and instance metadata are replaced with placeholders or removed, and both workflows are set to inactive. One section of the AI prompt describing ESGN's commercial arrangements has been shortened to generic partner wording.

## Running it yourself

**Prerequisites**
- n8n 2.x (self-hosted or cloud). Built and tested on 2.42.
- A Google Cloud project with the **Google Sheets API** enabled
- A **Google Gemini** API key (Google AI Studio)
- An SMTP mailbox. For Gmail, that means 2-Step Verification plus an **App Password**.

**Steps**
1. **Import** both files from `workflows/` into n8n (*Workflows → Import from file*).
2. **Create credentials:**
   - *Google Service Account API*: create a service account, download its key, and share your spreadsheet with the service account's email as **Editor**.
   - *Google Gemini (PaLM) API*: your API key.
   - *SMTP*: for Gmail, use `smtp.gmail.com`, port 465, SSL on, and the App Password.
3. **Prepare a Google Sheet** with one tab and these columns in row 1:
   `Title · Deadline · Classification · Priority · Opportunity Type · Reason · Recommended Next Step · URL · GO Email Sent At · VERIFY Email Sent At`
4. **Replace the placeholders.** In every Google Sheets node, select your spreadsheet and tab (`YOUR_GOOGLE_SHEET_ID`, `YOUR_SHEET_GID`). In both email nodes and the error workflow, replace `alerts@example.com`. Assign your credentials wherever `REPLACE_WITH_YOUR_CREDENTIAL_ID` appears.
5. Edit the **AI Agent prompt** to describe *your* business's capabilities.
6. Publish the **Error Alerts** workflow, then in the main workflow open *Settings → Error Workflow* and select it. This replaces `YOUR_ERROR_WORKFLOW_ID`.
7. Test with pinned sample data first, then publish the main workflow.
8. **Back up** your n8n data volume, and keep a copy of every tested workflow export.

**Please scrape responsibly.** The workflow fetches one category page and its tender pages every 6 hours. Respect the site's terms of use and don't increase the frequency.

## What's next

A **V2** with multi-source tender discovery, cross-platform deduplication and per-source monitoring is in private development.

## Licence

Released under the [MIT Licence](LICENSE). You're free to use and adapt it, with attribution.

## Author

**Benjamin Marcus** ([@FRESHESMARCUS](https://github.com/FRESHESMARCUS)), AI automation developer. Built, audited and operated with n8n, with Claude Code used for read-only export audits and documentation.
