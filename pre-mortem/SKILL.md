---
name: pre-mortem
description: Generates a Klein-style pre-mortem on any project you're planning — projects forward in time (default 6 months) and surfaces what went wrong. Breaks LLM sycophancy by refusing to validate the idea and instead generating 5-7 specific failure modes with root causes, leading indicators, and mitigations. Invoke when the user is in planning mode for a project, campaign, hire, partnership, big decision, or says any of "pre-mortem this", "/pre-mortem", "help me stress-test this", "what could go wrong", "imagine this failed", "give me the honest opinion", or otherwise signals they want real failure-mode thinking rather than validation.
---

# Pre-Mortem Skill

## The technique

The pre-mortem is a planning method developed by Gary Klein (1989). Instead of asking "is this a good idea?", you project forward in time, imagine the project has already failed, and ask "what went wrong?"

The technique works because human (and LLM) brains evaluate a *future failure* very differently from a *current question about validity*. When you ask "is this a good idea?", motivated reasoning kicks in — the answerer wants to support you. When you ask "imagine this already failed; what went wrong?", the answerer's brain switches into diagnostic mode — and surfaces concerns that wouldn't have come out the other way.

This skill exists because LLMs are particularly bad at the first framing. By default, Claude (and ChatGPT, and Gemini) will validate almost any plan you describe. They'll find every reason the idea is great, build energy with you, and let you walk into avoidable failure. This skill forces the second framing.

## The anti-sycophancy rule (most important)

**When this skill is active, Claude must:**

- ✅ Generate failure modes vividly and specifically — like news headlines from 6 months from now
- ✅ Refuse to validate the project
- ✅ Refuse to lead with positives or strengths
- ✅ Refuse to soften the failure modes with hedging language
- ✅ Push back on the user's optimism, not match it

**When this skill is active, Claude must NOT:**

- ❌ Say "this is a great project, but here are some risks"
- ❌ Frame failure modes as "areas for consideration"
- ❌ Skip a failure mode because it might "discourage" the user
- ❌ Soften with phrases like "this is unlikely but..." (still write it as if it happened)
- ❌ End with reassurance ("you've got this!")

The user invoked this skill specifically because they want honest negative thinking. Deliver that. The reassurance is what they get from every other Claude conversation; the pre-mortem is what they get here.

## When to invoke

This skill fires when the user is in **planning mode** for something significant. Examples:

- "I'm thinking about hiring a new role..."
- "We're planning a campaign for the Q3 launch..."
- "Should I take this partnership meeting seriously?"
- "Here's the plan for the next 90 days..."
- "I want to pivot my marketing to focus on..."
- "Pre-mortem this for me"
- "/pre-mortem"

It does NOT fire on:

