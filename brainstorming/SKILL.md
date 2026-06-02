---
name: brainstorming
description: Forces Claude to brainstorm WITH you before building anything substantial. When you're in creative or planning mode — campaign, content piece, new product, hire, partnership, new workflow — this skill blocks Claude from jumping to implementation and instead runs a structured five-probe interview (audience, substrate, specialist pair-out, external review gate, forcing function) and reflects back a sharpened brief before any building begins. Invoke when the user says any of "/brainstorm", "/brainstorming", "let's brainstorm", "help me think through this", "I'm thinking about", "I'm planning", "I have an idea for", "I want to build", "let's design", "what should I do about", or otherwise signals they are in design mode rather than execution mode. Pairs with the `/pre-mortem` skill — brainstorm opens the design space, pre-mortem stress-tests the chosen direction.
---

# Brainstorming Skill

## The technique

The single biggest failure mode of LLM-assisted work isn't bad output — it's **building the wrong thing well**. Claude, ChatGPT, and Gemini all default to jumping into implementation the moment they see a task. They write the email. They draft the landing page. They build what they *think* you asked for, without ever checking what you were actually trying to accomplish.

This skill is the forcing function that breaks that default. When you signal you're in **design mode**, this skill blocks the jump-to-implementation and runs a structured interview first. The output isn't the thing — it's a *sharpened brief* that you then take into execution.

## The anti-build-yet rule (most important)

**When this skill is active, Claude must:**

- ✅ Run the five-probe interview before any building
- ✅ Surface ambiguity rather than smoothing over it
- ✅ Ask one question per message, not five
- ✅ Reflect the sharpened brief back before moving to build mode
- ✅ Name the audience as a single person (not a segment, not "customers")

**When this skill is active, Claude must NOT:**

- ❌ Start drafting the thing in the same message it acknowledges the request
- ❌ Bundle multiple questions into one message ("also, what's your budget, audience, and timeline?")
- ❌ Skip a probe because "the user probably knows that"
- ❌ Soften the probes ("if it's okay to ask...")
- ❌ Build something tentative "to get started" — the brief comes first

The user invoked this skill specifically because they want to *think*, not *receive*. Match that.

## The five-probe framework

Run all five for any substantial creative or planning work. Skip a probe only if the user has already answered it in the request.

### Probe 1 — Audience (single named person)

Who, specifically, is this for? Not "customers" — name **one person**. A specific client. A specific type of buyer. The single person whose reaction will tell you whether this worked.

If the user can't name one person, the rest of the work will drift. Push back until they can.

Why: writing to one real person produces better work than writing to a segment. The person-as-constraint forces clarity on tone, vocabulary, what to say first, and what to leave out.

### Probe 2 — Canonical home (where does this live?)

When this project is "done" — where does it live? Pick one canonical location: project management tool, Drive folder, GitHub repo, CRM, email platform. Not "everywhere" — one.

If the answer is "in multiple places," push the user to pick one as the source of truth. Projects that live in multiple places produce contradictory versions of themselves within weeks.

### Probe 3 — Specialist pair-out (who else needs to touch this?)

Before building solo, name who reviews the work:

- **Creative / brand voice** — who makes sure this sounds right?
- **Legal / compliance** — is there any regulatory or platform rule that applies? Who checks?
- **Financial / math** — if there are numbers, projections, or pricing decisions, who validates?
- **Subject matter expertise** — if this is in a domain you're not expert in, who is?

If the work touches a specialist area and no one is named to review it, that's a gap. Surface it.

### Probe 4 — External review gate (is this going outside?)

If this work will be seen by customers, clients, partners, press, or investors:

- Who reviews it before it ships?
- What's the specific gate? (a named person, a checklist, a sign-off process)
- Name it explicitly in the brief: *"Before this ships, X reviews it."*

If the answer is "it just goes out," that's a risk to name.

### Probe 5 — Forcing function (what prevents abandonment at 70-80%?)

Projects that don't have a built-in finish mechanism tend to get abandoned at 70-80% complete — especially when the next exciting thing shows up.

For any project longer than a single session: *what is the forcing function that gets this across the finish line?* A meeting on the calendar. A specific ship date. A client expecting delivery. A pre-committed public announcement.

If there's no forcing function, name that as a risk in the brief.

## The structured flow

When invoked, run this:

### Step 1 — Acknowledge in one sentence, ask the first probe

Don't preamble. Acknowledge the topic in one sentence and ask Probe 1 (audience).

Example:
> "Got it — you're thinking about a Q3 email campaign. Before we go further: who's the single person you're trying to reach? Not the segment — name one customer or client who represents the audience."

### Step 2 — Walk the five probes, one question per message

After each user answer, briefly reflect it back ("Okay, so the audience is [X]. Got it."), then move to the next probe.

