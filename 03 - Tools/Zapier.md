# Zapier

**Role:** Automation engine connecting the Share on Social pipeline
**Status:** Active

---

## What It Connects

JotForm → Airtable → Vista Social → WordPress

The Zaps route new form submissions into Airtable records and trigger downstream scheduling or publishing steps. The automation layer runs without manual intervention when working correctly.

## Known Pipeline Flow

1. Team member submits via **JotForm**
2. Zapier picks up the submission and creates a record in **Airtable** (Social_Media_Entries table, status = "Submitted")
3. Reviewer edits in Airtable, advances status to "Edited" then "Approved"
4. Content publishes via **Vista Social**
5. Mission stories may route to **WordPress** for blog publication

## Troubleshooting Note

If a submission appears in JotForm but not in Airtable, the Zap is the first place to check. If Airtable records aren't publishing to Vista Social when expected, check whether the Zap that handles scheduling is active.

## Related

- [[JotForm]]
- [[Airtable]]
- [[Vista Social]]
- [[WordPress]]
