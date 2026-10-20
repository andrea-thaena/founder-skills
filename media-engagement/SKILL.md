---
name: media-engagement
description: Andrea's end-to-end prep runbook for a podcast, media, panel, webinar, or conference booking. Use whenever Andrea has said yes to (or is weighing) any external speaking or media appearance and needs the surrounding logistics handled: creating the Notion tracker row, pulling her bio and headshot, drafting guest-intake / interviewer answers, putting the recording and publish dates on her calendar with timezone guardrails, telling McKenna and the team what they own, and staging the pre-record and post-publish reminders. Triggers include "I've got a podcast", "I said yes to an interview", "I'm going on [show]", "help me prep for this appearance", "I have a guest form to fill out", "add this podcast to Notion", "I keep forgetting the bio/headshot/calendar stuff", or Andrea pasting a guest-inquiry form. This is the skill that stops the recurring misses: forgotten bios, un-sent headshots, no team reminder, nothing on the calendar, McKenna not told.
---

# Media Engagement Prep

## What this is for

Every time Andrea books a podcast or media appearance, the same seven things need to happen and the same ones get forgotten: the bio, the headshot, the calendar entry, the team heads-up to McKenna, the intake-form answers, the reminders, and the Notion tracker. This skill runs that whole loop from a single booking so nothing falls through.

**The core posture, non-negotiable: draft everything, create nothing without Andrea's go.** Andrea chose maximum safety here. Assemble the full plan as a preview she can read in one pass, then wait for her explicit approval before writing the Notion row, creating calendar events, or drafting outbound messages. Nothing external (host email, Slack to Mac, team invites) ever sends itself. Andrea sends every external thing herself. This matches her standing comms rule and it is the whole point of the skill: she wants to review, not to be surprised.

## The one output you produce first

Before touching any tool, produce a single **Engagement Prep Plan** in the chat: a scannable preview of everything the skill will create once approved. Structure it exactly like the "Prep Plan template" below. Andrea reads it, corrects anything, says go. Only then do you execute, and even then external messages stay as drafts.

## Step 1 — Gather the engagement facts

Pull as much as possible from what Andrea already pasted (a guest form, a booking email, a calendar invite). Ask only for what is genuinely missing. The fields that matter:

- **Show / outlet name** and **host name**
- **Type**: Podcast / Media / Panel / Webinar / Conference / Instagram / TikTok (matches the Notion `Type` options)
- **Specialty angle**: which audience lens (see Notion `Specialty` options list in `references/notion-tracker.md`) — Fertility, Gut-Brain, Hormones/Women's Health, Metabolic, Mental Health, etc.
- **Recording date + time**, and **Andrea's timezone vs the host's** (she is PT; many hosts are ET)
- **Format**: audio/video, length, whether the host clips video for social
- **Host contact email**
- **Guest intake form?** yes/no, and its questions if pasted
- **Any "person featured" element** (a co-guest, a named contributor, likeness in clips) — this trips the contract gate, see Guardrails
- **Any offer/CTA** Andrea wants for listeners (discount code, resource, none)

## Step 2 — Bio + headshot

Andrea's media kit lives in the Notion page **CEO Podcasts & Media Engagements** (the parent page of the tracker DB) under the "Thaena Founder" toggle. It holds three pre-written bio lengths and her headshot. Pull from there rather than writing a new bio from scratch.

- **Pick the length the outlet asked for.** Snippet (≤50 words), Short (≤150), Long (≤300). If the form gives a word cap, match it and say the word count.
- **For a custom length or a specific audience angle, this is Ophelia's job: dispatch her** (Andrea, 2026-09-30). She maintains `thaena-emily/context/andrea-bio-kit.md` (the file stays in Emily's repo), which generates a bio at any word count for any audience (fertility, investor, RD, biohacker, press) on-voice and claims-safe. Don't hand-tune a bio inline when the ask is non-standard; that's the exact chore Andrea wants off her plate. A cached copy of the canned lengths is in `references/bios.md` for a quick standard pull; re-fetch the live Notion page if precision matters, since Andrea edits bios over time.
- **Headshot**: flag "email headshot to [host]" as an action item and point to the headshot in the media-kit page. Andrea attaches and sends; the skill does not email it.
- **Title is settled:** "Founder + CEO" always (Andrea, 2026-07-22). Do not use "co-founder." (thaena.com still says co-founder and should be updated to match — that's a site carry item, not a bio call.)

## Step 3 — Intake answers (if there's a form or sent questions)

If the outlet sent a guest form or interview questions, draft the answers. This is content that could ship, so it runs the gates:

- Draft in Andrea's spoken voice (**Mode D** for anything she'll say aloud, C-adjacent warmth for bio/offer copy). Full voice rules from CLAUDE.md §3 apply. **No em dashes, ever.**
- **Run `thaena-voice-check` and `thaena-claims-check` on the draft before returning it.** For health/medical shows especially, hold the claims line hard: mechanism talk is fine, product-to-outcome claims are not. Thaena has no fertility, disease, or condition substantiation — describe what the product *is*, never what it does for a named condition.
- **Ophelia owns this step** (Andrea, 2026-09-30; boundary paragraph in `~/.claude/agents/ophelia.md`). Intake answers, talking points, story angles and bio selection are Ophelia's. **Offer copy for a listener CTA stays with Emily**, since it speaks as the brand; Ophelia hands that line to her. Atlas runs Steps 1, 2, 4, 5, 6, 7 (the logistics) and dispatches Ophelia for Step 3, handing her the exact claims posture. For a light form Atlas may draft inline.
- **Write the answer sheet to the vault**, not a repo: `~/ObsidianVaults/Thaena Vault/20 - Marketing/03 - Content Projects/Andrea as Guest/Appearances/`. Filename `YYYY-MM-DD [Show] - Guest Intake Answers.md` (hyphens, no em dash). YAML frontmatter with date, show, host, status: draft.

