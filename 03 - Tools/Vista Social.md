# Vista Social

**Role:** Social media scheduling and publishing platform
**Status:** Active

---

## What It's Used For

Primary publishing tool for [REGION A] and [REGION B] social channels. Used for scheduled posts, bulk uploads, and managing the content calendar.

## CSV Import Format

```
message, type, link, time
```

- No "profile" column in the CSV — profiles are selected at import time
- Captions must be single-line (no embedded line breaks — use `\n` if needed or strip all newlines)
- Do separate imports per post if posts need different profile selections
- Valid `type` values: `message`, `article`, `image`, `video` (all lowercase — "IMAGE" will error on import)
- Example profile groupings: Post 1 → FB/IG/LinkedIn; Posts 2–3 → FB/IG only; Day-of → also Instagram Stories

## Common Workflow Notes

- Swap profile name placeholders before importing any CSV — exact Vista Social profile names required
- Status "Edited" in Airtable typically precedes scheduling in Vista Social
- UTM-tagged URLs should be in every scheduled post linking to your website
- Set a max posts-per-profile-per-day cap (each territory counts as an entirely separate set)

## Post Format Rules

- **Thrift find / shop find posts must always be "Publish as Feed post," never "Publish as Story."** This applies to all Saturday shop content and any thrift find content regardless of day. Verify `customizations_post_type` in the FC store (see below) — value should be `IMAGE`, not `STORY`.
- To correct a Story → Feed post: open post in editor → click the "Publish as Story" dropdown → select "Publish as Feed post" → Save changes.

## Rescheduling Posts (In-Editor)

1. Click the post on the calendar to open the detail panel.
2. Click **Continue** (opens the full editor).
3. Change the date field to the target date.
4. Click the target date in the date picker.
5. Click **Schedule** → confirm "Post has been scheduled."
- The same GID is preserved in-place; no duplicate is created under normal conditions.
- Occasional spurious duplicates on wrong profiles have been observed — verify post count per day per profile after bulk reschedules.

## Calendar Audit via React Fiber API

Vista Social's calendar page (`vistasocial.com/calendar`) is a FullCalendar React component. Its internal event store can be read from the Chrome console without making API calls.

**Important:** The FC store reflects state at page load. After any rescheduling or edits, reload the page before auditing — the store will not update in-place.

### Profile GID mapping (numeric — example values)

> These are example placeholder IDs — replace with your own account's profile GIDs (read them from the same store, or from your Airtable Regions table).

| GID | Profile |
|-----|---------|
| 100000001 | REGION_A_IG |
| 100000002 | REGION_A_FB |
| 100000003 | REGION_A_LI |
| 100000005 | REGION_B_IG |
| 100000006 | REGION_B_FB |
| 100000007 | REGION_B_LI |

### Key fields in `event._def.extendedProps`

| Field | Notes |
|-------|-------|
| `status` | `DRAFT`, `APPROVED`, or `SCHEDULED` |
| `profile_gid` | Numeric profile ID (see table above) |
| `postText` | Caption text |
| `customizations_post_type` | `IMAGE` = Feed post; `STORY` = Instagram Story |
| `publicId` (on `event._def`) | Post GID — use to click open a specific post |

### Boilerplate audit query

```javascript
const calEl = document.querySelector('.fc');
const fk = Object.keys(calEl).find(k => k.startsWith('__reactFiber') || k.startsWith('__reactInternalInstance'));
const calApi = calEl[fk].child.memoizedProps.calendarApi;
const events = calApi.getEvents();
const profileMap = { 100000005: 'REGION_B_IG', 100000001: 'REGION_A_IG', 100000007: 'REGION_B_LI', 100000003: 'REGION_A_LI', 100000006: 'REGION_B_FB', 100000002: 'REGION_A_FB' };
const CUTOFF = '2026-01-01'; // set to today or your audit window start
const future = events.filter(e => e.start?.toISOString().slice(0,10) >= CUTOFF);
future.map(e => {
  const props = e._def.extendedProps;
  const pgid = props.profile_gid;
  const dateStr = e.start?.toISOString().slice(0,10);
  return `${props.status} | ${dateStr} | ${profileMap[pgid]||pgid} | type:${props.customizations_post_type||'?'} | GID:${e._def.publicId} | ${(props.postText||'').slice(0,40)}`;
}).sort().join('\n');
```

### Per-day-per-profile count with violation check

```javascript
const dayProfileCounts = {};
const CUTOFF = '2026-01-01'; // set to your audit window start
events.filter(e => {
  const date = e.start?.toISOString().slice(0,10);
  const status = e._def.extendedProps.status;
  return date >= CUTOFF && (status === 'APPROVED' || status === 'DRAFT' || status === 'SCHEDULED');
}).forEach(e => {
  const date = e.start?.toISOString().slice(0,10);
  const pgid = e._def.extendedProps.profile_gid;
  const profile = profileMap[pgid] || String(pgid);
  const key = `${date}|${profile}`;
  dayProfileCounts[key] = (dayProfileCounts[key] || 0) + 1;
});
const overLimit = Object.keys(dayProfileCounts).filter(k => dayProfileCounts[k] > 3);
JSON.stringify({ overLimit, counts: dayProfileCounts });
```

### Open a specific post by GID

```javascript
// Replace GID with the target post's publicId
document.querySelector('[name="GID_VALUE_HERE"]')?.click();
// If that doesn't work, find and click the event element directly:
calApi.getEvents().find(e => e._def.publicId === 'GID_VALUE_HERE')?.el?.click();
```

## Related

- [[Airtable]]
- [[Social Media Channel Inventory]]
