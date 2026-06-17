# Install — Setup Guide

A step-by-step setup for anyone who wants their own Claude marketing assistant. No technical background needed. Plan for about 20–30 minutes, most of it answering the assistant's onboarding questions.

---

## What you're setting up

Three pieces work together:

1. **The vault** (this folder) — the knowledge base Claude reads from.
2. **Project instructions** — a block of text you paste into Claude once, so it follows the rules and reads the vault in every chat.
3. **A recurring review** — a weekly task that keeps the vault current on its own.

---

## Step 1 — Put the vault folder on your computer

Save this whole folder somewhere stable (your Documents folder, or a synced folder like OneDrive). Don't rename the inner folder structure (`00 - Briefing`, `01 - Projects`, `02 - People`, `03 - Tools`) — the assistant relies on those paths.

Optional but recommended: install **Obsidian** (free) and open this folder as a vault. It already includes a basic config, so it opens cleanly with working links between notes. You don't need Obsidian for Claude to use the vault, but it makes browsing and editing the notes much easier for you.

## Step 2 — Create a Claude project and connect the folder

In the Claude desktop app, create a new project (call it "Marketing Assistant" or your organization's name). Connect this vault folder to the project so Claude can read and write to it.

> If you're using a plain Claude chat without project folders, the vault still works, but you'll have to tell Claude to read files each time and the recurring review won't be available. A project with a connected folder is the intended setup.

## Step 3 — Paste in the project instructions

Open **`PROJECT INSTRUCTIONS — Paste Into Claude.md`**. Replace the two bracketed fields at the top with your name and title, then copy everything between the two marked lines and paste it into your project's custom-instructions field. Save.

This is the step that makes Claude behave consistently in every chat — it's what guarantees Claude reads `Home.md` first and follows the brand and governance rules without being reminded.

## Step 4 — Run onboarding

If you have any reference material on hand — brand guidelines, an impact or annual report, a voice or style guide, a boilerplate, a locations list, a few strong past posts — drop it into the vault folder first. Claude will read it and draft your notes from it, which is faster and more accurate than typing everything from memory. You don't need any of this to start; whatever you don't have, Claude just asks you about.

Start a new chat in the project and say:

> **Read ASSISTANT SETUP — Read Me First and onboard me.**

Claude will read the setup file, then any documents you added, and walk you through, one question at a time:

- Drafting your **brand, stats, location, and tool notes** from the documents you provided, for you to confirm or correct
- Filling any **remaining placeholders** the documents didn't cover
- Building your **user profile** (your role, what you own, your weekly anchors)
- Confirming the **example IDs** in the tool notes are yours, or replacing them
- Capturing your **current projects** as notes
- Adding your **key people** (approvers, collaborators, who holds shared account access)

Answer as you go. When it's done, your vault is personalized and live.

## Step 5 — Turn on the weekly review

During onboarding Claude will offer to set up a recurring weekly task that sweeps the vault, updates `Home.md`, and sends you a short digest of what changed and what needs attention. Accept it. Monday morning is a good default. This is what keeps the vault from going stale without you having to remember to maintain it.

---

## You're live

From now on, every new chat in the project starts by reading `Home.md`, so Claude always knows your active projects and the rules before it does anything. Use it for captions, mission stories, campaign planning, content audits — whatever's on your plate. When something changes, say "update vault" and Claude writes it down.

---

## Troubleshooting

- **Claude isn't reading the vault / doesn't know my projects.** Confirm the folder is connected to the project and the project instructions were pasted and saved. Then say "read Home.md and tell me my active projects" to confirm the connection.
- **Claude used a wrong store ID or social profile.** The vault ships with example IDs from another account. Have Claude help you confirm and replace them against your own Vista Social and location records (Step 4 covers this, but you can redo it anytime).
- **The weekly review didn't run.** Re-ask Claude to set up the scheduled task. Scheduling is only available in the project/desktop setup, not plain chat.
- **A stat looks out of date.** Stats reflect the year noted in `Books of Truth — Approved Stat Sources.md`. Refresh them from the current Books of Truth each fiscal year.

---

## What's in this kit

- `README — Start Here.md` — overview of the kit
- `INSTALL — Setup Guide.md` — this file
- `PROJECT INSTRUCTIONS — Paste Into Claude.md` — the paste-in instructions
- `ASSISTANT SETUP — Read Me First.md` — the assistant's onboarding script
- `00 - Briefing/` — reference notes and reusable frameworks
- `01 - Projects/`, `02 - People/` — templates to build from
- `03 - Tools/` — reference for the shared marketing stack