## Step 4 — Notion tracker row

Target DB: **CEO Podcasts & Media Engagements**, `data_source_id` `22cbfee1-1678-80fe-8613-000bb59e55e8`. Full schema, property names, and option values are in `references/notion-tracker.md` — read it before writing so property names match exactly.

- Title = `[Show] ([Host] / [Outlet])`.
- Set `Type`, `Specialty`, `Recording Date`, `Email`, `Contacted: Yes`.
- `CEO Status`: use **Confirmed** for a booked-but-not-recorded show; **Pending** if still tentative; **Incoming inquiry** if she's only weighing it; move to **Published** only after it airs.
- Put the rich detail (talking points, offer + dependencies, logistics guardrails, action checklist, link to the vault answer sheet) in the **page body**, following the body layout in `references/notion-tracker.md`.
- **Do not create until Andrea approves the Prep Plan.** Then create, and hand back the URL.

## Step 5 — Calendar

Draft (do not create until approved) these events, then create on go:

1. **Recording** — the appearance itself, on the recording date/time. In the description: the host's join link, the dial-in, and **both timezones** spelled out ("your time / host's time").
2. **Pre-record prep** — a 30-min block the day before or morning of, to review the vault answer sheet and confirm the link.
3. **Post-publish follow-up** — a reminder ~1-2 weeks out (or at the known air date) to grab the host's clips, flip the Notion status to Published, and fill Publication Date + the asset link.

**Timezone + link guardrails (CLAUDE.md §13c — a fertility podcast was missed this way):**
- The invite-sender's link is the source of truth. If the host sent the calendar invite, use THEIR link. Suppress any duplicate Meet link Andrea's own booking page auto-generates.
- Always state both zones. Never assume the host is PT.
- If the outlet requested corded headphones / specific AV (some do), note it in the event.

## Step 6 — Tell McKenna + the team

Andrea wants all four channels available; she picks which per engagement. Draft whichever she asks for (default: Slack draft to Mac + Notion action items):

- **Slack draft to McKenna** — the specific ask + deadline. Most common ask: "build the discount code + landing page by [date]." Draft it; Andrea sends.
- **Calendar invite to team** — add the relevant people to the recording event or a prep task.
- **Notion action items** — owner + deadline written into the engagement's page body (single source of truth).
- **Email draft** — to Mac/team, as an alternative or supplement to Slack.

Every one of these is a **draft**. Andrea reviews and sends. Never post to Slack or send email on her behalf.

**CC JoJo (`jojo@thaena.com`) on every email to a host or show**, and JoJo handles host replies (logs them in the tracker the same day and drafts the response). Andrea, 2026-10-20.

## Step 7 — Stage the reminders

Fold these into the calendar events from Step 5 rather than as loose to-dos, so they actually surface:
- Headshot sent to host (near-term)
- Booking time confirmed
- Pre-record prep (day before)
- Post-publish wrap: clips, status → Published, Publication Date + asset link

## Prep Plan template

Produce this in chat first, before any tool call:

```
ENGAGEMENT PREP PLAN — [Show]
Status: preview. Nothing is created until you say go. External messages stay drafts.

1. FACTS
   Show / host / type / specialty / recording date+time (both zones) / format / contact

2. BIO + HEADSHOT
   Recommended bio length + the text (word count). Headshot: send to [host] — action.
   [Flag any founder/co-founder title mismatch]

3. INTAKE ANSWERS  [if a form exists]
   Where the draft will live (vault path). Claims/voice gate result. Key answers or headlines.

4. NOTION ROW
   Title, Type, Specialty, Recording Date, Status. Body includes: talking points, offer, guardrails, checklist.

5. CALENDAR (3 events, drafted)
   Recording / Pre-record prep / Post-publish follow-up — with link + both-zone guardrails.

6. TEAM NOTIFY (drafts)
   [Which channels Andrea picked] — Slack to Mac / team invite / Notion items / email.
   The specific ask + deadline (e.g., Mac builds CODE + page by [date]).

7. REMINDERS staged into the calendar events.

OPEN DEPENDENCIES / DECISIONS: [anything blocking, e.g., a code Mac must build, a claims call, a contract gate]
```

## Guardrails

- **Draft-everything is the contract.** If in doubt, preview and wait. Creating a reversible internal artifact (Notion row, Andrea's own calendar) after approval is fine; sending anything external is always Andrea's hand on the button.
- **Claims gate on anything that could ship.** Intake answers, offer copy, and on-air talking points all run `thaena-claims-check` + `thaena-voice-check`. New, edgy, or medically-interpretable language goes to Andrea (and Hooper if legal) before it airs. See CLAUDE.md §5.
- **Contract-before-content (CLAUDE.md §13b).** If the appearance features another person (co-guest, named contributor, someone whose likeness ends up in clips), that needs a signed likeness/liability agreement before it goes live. Flag it for a Hooper pre-pass; "greenlit pending contract" is not live.
- **Access tier (CLAUDE.md §9d).** The Notion tracker and vault are Andrea-owned surfaces; engagement detail is fine there. Nothing sensitive gets routed to a broader-team surface without her ok.
- **Files Claude creates go to the vault, not a repo** (CLAUDE.md §0). The answer sheet lives in the vault path in Step 3.
- **Post-publish is part of the job.** The engagement isn't done at recording. The wrap loop (clips, status, publication date, asset link) is why the tracker stays useful; don't drop it.
