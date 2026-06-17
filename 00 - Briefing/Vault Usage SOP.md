# Vault Usage SOP

**Audience:** You + your assistant
**Purpose:** How to use this vault as a working context layer, not just a reference archive.

---

## What the Vault Is For

The vault exists so the assistant starts each session with real organizational knowledge rather than rebuilding it from scratch. It is not documentation for humans — it is structured memory for the assistant, written to be fast to read and act on.

Every session, the assistant reads `Home.md` before doing anything else. Everything else is read on demand when a project, person, or tool becomes relevant.

---

## Starting a Session

**First action in any session:** Read `00 - Briefing/Home.md`.

That note contains the active project table, recently completed work, open questions, governance reminders, and navigation links. If something isn't in Home.md, assume it's documented in one of the linked notes.

**What to read next depends on the task:**

| If the task is about…          | Read…                                                |
|--------------------------------|------------------------------------------------------|
| A specific project             | `01 - Projects/[Project Name].md`                    |
| A stat or proof point          | `00 - Briefing/Books of Truth — Approved Stat Sources.md` |
| Voice, naming, or brand rules  | `00 - Briefing/Brand & Governance Reference.md`      |
| A specific person              | `02 - People/[Name].md`                              |
| A tool or platform             | `03 - Tools/[Tool Name].md`                          |
| Content calendar / cadence     | `00 - Briefing/Content Calendar — Weekly Cadence.md` |
| A mission program              | `00 - Briefing/Mission Services Programs.md`         |
| Color tag / discount system    | `00 - Briefing/Color Tag Rotation System.md`         |
| Which social accounts exist    | `00 - Briefing/Social Media Channel Inventory.md`    |

Don't read the entire vault at session start. Read Home.md, then read specific notes as needed. This keeps context tight and accurate.

---

## Updating the Vault

### Trigger phrase
When you say **"update vault"** (or "add this to the vault," "note that for the vault"), the assistant writes or edits vault notes before continuing.

### When the assistant should update automatically
- A project status changes during the session
- A new key decision is made that should survive the session
- You correct a fact the assistant had wrong — fix the note so the error doesn't persist
- A new person, tool, or program comes up for the first time

### What goes in a project note
Status, territory ([REGION A]/[REGION B]), what the project is, key decisions made, deliverable file paths, people involved, and open items. See `01 - Projects/Project Note — Template.md`.

### What goes in a briefing note
The `00 - Briefing/` notes are reference documents — they change less often. Update them when a stat is added, a cadence changes, a new program launches, or the channel inventory changes.

---

## Home.md Maintenance

`Home.md` is the one note to feel free to edit directly in Obsidian at any time: type answers to open questions into it, update a project status, or jot something new before a session. The assistant also updates it during sessions as projects complete or start. At session end, if multiple projects moved, ask the assistant to run a Home.md sweep.

---

## How New Projects Get into the Vault

1. Describe the project (in chat or in Home.md)
2. The assistant adds a row to the Active Projects table in Home.md
3. The assistant creates `01 - Projects/[Project Name].md` from the template
4. The assistant updates the note at natural pause points (decision made, draft complete, status change)

Projects move from Active → Recently Completed when done. Notes stay in `01 - Projects/` permanently.

---

## Optional: A Weekly Maintenance Task

You can set up a scheduled task that runs weekly to keep the vault healthy. A typical prompt reads Home.md and every file in `01 - Projects/`, checks for stale statuses and missing next actions, updates Home.md, and logs a short summary of what changed. Set the cadence that fits your week (e.g., Monday morning).

---

## What the Assistant Can Verify Autonomously

With the right connectors or a logged-in browser, the assistant can read web-based tools to verify state rather than relying on memory:

- **Vista Social** — confirm which profiles are connected, check whether a post is draft/scheduled/published, read the publishing queue for a date range
- **Airtable** — read any table, verify record counts and field values, confirm automations landed
- **Asana** — read project tasks, due dates, assignees; verify task content after a bulk update
- **Your website (WordPress/CMS)** — confirm a blog post published, check a page element, verify UTM parameters
- **Google Analytics / GA4** — read traffic and event data, spot-check session counts and source/medium

The assistant cannot log into a tool on your behalf. If a session has expired, re-authenticate and it can pick up from there.

## Related

- [[Home]]
- [[Content Calendar — Weekly Cadence]]
- [[Brand & Governance Reference]]
