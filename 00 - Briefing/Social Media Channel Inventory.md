# Social Media Channel Inventory

**Source:** Airtable Regions table (Vista Social Codes field)
**Territory:** Both [REGION A] and [REGION B]

---

## Overview

[ORGANIZATION NAME] publishes on Facebook, Instagram, LinkedIn, and TikTok across two territories. Each territory has its own set of accounts. Vista Social is the publishing platform; content is scheduled via CSV bulk upload or the Vista Social interface.

The Vista Social numeric profile IDs below are used in the `Profile` column of bulk upload CSVs. Human-readable handles should be verified directly in Vista Social under Settings → Profiles.

> The IDs below are example placeholders — replace with your own. Verify against your own Vista Social account before relying on them.

---

## [REGION A] (Primary Territory)

| Platform  | Vista Social ID | Handle / Page Name          | Notes                                 |
|-----------|----------------|-----------------------------|---------------------------------------|
| Facebook  | 100000002      | *(verify in Vista Social)*  | Primary brand page for [REGION A]      |
| Instagram | 100000001      | *(verify in Vista Social)*  | Reels, posts, Stories                 |
| LinkedIn  | 100000003      | *(verify in Vista Social)*  | Employer branding and mission         |
| TikTok    | 100000004      | *(verify in Vista Social)*  | Short-form video                      |

---

## [REGION B] (Secondary Territory)

| Platform  | Vista Social ID | Handle / Page Name          | Notes                                  |
|-----------|----------------|-----------------------------|----------------------------------------|
| Facebook  | 100000006      | *(verify in Vista Social)*  | Internal mission content only          |
| Instagram | 100000005      | *(verify in Vista Social)*  | Internal mission content only          |
| LinkedIn  | 100000007      | *(verify in Vista Social)*  | Internal mission content only          |

> Example IDs — replace with your own.

---

## Content Rules by Territory (example)

**[REGION A]:** All five content pillars — Donate, Shop, Employment, Mission Internal, Mission External.

**[REGION B]:** Internal mission content only (team member stories). No external community-facing content without flagging. Standard hashtag: **#YourHashtag**

---

## Bulk Upload CSV Format (Vista Social)

Required columns: `Profile`, `Message`, `Scheduled Date`, `Scheduled Time`, `Media URL`, `Status`

- `Profile` uses the numeric ID above (not the handle name)
- `Status` should be `draft` unless explicitly scheduling to publish
- Instagram Stories requires a separate import pass from standard posts

---

## How to Verify Handles

1. Navigate to [app.vistasocial.com](https://app.vistasocial.com)
2. Go to Settings → Profiles
3. Each connected profile lists its display name and platform handle
4. Update the handle column above once confirmed

---

## Related

- [[Vista Social]]
- [[Content Calendar — Weekly Cadence]]
