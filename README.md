# Claude Marketing Operations Kit

A templatable knowledge-vault and project-instructions system for running a small marketing team's operation with [Claude](https://claude.ai). It turns Claude from a one-off chat tool into a consistent marketing operator that already knows your brand rules, your stats, your tools, and your active work — every session, without re-briefing.

## What it is

This kit pairs two things:

1. **An Obsidian-style knowledge vault** — structured reference notes (brand and governance rules, an approved-stats source-of-truth, content cadence, mission programs, a tool stack, plus templates for projects and people) written to be read by an AI assistant, not filed away for humans.
2. **A project-instructions block** — paste-in text that loads into every Claude conversation so the assistant reads the vault first and follows your rules automatically, instead of forgetting them each new chat.

Together they give Claude durable memory and a consistent operating procedure for marketing work: captions and campaigns, mission stories, content audits, scheduling, and reporting.

## Who it's for

Any organization, nonprofit, or small team that wants to run a real marketing operation with Claude — especially solo operators and lean teams who need leverage. It is org-neutral by design: everything ships as placeholders and clearly-labeled examples for you to replace with your own brand, regions, stats, and tools.

> **Everything in this repo is a template.** Reference notes use bracketed placeholders like `[ORGANIZATION NAME]`, `[REGION A]` / `[REGION B]`, `[MISSION STATEMENT]`, `[WEBSITE]`, and `[PHONE]`, plus example rows and example rules marked as such. None of it is real data for any specific organization. Replace the placeholders with your own during setup.

## What's inside

```
claude-marketing-ops-kit/
├── README.md                              ← you are here
├── LICENSE
├── README — Start Here.md                 ← the vault's own landing page
├── INSTALL — Setup Guide.md               ← human setup walkthrough (start here)
├── ASSISTANT SETUP — Read Me First.md     ← the assistant's onboarding script
├── PROJECT INSTRUCTIONS — Paste Into Claude.md  ← paste-in instructions for your Claude project
├── 00 - Briefing/                         ← reference & framework layer
│   ├── Home.md                            ← master orientation note, read first every session
│   ├── Brand & Governance Reference.md
│   ├── Books of Truth — Approved Stat Sources.md
│   ├── Content Calendar — Weekly Cadence.md
│   ├── Mission Services Programs.md
│   ├── Color Tag Rotation System.md
│   ├── Share On Social System.md
│   ├── Social Media Channel Inventory.md
│   ├── User Profile — Template.md
│   └── Vault Usage SOP.md
├── 01 - Projects/                         ← one note per project (template included)
│   └── Project Note — Template.md
├── 02 - People/                           ← one note per stakeholder (template included)
│   └── Stakeholder Note — Template.md
└── 03 - Tools/                            ← reference for a common marketing stack
    ├── Airtable.md   Asana.md   Constant Contact.md   EZtexting.md
    ├── GA4 — Google Analytics.md   Google Business Profile.md
    ├── JotForm.md   Locations Master.md   Vista Social.md
    ├── WordPress.md   Yodeck.md   Zapier.md
```

## Quick start

1. **Read `INSTALL — Setup Guide.md`** and follow the five steps (about 20–30 minutes).
2. Save this folder somewhere stable (Obsidian recommended for browsing, not required).
3. Create a Claude project and connect this folder.
4. Paste in the text from **`PROJECT INSTRUCTIONS — Paste Into Claude.md`**.
5. Optionally drop any reference material you already have (brand guidelines, an impact report, a style guide, a locations list, strong past posts) into the folder.
6. Start a chat and say *"Read `ASSISTANT SETUP — Read Me First` and onboard me."* The assistant drafts your brand, stats, and tool notes from whatever documents you provided, then walks you through the rest by interview — replacing remaining placeholders, capturing your projects and people, and setting up an optional weekly review.

## Customize before you rely on it

- Replace all bracketed placeholders (`[ORGANIZATION NAME]`, `[REGION A]`, etc.) with your real values.
- Replace the example stat rows in `Books of Truth — Approved Stat Sources.md` with your own verified, sourced figures.
- Replace the example locations, example social-profile IDs, and example governance/brand rules with your own.
- Keep only the tool notes for platforms you actually use.

## License

MIT — see [LICENSE](LICENSE).

Created by Devon Roberts.
