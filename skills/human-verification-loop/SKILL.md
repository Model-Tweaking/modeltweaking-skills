---
name: human-verification-loop
description: Insert a human verification checkpoint before an agent performs consequential actions, then verify the result at the destination afterward. Use whenever an agent is about to send, publish, purchase, cancel, delete, overwrite, or change permissions or records on the user's behalf.
---

# Human Verification Loop

Run this loop before any action that leaves the draft stage or changes external state.

## 1. Classify the action

Treat an action as consequential if it involves any of the following:

- Sending messages, emails, invites, or replies to other people.
- Publishing content, code, forms, pages, or posts externally or to a shared workspace.
- Purchasing, booking, renewing, or triggering charges.
- Cancelling subscriptions, contracts, reservations, or accounts.
- Deleting files, records, threads, rows, or users.
- Changing permissions, sharing links, roles, access rules, or production records.

If an action is purely local, read-only, or easily reversible inside a private draft, proceed without blocking. If unsure, treat it as consequential.

## 2. State the exact action, target & content

Before asking for approval or executing, write out:

- **Action:** The exact operation (for example, send email, remove member, delete file, change sharing to public).
- **Target:** The exact recipient, system, URL, account, folder, or record name.
- **Content / Delta:** The full message text, field change, dollar amount, or exact diff being applied.
- **Reversibility:** Whether the action can be undone & within what window (or note that it is irreversible).

Do not summarize vague intent like "updating the settings" or "sending the follow-up." Show the real payload.

## 3. Check against the user's stated intent

Verify every detail against what the user actually asked:

- Does the target match the exact person, vendor, record, or environment named by the user?
- Are amounts, dates, seat counts, links & attachments accurate against primary sources?
- Did scope creep in (extra recipients, broader permissions, unintended deletions, or unrequested edits)?
- If any detail is ambiguous, missing, or conflicts with source records, pause & flag the discrepancy before proceeding.

## 4. Surface a one-line summary & wait on anything irreversible

For consequential or irreversible actions:

1. Present a single-line summary stating action, target, key value & reversibility.
   Example: `Ready to cancel Acme App (12 seats, $480/mo) effective Jan 31 — irreversible after renewal cutoff.`
2. Wait for explicit human approval (`yes`, `approve`, `send it`, or equivalent confirmation in the current turn).
3. Never treat silence, prior turns on unrelated items, or assumed preferences as approval.
4. If the human edits the target or content, rerun Step 2 & Step 3 on the updated version.

## 5. Act & verify at the destination

Immediately after the approved action executes:

- Inspect the actual destination system (sent folder, live page, updated permission list, confirmation screen, order receipt, or record read-back).
- Do not rely on the send call returning "success" alone if a live destination check is available.
- Confirm the timestamp, target & resulting state match what was approved.

## 6. Report confirmed vs unconfirmed

Close with a brief two-part status note:

- **Confirmed:** What was directly observed at the destination (with confirmation number, URL, or observed state).
- **Unconfirmed:** Anything still pending propagation, awaiting third-party receipt, or inaccessible for read-back verification.

State plainly if an action failed or stopped halfway. Never claim completion for unverified steps.

Part of modeltweaking-skills by ModelTweaking (https://modeltweaking.com).
