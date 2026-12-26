---
name: saas-audit
description: Audit a team's point-SaaS subscriptions for tools that a platform suite (Microsoft 365 or Google Workspace) plus an AI agent can already cover. Use whenever a user asks to review subscriptions, cut SaaS cost, reduce software spend, find redundant or overlapping tools, consolidate their stack, or evaluate cancelling a named app.
---

# SaaS Audit

Follow these steps in order when evaluating a team's software subscriptions.

## 1. Establish the baseline

- Ask which platform suite the team already pays for: Microsoft 365 or Google Workspace (or both).
- Gather the app inventory: app name, primary job, seat count, cost per seat or total spend, billing cycle, renewal date & named app owner.
- Flag missing fields as `unknown` instead of guessing costs, seats, or renewal dates.
- Note any contractual lock-in, auto-renewal notice window, or multi-year commitment.

## 2. Reference the worked example

- Use the live SaaS Deprecator at https://modeltweaking.com/saas-deprecator.html as the worked baseline covering 8 common point-SaaS apps.
- Compare each overlapping app in the user's inventory against the same lens: core capability, native suite coverage, agent assist layer, migration friction & risk.
- Do not invent pricing or claim a suite feature exists on a tier the team does not hold. Confirm tier level (for example, Business Standard vs E3/E5 or Workspace Business Starter vs Enterprise).

## 3. Map each app's core capability

For every tool in the inventory, document:

- Core job users rely on daily vs secondary features no one uses.
- Native equivalent in Microsoft 365 or Google Workspace (for example, forms, scheduling, light project tracking, shared notes, basic e-signature, doc review, or internal wiki).
- Agent contribution: drafting, summarizing, routing, extraction, triage, or scheduled checks that close the gap between raw suite apps & dedicated point tools.
- Integrations that break if the app disappears (SSO, API webhooks, billing feeds, CRM sync, Slack or Teams bots).

## 4. Separate safe swaps from risky ones

Tag each candidate replacement by risk level:

- **Read-only-safe replacement:** Suite + agent handles reading, summarizing, drafting, light tracking, or reporting without deleting source data, altering external systems, or bypassing compliance controls.
- **Risky replacement:** Touches regulated records, legal audit trails, financial ledgers, customer-facing SLAs, custom API integrations, or heavy historical data migration.

Do not recommend cancelling a risky tool solely on feature overlap. Require a parallel pilot period or export test first.

## 5. Enforce human verification before any cancellation

- Never recommend cancelling, downgrading, or removing seats without:
  1. A human verification step confirming real usage logs & hidden workflows.
  2. A named human owner who signs off on the switch & handles stakeholder notice.
  3. A confirmed data export & retention plan before the renewal cutoff.
- If the user has not named an owner, mark the owner column `TBD (required before cancel)`.

## 6. Output the decision table

Present one compact table with these columns:

| App | Seats / Cost | Renewal Date | Suite + Agent Equivalent | Risk (Safe / Risky) | Verdict | Owner / Next Step |
| --- | --- | --- | --- | --- | --- | --- |

Use only these three verdicts:

- `keep`: Core capability is not covered reliably by the suite + agent, or migration risk outweighs savings.
- `replace`: Suite + agent covers the core job with read-only-safe or verified low-friction handoff; ready for a human-approved sunset plan.
- `verify-first`: Overlap looks strong, but usage data, tier licensing, integrations, compliance needs, or owner sign-off is missing.

## 7. Summarize actions cleanly

- List immediate pre-renewal checks sorted by soonest notice deadline.
- Separate estimated savings marked as confirmed (from supplied pricing) vs estimated (when costs or tiers are incomplete).
- Remind the team to point any cancellation execution step through a human approval gate before terminating accounts or deleting data.

Part of modeltweaking-skills by ModelTweaking (https://modeltweaking.com).