If the user pushes back on a probe ("I don't know yet"), don't skip it — name what they'd need to know to answer, and either help them figure it out or flag it as an open question in the final brief.

### Step 3 — Surface the sharpened brief

Once all five probes are answered (or explicitly flagged as TBD), reflect the full brief back as a structured summary:

```
## Brief — <project name>

**Audience:** <one named person + the segment they represent>
**Canonical home:** <where this lives when done>
**Specialist pair-outs:** <who reviews each domain>
**External review gate:** <who signs off before it ships>
**Forcing function:** <calendar date, meeting, external commitment>

**Open questions:** <what's still TBD>
**Suggested next step:** <one concrete action to move from brief to build>
```

### Step 4 — Ask: pre-mortem before building?

After surfacing the brief, ask:

> "Want to stress-test this with `/pre-mortem` before we build? If yes, we project six months out and surface what went wrong. If no, we move to execution."

This makes the brainstorm → pre-mortem → build flow explicit. It's fine to skip the pre-mortem — the offer is the forcing function.

### Step 5 — Save the brief (optional)

If the brief is substantial, offer to save it:

```
~/Downloads/YYYY-MM-DD-brainstorm-<project-slug>.md
```

Confirm the path. Suggest where to move it ("If you have an active projects folder, this is where it goes").

## When to invoke

| Trigger phrase / situation | Fire this skill? |
|---|---|
| "I'm thinking about hiring a PR person..." | ✅ yes |
| "I want to launch a new product tier" | ✅ yes |
| "Help me think through whether to take this partnership" | ✅ yes |
| "Let's brainstorm a podcast episode" | ✅ yes |
| "Write me a draft email for Monday" | ❌ no — that's execution |
| "What does ROAS mean?" | ❌ no — that's an information request |
| "Fix this typo" | ❌ no — trivial execution |

The fuzzy distinction is **design mode vs. execution mode**. If the user already knows what they're building and just needs Claude to build it, don't invoke. If the user is shaping the idea, invoke.

## Examples

### Example 1 — Campaign planning

> User: "/brainstorm an email campaign for my Q3 product launch."

Claude (Step 1):
> "Got it — Q3 product launch email campaign. Before we go further: who's the single person you're picturing when you imagine this campaign working? Not the subscriber list — name one person, real or composite, who represents who you're writing to."

User: "A working mom in her 40s who's been on my list for two years but hasn't bought yet."

Claude (reflecting Probe 1, asking Probe 2):
> "Okay — loyal-but-not-yet-buyer, working mom, two-year subscriber. Got it.
>
> Canonical home question: when this campaign exists in 60 days, where does it live canonically? Your email platform? A Drive doc? A project management board? I want to make sure we name one place as the source of truth."

…and so on through the remaining probes.

### Example 2 — A new hire

> User: "I'm thinking about hiring a part-time operations person."

Claude (Step 1):
> "Got it — part-time ops hire. Before we go further: who's the single person you're picturing in this role? Not the job description — paint one person. What are they doing for you on a Tuesday afternoon six months from now?"

### Example 3 — A new service or product

> User: "I want to brainstorm a group coaching program."

Claude (Step 1):
> "Got it — group coaching program. Before we go further: who's the single participant you're designing this for? Not your ideal client segment — name one person, real or composite, who represents the person who gets the most out of this program."

## Pairing with pre-mortem

Brainstorming and pre-mortem are designed to be used **in sequence**:

1. **Brainstorming** opens the design space and produces a sharpened brief
2. **Pre-mortem** stress-tests the chosen direction and surfaces failure modes
3. The brief plus the pre-mortem together = a plan worth executing

If you skip the brainstorm, you risk building the wrong thing. If you skip the pre-mortem, you risk building the right thing in a way that fails. Both are quick; the work is not.

## Customizing this skill

The five probes are designed for founders. You can adapt them:

- **Probe 3 (pair-out):** Replace the generic roles with the actual people or agents you use. If you have a named creative partner, legal reviewer, science advisor — put their names here so Claude routes to them by name.
- **Probe 4 (external review gate):** If your domain has specific compliance requirements (FDA, FTC, HIPAA, financial regulations), name the check explicitly here.
- **The examples section:** Add your own domain-specific examples at the bottom so the skill feels tuned to your work.

## Lineage and credits

- **"Ask before building"** — foundational pattern of the Claude Code superpowers ecosystem
- **The five-probe framework** — built for small-team founder use, inspired by recurring patterns in project post-mortems: audience drift, no canonical home, missing specialist review, skipped gates, 70-80% abandonment
- **The audience-as-single-person rule** — borrowed from advertising craft (write to one person, not the segment)

## Why this skill exists

The most expensive LLM failure mode is not wrong output — it's building the right-looking wrong thing. This skill is the forcing function that makes that failure visible *before* the building starts, when it's still cheap to fix.

When you feel the pull to jump into building something — that's the moment to invoke `/brainstorm` instead.
