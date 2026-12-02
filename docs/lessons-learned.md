# Lessons Learned

These are practical lessons from taking an n8n workflow from "it works in the editor" to running unattended for a business.

## 1. Check what a node actually outputs

The duplicate-email bug came from one wrong assumption: that the Google Sheets *append or update* step returns the whole row. It returns only the fields it wrote, so the "already emailed?" check never saw the stored timestamp. The fix was trivial (read the row back first). **Finding it needed someone to look at the runtime output instead of trusting the configuration.**

## 2. Invisible characters cause real bugs

A trailing newline in an n8n expression is easy to miss in the editor, but it gets written into your data. Watch for expression boxes that are two lines tall when they should be one.

## 3. Don't run unattended automations on OAuth "Testing" apps

A Google Cloud OAuth app in *Testing* status issues refresh tokens that expire after **7 days**. The workflow then stops silently, every week. For unattended work, use credentials that don't expire: a **service account** for Google Sheets and an **App Password** for SMTP.

## 4. A "successful" execution isn't the same as a working system

n8n error workflows fire when an execution **fails**. They don't fire when:
- the scraper finds 0 results because the site changed;
- a scheduled run never starts because the host was asleep;
- the alert channel itself (SMTP) is down.

Monitoring has to cover those separately.

## 5. Retry steps that are safe to repeat, not ones with side effects

Retrying a Sheets read or an upsert is safe. Retrying an **email** isn't: if the email was sent but the confirmation was lost, the retry sends a duplicate. Decide per node.

## 6. Timeouts beat waiting

One hung HTTP request held up a run for over 7 minutes before failing. A 30 s timeout with retries fails fast and tries again.

## 7. Test with fictional data, and stop before the side effect

Pinning fictional `example.com` tenders mid-workflow allowed every branch to be tested without the live scraper or real tenders. Running only as far as the IF node proved the duplicate logic without sending a single email. Two practical tips: **save pinned data before executing** (an unsaved edit silently runs the old data or the full scraper), and **unpin when you're done**.

## 8. A laptop is a fragile production server

Docker's `unless-stopped` restart policy and "start at sign-in" handle reboots. They can't handle sleep, power cuts or a machine sitting at the login screen. A run that fires at an odd minute (for example 01:25 instead of 00:00) is a sign the host was asleep. For anything business-critical, plan for a UPS or a small VPS.

## 9. Audit read-only, change one thing at a time, keep every baseline

Read-only export comparisons (equality-only credential checks, diffs of every node and connection) made it possible to prove that **only the intended settings changed** between versions, and to catch surprises like an export's `active` flag flipping to `true`.

## 10. Sanitise before you publish, in a separate folder

The real exports held the spreadsheet ID, email addresses, credential IDs and instance metadata. The public copies were made in a **separate portfolio folder**, scanned for every sensitive value, and set to `active: false`. The private working folder was never turned into a git repository, so nothing sensitive can be pushed by mistake.

## 11. Pin your versions during a pilot

The n8n Docker image used the `:latest` tag. One accidental `docker pull` during the pilot could have upgraded to a new major version in the middle of testing. Upgrade deliberately, after checking the migration report.
