# Notion tracker: CEO Podcasts & Media Engagements

**Parent page** (media kit: bios, headshot, resume, social handles):
https://www.notion.so/thaena/CEO-Podcasts-Media-Engagements-22cbfee116788048aabff516ad2d7a29

**Inline database** `data_source_id`: `22cbfee1-1678-80fe-8613-000bb59e55e8`

Re-fetch the data source before writing if it's been a while — Andrea may have added options. But these were current as of 2026-07-22.

## Properties (exact names — match these)

| Property | Type | Notes |
|---|---|---|
| `Event Name` | title | `[Show] ([Host] / [Outlet])` |
| `Type` | select | one of: Webinar, Panel, Media, Conference, Podcast, Instagram, TikTok |
| `Specialty` | select | see options below |
| `CEO Status` | multi_select | Not aligned, Andrea will contact, Lead, Declined, Pending, Confirmed, Published, Incoming inquiry |
| `Contacted` | select | Yes / No |
| `Email` | text | host contact |
| `Recording Date` | date | expanded: `date:Recording Date:start` (ISO), `:end`, `:is_datetime` |
| `Publication Date` | date | fill on the post-publish wrap |
| `Text` | text | one-line summary |
| `Link to Pitch/Email thread` | file | |
| `Link to Recording/Asset Post-event` | file | fill on wrap |
| `Conference Database` | relation | collection://042820e5-8a70-451a-9260-ab5f6c01cca6 |
| `Social Post` | relation | collection://238bfee1-1678-8165-b672-000b9e61f0c3 |
| `Parent item` / `Sub-item` | relation (self) | for grouping multi-part |

### Specialty options (exact strings)
- Fertility
- Hormones/Women's Health (PCOS estrogen dominance cycle syncing)
- Leaky Gut/Dysbiosis SIBO
- Skin Hair/Beauty
- Mental Health (anxiety depression bipolar adhd)
- Metabolic Health/Blood sugar
- Fatigue Complex Chronic Illness
- Mitochondrial/Cellular Health/Biohacker
- Nutritionists RD's
- Parents Pediatrics & Family Wellness
- Educational
- Gut-Brain

### CEO Status usage
- **Incoming inquiry** — outlet reached out, not yet decided
- **Lead / Andrea will contact** — outbound target
- **Pending** — in conversation, not locked
- **Confirmed** — booked, not yet recorded ← default for a fresh booking
- **Published** — episode is live ← set on wrap
- **Declined / Not aligned** — passed

## Property JSON shape (create-pages)

```json
{
  "Event Name": "The Fertility Freedom Podcast (Haley / Holistic Fertility Clinic)",
  "Type": "Podcast",
  "Specialty": "Fertility",
  "CEO Status": ["Confirmed"],
  "Contacted": "Yes",
  "Email": "host@example.com",
  "date:Recording Date:start": "2026-07-24",
  "Text": "one-line summary + claims posture"
}
```
`CEO Status` is multi_select → pass an array. `Type`, `Specialty`, `Contacted` are single select → pass a string.

## Page body layout (put the real detail here)

```
## [Show]
**Host / outlet / contact**
**Format** (audio+video, length, clips to social?)
**Recording:** date  ·  **Audience:** who

### Guest intake answers
Vault path to the answer sheet. 3-5 talking point headlines.

### Listener offer
- Code + discount, landing page
- ⚠️ OPEN DEPENDENCY if a code/page must be built, with owner + deadline

### Logistics guardrails
- Both timezones · host's link is source of truth · AV notes

### Action items
- [ ] headshot to host
- [ ] confirm booking time
- [ ] [Mac] build code + page by [date]
- [ ] post-publish wrap

### Notes
Anything engagement-specific (claims calls, contract gate, study asks).
```
