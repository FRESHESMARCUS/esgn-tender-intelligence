# ESGN Tender Intelligence — Audit Report

**Audit period:** 11 Nov – 1 Dec 2026  
**Result:** every confirmed defect was fixed and verified at runtime. The workflow went into a production pilot on 26 Nov 2026, and v1.0.1 hardening followed on 30 Nov 2026.

## 1. Scope and method

The audit covered the existing n8n workflow, which had grown from a 19-node original to a 23-node modified version. It answered one question: **does it work reliably enough to run unattended for a business?**

The working rules were:

1. **Audit before changing anything.** Exports were compared read-only (Claude Code with PowerShell), and credentials were compared for equality only, never displayed.
2. **Prove behaviour at runtime.** A test passed only when it was observed working, never because its configuration looked right.
3. **Test safely.** Controlled tests used fictional `example.com` tenders pinned to an intermediate node, so the live scraper and real tenders were never touched. Any test that could send an email was first run only as far as the IF check.
4. **Make one approved change at a time,** then re-test it.
5. **Keep baselines.** Every tested version was exported, and the original exports were never overwritten.

## 2. Findings

### A. Trailing newline characters in expressions

**Found:** four expressions ended with a newline (`\n`): the VERIFY IF condition, the URL-matching field in both update-row nodes, and the GO timestamp.  
**Confirmed:** in live data, the stored GO timestamp ended in `\n`.  
**Fix:** each expression was rewritten on a single line.  
**Verified:** new timestamps are clean ISO values (tests A3, A6). The final export scan found no trailing whitespace in any string parameter.

### B. Duplicate-email protection didn't work

**Found:** the IF nodes checked `GO Email Sent At` / `VERIFY Email Sent At` on the output of the append step.  
**Root cause:** the append step's output contains **only the eight fields it writes**, not the stored timestamp columns, so the check always saw "empty" and always sent. The production evidence was five identical GO alerts for one tender between 7 and 11 Oct.  
**Fix:** a *Get row(s)* step reads the row back by URL before each IF. The GO branch already had one, which proved correct once its column filter was repaired. The VERIFY branch had none, so one was added.  
**Verified:** repeat runs are suppressed for GO and VERIFY (A4, A7), the append step doesn't blank existing timestamps (B1), and a **real tender in production was suppressed** (A12, execution #115).

### C. IF false outputs unconnected

**Assessment:** this is by design. A tender that has already been alerted is simply skipped. It's correct only because Finding B is now fixed.

### D. An email can be sent without its timestamp being recorded

**Risk:** if the email sends but the timestamp update fails, a later run can send it again.  
**Mitigation:** the update-row nodes retry 3 times, 5 s apart, and a failure triggers the error alert. Email nodes are deliberately not retried, because a retry after a lost confirmation would itself send a duplicate.  
**Status:** reduced, not eliminated. Documented as a known limitation.

### E. No route for unexpected classifications

**Found:** the Switch matched GO / VERIFY / PARTNER / NO-GO exactly, with no fallback.  
**Fix:** a fallback output treats any unrecognised value as VERIFY, so it gets human review rather than being silently lost.  
**Status:** configuration verified. Not yet triggered at runtime (A10).

## 3. Additional findings during the audit

### S2. Google sign-ins expiring about every 7 days

The Gmail sign-in expired twice during testing, and the Sheets sign-in showed the same symptom. The cause was the Google Cloud OAuth app being in **"Testing"** publishing status, where refresh tokens expire after 7 days. Publishing the app wasn't possible without a verified domain for its homepage and privacy-policy URLs.

**Fix:** remove OAuth from the unattended path entirely:
- **Google Sheets:** a **service account**, with the spreadsheet shared to it as Editor (B3).
- **Email:** **SMTP with a Gmail App Password** (A2, A5).

### R1. Failures went unnoticed

There was no failure alerting. A separate **Error Alerts** workflow (Error Trigger → SMTP) was built, published and linked as the main workflow's error workflow. It was proven on sample data (C1), then on **two real production failures** on 28 Nov (C2).

### F1. Sheets lookup column couldn't be loaded

The lookup column on *Get row(s)* showed "Error fetching options", so the URL filter was not reliably applied. The fix was to set the column by expression (`URL`). It was verified to return exactly one matching row (B2).

### Production incidents, 28 Nov 2026

| Time | Failed step | Cause | Result |
|---|---|---|---|
| 12:00 | Tender-page HTTP request | Request "aborted"; hung for minutes before giving up | Whole run stopped (7 min 23 s); alert sent |
| 18:00 | Sheets append (VERIFY branch) | `ECONNRESET` / socket hang up, a brief network drop | Whole run stopped; alert sent |

Both were transient network faults. Every following run succeeded. They led to **v1.0.1**:
- Retry (3 tries, 5 s apart) on all four append nodes and both get-row nodes
- HTTP requests: 30 s timeout, max tries raised from 2 to 3
- No logic, routing or expression changes

### R2. One failure stops every tender in the run

The 12:00 incident showed it directly: one aborted tender page stopped processing for all 10 tenders (C6, **Failed**). The next run recovered them. Fixing this changes the data flow, so it's deferred to V2 as an accepted limitation.

### Hosting

The workflow runs in Docker on a laptop. Runs fired on time while the host was awake (D5), and n8n restarts automatically after a reboot (D6). But runs were missed while the laptop slept, and **missed runs raise no alert**. The pilot accepts this risk, and the evidence supports a hosting decision (UPS or VPS) before V2.

## 4. Verification audits

| Date | Audit | Result |
|---|---|---|
| 25 Nov 2026 | Tested-baseline export: node inventory, wiring, expressions, credentials (equality only), retry settings, pinned data, error-workflow link, trailing whitespace, secret scan | **12/12 PASS** |
| 1 Dec 2026 | v1.0.1 against v1.0: only the intended retry and timeout settings changed; wiring, credentials and settings identical; email nodes still without retry | **9/9 PASS** |

## 5. Residual risks

| Risk | Status |
|---|---|
| Duplicate email if a timestamp write fails after all retries | Reduced (retries plus alert) |
| One failure stops the whole run | Accepted; V2 |
| Silent failures (0 tenders scraped, missed schedule, SMTP down) produce no alert | Open; planned monitoring work |
| Host availability (sleep, power, connectivity) | Accepted for the pilot; hosting decision pending |
| No automated backup of n8n data | Open |
| AI classification accuracy not yet reviewed against human judgement | Scheduled after 1–2 weeks of pilot data |

Full test evidence: [test-cases.md](test-cases.md).
