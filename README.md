# modeltweaking-skills

A small pack of Agent Skills for teams running AI agents with a human in charge.

Each skill follows the open Agent Skills standard: a single folder containing a `SKILL.md` file with YAML frontmatter (`name` & `description`) plus plain, step-by-step instructions the agent follows when invoked.

## How agents find & load skills

Agents load only the name & description of every available skill at session start (~100 tokens each). When a request matches a description, the agent loads the full `SKILL.md` & follows it. Referenced files load only as needed. Humans install or enable skills; agents pick from what is on the shelf. Agents do not search the open web or random repos for skills. The description field drives matching, so it must say what the skill does & when to use it.

Two operational realities follow from that design:

- **The failure mode is silent.** A skill that does not match does not error. The agent just improvises without it, so test that installed skills actually fire on the requests your team sends.
- **Skills are a supply-chain surface.** An installed skill is instructions an agent follows with real permissions, so curate the library the way IT curates approved software: who vetted it, who approved it, what version is live.

## Install

### Claude Code

1. Copy the skill folder you want into `~/.claude/skills/`:

   ```bash
   cp -r skills/saas-audit ~/.claude/skills/
   cp -r skills/human-verification-loop ~/.claude/skills/
   cp -r skills/skill-description-checker ~/.claude/skills/
   ```

2. Restart Claude Code (or start a new session) so the agent reads the new skill names & descriptions at startup.
3. Confirm the skill is loaded by running an example request from the list below. Watch for the agent following the exact steps in `SKILL.md`.

### Other agents supporting the open Agent Skills standard

1. Check your agent's documentation for its local skills directory (for example, a project-level `skills/` directory or a user-level config path).
2. Copy one or more folders from `skills/` into that directory, keeping each folder name identical to the `name` field inside its `SKILL.md` (`saas-audit`, `human-verification-loop`, `skill-description-checker`).
3. Reload or restart the agent session so it indexes the frontmatter metadata.
4. Test with a realistic prompt to confirm the description matches before relying on it in production workflows.

To vet updates before rollout, pin a release commit or copy folders from a reviewed branch rather than pointing production machines at an unreviewed branch tip.

## Skills in this pack

### `saas-audit`

- **What it does:** Audits a team's point-SaaS subscriptions for tools a platform suite (Microsoft 365 or Google Workspace) plus an AI agent can already cover. Outputs an inventory & a decision table with `keep`, `replace`, or `verify-first` verdicts, flagging read-only-safe swaps vs risky ones & requiring a human verification step plus a named owner before cancelling anything. Includes a worked reference to the live SaaS Deprecator tool at https://modeltweaking.com/saas-deprecator.html (8 common apps).
- **When it fires:** Requests to review subscriptions, cut SaaS cost, find redundant tools, consolidate software spend, or evaluate cancelling a named app.
- **Example request:** "Audit our team's point-SaaS tools before Q2 renewals. Here is our list of apps, seats, renewal dates & monthly costs. Tell us which ones Microsoft 365 plus an AI agent can replace."

### `human-verification-loop`

- **What it does:** Inserts a human approval checkpoint before an agent performs consequential actions on a user's behalf, then verifies the result at the destination afterward. Separates what was confirmed from what remains unconfirmed.
- **When it fires:** Any time an agent is about to send, publish, purchase, cancel, delete, or change permissions or records on the user's behalf.
- **Example request:** "Draft the cancellation email to our vendor & prepare the seat-removal change, but walk me through the exact action before you send or alter anything."

### `skill-description-checker`

- **What it does:** Grades a `SKILL.md` description on whether agents will actually match & load it. Checks for clear task naming, explicit trigger conditions & user synonyms; flags vague verbs or missing triggers; scores the description & rewrites it in place with a before/after comparison.
- **When it fires:** Requests to write, edit, review, or debug an Agent Skill, or questions about why an installed skill is not firing.
- **Example request:** "Review this `SKILL.md` description for our onboarding skill. It never triggers when people ask for new-hire setup help."

## Repo structure

```text
modeltweaking-skills/
  README.md
  LICENSE
  skills/
    saas-audit/
      SKILL.md
    human-verification-loop/
      SKILL.md
    skill-description-checker/
      SKILL.md
```

## License

MIT License. See `LICENSE` for details.

---

Built by ModelTweaking — Muse for Enterprise, deployed with a human quarterback.
https://modeltweaking.com
