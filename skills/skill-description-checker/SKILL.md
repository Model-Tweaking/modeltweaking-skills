---
name: skill-description-checker
description: Grade a SKILL.md YAML frontmatter description for whether AI agents will reliably match & load it, then rewrite it in place with a before & after comparison. Use whenever a user writes, edits, reviews, tests, or debugs an Agent Skill, or asks why a skill is not firing.
---

# Skill Description Checker

Use this checklist whenever a user creates, edits, audits, or troubleshoots an Agent Skill description.

## 1. Read the frontmatter & folder context

- Check that `SKILL.md` contains YAML frontmatter with exact keys `name` & `description`.
- Verify `name` matches the parent folder name character for character.
- Note that agents load only `name` & `description` at session start (~100 tokens each). If the description fails to match a prompt, the failure is silent: the agent improvises without loading the skill.

## 2. Evaluate matching coverage

Check the description against four criteria:

- **Task clarity:** Does it state the concrete job the skill performs in plain words?
- **Trigger situations:** Does it name the exact moments or requests that should load the skill (typically starting with "Use when..." or "Use whenever...")?
- **User synonyms:** Does it include natural phrasing variations real users type (for example, "cut SaaS cost" alongside "audit subscriptions," or "not firing" alongside "debug a skill")?
- **Scope boundary:** Is it tight enough to avoid false positives on unrelated tasks without choking off valid requests?

## 3. Flag common failure patterns

Call out every issue found in the original text:

- **Vague verbs with no object:** Flag phrases like "helps with workflows," "handles tasks," "assists users," or "improves output."
- **Missing trigger conditions:** Flag descriptions that explain *what* the skill is but never say *when* an agent should load it.
- **Insider jargon only:** Flag internal project names or acronyms without the everyday terms a user will actually type.
- **Marketing or filler language:** Flag hype words ("powerful," "seamless," "best-in-class," "comprehensive") that waste token budget without aiding matching.
- **Overlong walls of text:** Flag descriptions that drift past 2 crisp sentences into body-level instructions.

## 4. Score the description

Assign a simple 1 to 10 score based on matching reliability:

- **9–10:** Names concrete task, exact triggers, key synonyms & clean scope in 1–2 crisp sentences.
- **6–8:** Clear task, partial trigger phrasing or missing common synonyms.
- **3–5:** Vague verb or missing trigger clause; likely to miss real requests silently.
- **1–2:** Label only, jargon-heavy, or marketing blurb; agents will rarely match it.

List each deduction in one short bullet.

## 5. Rewrite in place & show before / after

- Rewrite the `description` field into 1–2 crisp sentences that:
  - Lead with the concrete verb + object.
  - State exact trigger situations (`Use when...` / `Use whenever...`).
  - Pack realistic user synonyms naturally without keyword stuffing.
- Display the exact comparison:
  - **Before:** original description verbatim.
  - **After:** rewritten description verbatim.
- If the user asked to edit the file directly, update `SKILL.md` in place after showing the fix (respecting any approval loop required for shared repos).

## 6. Suggest two smoke-test prompts

Provide two short prompts the user can run in a fresh session to confirm the skill now fires:

1. One direct prompt using core wording.
2. One paraphrased prompt using synonyms to confirm matching survives realistic phrasing.

Part of modeltweaking-skills by ModelTweaking (https://modeltweaking.com).