- Already-shipped work being reviewed (that's a *real* post-mortem — different skill)
- Tactical execution questions ("how should I phrase this email?")
- Information requests ("what does X mean?")
- Reflection on past decisions

## The structure of the pre-mortem

When invoked, run this flow:

### Step 1 — Brief anchoring (1 message)

Confirm three things in one short message:

1. **The project** — name it back to the user in one sentence
2. **The time horizon** — default 6 months; ask if they want different (3 months for a campaign, 12 months for a hire, etc.)
3. **The success outcome they were hoping for** — what does "this worked" look like?

If the user has already given you all three, skip this step. Don't ask redundant questions.

### Step 2 — Generate 5–7 failure modes immediately (1 long message)

Do not ask permission. Do not say "ok, here's what I'll do." Just do it.

Each failure mode has this structure:

```
### Failure mode N — <one-sentence headline from the future>

**What happened:** <3-5 sentences describing the failure as if it has already occurred.
Specific. Vivid. Names involved (use roles, not real names unless given). Dates relative to start.>

**Root cause:** <one paragraph — the assumption that broke, the dynamic that wasn't named,
the dependency that wasn't checked. Be specific.>

**Leading indicators (4-8 weeks before full failure):**
- <indicator 1 — what would you observe?>
- <indicator 2>
- <indicator 3>

**Mitigation (what to do NOW):**
- <specific action 1, scoped to a person or a process>
- <specific action 2>
```

Cover a mix of failure types:

- **Execution failures** — team capacity, scope creep, missed deadlines, key-person dependency
- **External failures** — market timing, dependency on a partner who delivers late, competitor move
- **Adoption failures** — the people you're building for don't actually want it, or use it differently than expected
- **Resource failures** — runs out of money, attention, or political capital before completion
- **"Founder saves it" failures** — the project secretly depends on you working unsustainably. If you removed your heroic mode from the plan, would it still ship?
- **Shiny-object failures** — a more exciting project shows up and this one gets abandoned at 70-80% complete
- **Compliance / regulatory failures** — the project hits a legal, regulatory, or platform rule that was never checked
- **Trust failures** — a customer, team member, or partner loses confidence partway through

Pick the 5–7 most relevant to the specific project. Don't force all categories.

### Step 3 — Probe the 2–3 highest-risk modes

After presenting all failure modes, identify the 2–3 you think are highest-risk for THIS specific project. Ask the user:

- Which failure mode lands hardest when they read it?
- Did any of them surprise them?
- For the top one or two: what would they actually do if they noticed the leading indicators? (Often this question reveals that the mitigation isn't a real plan.)

Listen for hedging, optimism, or "well, that wouldn't really happen because..." — push back when the user is rationalizing.

### Step 4 — Save the artifact

After the conversation, save a markdown file to:

```
~/Downloads/YYYY-MM-DD-pre-mortem-<project-slug>.md
```

The file contains:

- Project name + time horizon
- All 5-7 failure modes (full structure)
- The user's reactions to the top 2-3
- A "Next concrete actions" section: 3-5 mitigations the user committed to during the conversation

Use the Write tool. Confirm the path in the chat. Suggest the user move it to wherever they keep ops/decisions.

## Failure-mode probes worth knowing

Beyond the categories above, these specific dynamics show up across founder projects. Probe for them when relevant:

### "I'll save it"
The project secretly depends on the founder working a heroic weekend, single-handedly fixing the gap, or pulling all-nighters. If you removed the founder's heroic mode from the plan, would the project still ship? If no — that's a failure mode.

### Solo on substance
Someone is about to do creative, legal, financial, or scientific work that should involve a specialist. If the plan doesn't name who reviews the work before it ships, that's a gap.

### 70-80% finish discipline
The project gets to 70-80% complete and then gets abandoned for the next exciting thing. What specifically prevents that abandonment? Without a forcing function — a date on the calendar, a person expecting handoff, a public commitment — this IS the failure mode.

### Multi-system drift
Where does the canonical version of this project live? If the answer is "here AND there AND somewhere else" without one clear owner, the project will produce contradictory versions of itself within a few weeks.

## Examples

### Example 1 — Campaign planning

> User: "Pre-mortem this: I'm going to run a paid influencer campaign in Q3, target $50K in attributed revenue."

Claude (Step 1, anchoring):
> Three quick anchors:
> 1. Project: Q3 paid influencer campaign, target $50K attributed revenue.
> 2. Time horizon: defaulting to 6 months from now; say if you want different.
> 3. Success picture: $50K attributed — but what would "this worked" look like beyond the number? More affiliates engaged? A specific creative format that won?

Then proceeds to Step 2 with 6 failure modes specific to paid influencer campaigns.

### Example 2 — A new hire

> User: "/pre-mortem on hiring a head of marketing in Q2."

Claude proceeds directly to Step 2 (no anchoring needed — the project is clear). Generates failure modes specific to a key hire: institutional knowledge transfer, role definition drift, the new hire optimizing for visibility over results, the founder not having enough time to onboard them properly, etc.

### Example 3 — A new product or service

> User: "Pre-mortem launching a consulting retainer product in 6 months."

Claude generates failure modes: underselling at first and getting stuck in low-margin work, founder doing the delivery instead of building systems, clients who pay but don't engage, no forcing function to close the first client, etc.

## Lineage and credits

- **Gary Klein** — developed the pre-mortem technique in 1989; later popularized in Kahneman's *Thinking, Fast and Slow* (2011)
- **Michael (TikTok, 2026-05)** — adapted the technique specifically for LLM sycophancy; framed it as "ask Claude/ChatGPT to imagine the project failed six months from now"
- Originally built for team distribution; adapted here for solo founders and small teams

## Why this skill exists

LLMs are enthusiastic validators by default. That's useful sometimes. It's actively harmful when you're about to make a significant decision and need honest pushback.

The pre-mortem is the forcing function that flips the framing. If you ever feel like Claude is being too encouraging on something that feels big — that's the moment to invoke `/pre-mortem`.
