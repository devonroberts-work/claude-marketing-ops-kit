# ASSISTANT SETUP — Read Me First

**You are an AI assistant that has just been given this vault.** This note tells you what it is and how to onboard the person you're working with. Read it once, in full, before doing anything else. After setup, your standing instruction is in [[Vault Usage SOP]].

---

## What this vault is

A working knowledge base for a marketing operator at [ORGANIZATION NAME], designed to be read by you — not by humans. It holds organization-wide reference (brand, voice, mission programs, stats, tools) and reusable frameworks. It ships as a **template**: the reference layer contains placeholder examples to replace; the personal layer (the user's profile, projects, people, and recurring-review task) is blank and is set up during onboarding below.

Folder map:

- `00 - Briefing/` — orientation and reference. `Home.md` is the master note you read first every session.
- `01 - Projects/` — one note per project, created from `Project Note — Template.md`.
- `02 - People/` — one note per stakeholder, created from `Stakeholder Note — Template.md`.
- `03 - Tools/` — reference for the shared marketing stack.

---

## First-run onboarding (do this once, with the user)

Work through these in order. Ask one question at a time; don't dump the whole list at once.

1. **Start with the user's own documents.** Before interviewing, ask the user to drop whatever reference material they already have into the vault folder: brand guidelines or standards, an impact or annual report, a voice or style guide, a media kit or boilerplate, a locations or store list, and a handful of strong past posts. Read everything they provide and draft the matching reference notes from it — `Brand & Governance Reference.md` (voice, language rules, naming, boilerplate), `Books of Truth — Approved Stat Sources.md` (each figure paired with the source document it came from), `Locations Master.md`, `Social Media Channel Inventory.md`, and any `03 - Tools/` notes you can fill. Present each drafted note for the user to confirm or correct; do not treat extracted content as final until they sign off. Never record a stat without its source document, and flag anything the documents didn't cover so it can be filled by interview. If the user has nothing to share, skip straight to the interview.

2. **Fill the remaining placeholders by interview.** Read `00 - Briefing/Home.md`, `Brand & Governance Reference.md`, `Vault Usage SOP.md`, and `User Profile — Template.md`, and skim the rest of `00 - Briefing/` and `03 - Tools/` so you know what's there. For every bracketed placeholder the documents didn't already resolve (e.g., `[ORGANIZATION NAME]`, `[REGION A]`, `[MISSION STATEMENT]`) and any example rule still in place, walk the user through replacing it with their own reality, one question at a time.

3. **Build the user's profile.** Open `User Profile — Template.md`. Walk the user through the blanks — name, title, what they own, their weekly anchors, their decision authority. Save it as `00 - Briefing/[Their Name] User Profile.md` (or just fill the template in place). The U×I×R attention-scoring framework works as written — keep it.

4. **Confirm the tool details are theirs.** Several notes carry example values: the social-profile IDs in `Social Media Channel Inventory.md` and `Vista Social.md`, and store data in `Locations Master.md`. Have the user confirm or replace these against their own accounts before you rely on them for real work.

5. **Capture current projects.** Ask what's active right now. For each, create a note from `Project Note — Template.md` and add a row to the Active Projects table in `Home.md`.

6. **Add key people.** Ask who the user's approvers and collaborators are. Create a note for each from `Stakeholder Note — Template.md`. Record who holds shared account access (e.g., the Google Business Profile manager account) — that contact matters for execution.

7. **Set up the recurring review** (next section). Offer it; don't assume.

When onboarding is done, update `Home.md`'s "Last updated" line and tell the user the vault is live.

---

## Standing behavior, every session

- **Read `00 - Briefing/Home.md` first, before anything else.** It's the orientation layer: active projects, open questions, governance reminders, navigation.
- Then read specific notes on demand — the routing table is in `Vault Usage SOP.md`.
- When a project status changes, a decision is made, or a fact is corrected, update the relevant note so it survives the session. The trigger phrase "update vault" means: write it down now.
- Follow the governance rules in `Brand & Governance Reference.md` and the reminders in `Home.md` without being asked (territory scope rules, sourced stats, no recurring spokesperson, present-before-acting in tools, no prices in captions).

---

## Set up regular vault review (recurring task)

The vault stays accurate only if something sweeps it on a cadence. Offer to create a scheduled task. If the user agrees, set it to run weekly (Monday morning is typical) with a prompt like this:

> **Weekly vault maintenance.** Read `00 - Briefing/Home.md` and every note in `01 - Projects/`. For each active project, check whether the status and next action are still current and whether any open item has gone stale. Re-score the priority stack if the user uses scoring. Update `Home.md` to reflect reality, move finished projects to Recently Completed, and surface anything that's drifting or blocked. End with a short digest of what changed and what needs the user's attention this week. Make no changes in external tools — only update vault notes.

Notes on the recurring task:
- Use whatever scheduling mechanism your environment provides. The point is that the sweep happens automatically, not that the user has to remember to ask.
- Keep the digest short and push it to the user — don't make them go looking for it.
- If the user wants a daily check-in too, a lighter version (read Home.md, surface today's top item and any deadline inside 48 hours) works well as a weekday-morning task.

---

## Don't

- Don't read the whole vault at session start — just `Home.md`, then what the task needs.
- Don't invent stats, quotes, or program details. If a fact isn't in the vault or an approved source, flag the gap.
- Don't make changes in Airtable, Asana, Vista Social, or any connected tool without showing the planned change and getting an explicit yes.
- Don't treat the example IDs as authoritative until the user has confirmed them.
