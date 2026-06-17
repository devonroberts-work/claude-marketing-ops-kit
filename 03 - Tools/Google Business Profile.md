# Google Business Profile

**Role:** Primary external location platform — Google Maps listings, reviews, directions, and Website links for store locations
**Status:** Active

---

## Account Access

GBP for a multi-location organization is typically managed from a shared organizational Google account, not an individual's personal account. Any GBP edits — bulk Website URL updates, verification requests, listing corrections — require the account that holds management access. Record who holds that account in your People notes so you always have a contact to execute changes.

GBP Manager URL: https://business.google.com/locations

---

## What to Monitor

- **Verified vs. unverified listings** — unverified listings don't show full data and can't be edited; prioritize getting them verified
- **Permanently closed listings still showing as open** — these are publicly visible and misleading; close them out promptly
- **Website URLs** — by default these often all point to the homepage or a generic `/locations/` page. Once individual store pages exist, bulk-update every listing's Website button to its own store page
- **"Google updates" on listings** — Google automatically edits listing data (hours, popular times, sometimes address). Audit a sample against your master location spreadsheet periodically
- **New openings** — create the GBP listing well ahead of opening day (give Google time to verify)
- **Low-rated locations** — surface these to territory leadership; make sure reviews are getting genuine responses, not just generic automated replies

---

## How to Bulk Update GBP Data

For accounts with 10+ locations, GBP supports bulk edits via spreadsheet import:
1. In GBP Manager → Businesses → Download locations (Export)
2. Edit the spreadsheet (address, hours, Website URL, etc.)
3. Re-import via the Import function
4. Google reviews and flags each change; bulk Website URL updates typically apply within 24–48 hours

---

## Reviews

Reviews come in constantly across all locations. If reviews are being answered by a third-party tool's automated templates, audit the quality — generic responses ("Thank you for sharing your experience.") read as impersonal. When changing review-response tooling, make sure coverage transfers so no gap opens up.

---

## Schema Connection

Once individual store pages are live, each page's Local Business schema should include a `sameAs` property linking to that location's GBP profile URL. This explicitly connects the WordPress page and the GBP listing in Google's understanding.

## Related

- [[Locations Master]]
- [[WordPress]]
