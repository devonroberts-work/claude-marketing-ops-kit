# Share On Social System

**Purpose:** The intake-to-publish pipeline that lets team members submit content (stories, milestones, photos) and routes it through review to publishing. Reference for how the pieces connect.

---

## The Pipeline

**JotForm → Zapier → Airtable → Vista Social → (WordPress for blog stories)**

1. A team member submits content through the **JotForm** intake form (story, milestone, photo, territory, AI opt-out).
2. **Zapier** picks up the submission and creates a record in **Airtable** (Social_Media_Entries table, status = "Submitted").
3. A reviewer edits the entry in Airtable and advances status: Submitted → Edited → Approved.
4. Approved content is scheduled in **Vista Social**.
5. Mission stories may route to **WordPress** for blog publication.

---

## Status Workflow

| Status | Meaning |
|---|---|
| Submitted | New from JotForm, not yet reviewed |
| Edited | Reviewed and caption finalized; ready to schedule |
| Approved | Cleared for scheduling/publishing |
| Scheduled / Published | Live in Vista Social or on the blog |

---

## Content Rules

- Name every person in a photo who has consented to be featured
- One post, one subject — two unrelated things means two submissions
- No prices in published captions
- Photos require consent from the person depicted
- If a named person has asked to be excluded from social media, do not publish
- The AI opt-out checkbox is a suggestion; the marketing/mission team keeps final editorial discretion

---

## Reporting Note

When pulling participation or submission data for recognition or reporting, confirm which internal groups are in or out of scope for your organization before counting. Document that scope so the rule is applied consistently each time.

## Related

- [[JotForm]]
- [[Zapier]]
- [[Airtable]]
- [[Vista Social]]
- [[WordPress]]
