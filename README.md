# Founder Skills for Claude Code

Three slash commands for founders and small-business owners who use Claude Code. Built for the Regen Women's Group AI class, May 2026.

These are **skills** — small instruction files that change how Claude behaves when you invoke them. You install them once; they work in every Claude Code session after that.

---

## The three skills

### `/pre-mortem`
Generates a Klein-style pre-mortem on any project you're planning. Projects 6 months forward in time, imagines the project has already failed, and asks "what went wrong?" Breaks Claude's default sycophancy — instead of validating your plan, it generates 5–7 vivid failure modes with root causes, leading indicators, and concrete mitigations.

Use when: you're about to commit time, money, or team capacity to something. Especially useful before a hire, a campaign, a new product, a partnership, or a major workflow change.

### `/brainstorm`
Forces Claude to interview you before it builds anything. When you're in design mode — shaping an idea, planning a campaign, thinking about a hire — this skill runs a structured five-probe interview and reflects back a sharpened brief before any execution begins. Prevents the most expensive failure mode of LLM-assisted work: *building the wrong thing well*.

Use when: you're in planning or design mode and want to think before you build.

### `/finished`
A configurable end-of-session close ritual. On first run, interviews you about your setup (vault, GitHub, task tracker, etc.) and saves a personal config. Every subsequent run audits your open surfaces, captures what you shipped and committed to, flags uncommitted code changes, and writes a pickup prompt so next morning's session starts without re-deriving context.

Use when: you're done for the day and want to close cleanly without dropping anything.

---

## Install

### Prerequisites
- [Claude Code](https://claude.ai/code) installed (the CLI, not the web app)
- A terminal you're comfortable opening

### Steps

```bash
# 1. Clone this repo
git clone https://github.com/andreamcbeth/founder-skills.git ~/Code/founder-skills

# 2. Create the skills directory if it doesn't exist
mkdir -p ~/.claude/skills

# 3. Symlink each skill folder
ln -s ~/Code/founder-skills/pre-mortem ~/.claude/skills/pre-mortem
ln -s ~/Code/founder-skills/brainstorming ~/.claude/skills/brainstorming
ln -s ~/Code/founder-skills/finished ~/.claude/skills/finished

# 4. Test — open Claude Code and type:
/pre-mortem
```

Claude should acknowledge the skill and ask you what you're planning.

### To update later

```bash
cd ~/Code/founder-skills
git pull
```

That's it. The symlinks point to the repo, so updates propagate automatically.

---

## Customizing the skills

Each skill has a `SKILL.md` file with the full instructions. The files are plain markdown — open them in any editor.

**Things you might want to customize:**

- **`/brainstorming`** — The five probes reference generic roles (creative partner, legal reviewer, etc.). If you have named specialists or agents, replace those with your actual names.
- **`/finished`** — On first run, the skill interviews you about your setup. You don't need to edit the file — just answer the interview questions once. Your answers get saved to `~/.claude/session-close-config.md`.
- **`/pre-mortem`** — The failure-mode categories are universal, but you can add domain-specific ones at the bottom of the file (regulatory, platform-specific, industry-specific).

---

## What are skills, exactly?

Skills are markdown files that live in `~/.claude/skills/`. When you type `/skill-name` in Claude Code, Claude loads the SKILL.md file and follows the instructions in it for that conversation.

Think of them as reusable playbooks — you author the instructions once, and Claude executes them consistently every time you invoke the command.

The Claude Code superpowers ecosystem has many more skills. These three are the ones I use most and think transfer most cleanly to any founder's workflow.

---

## Built by

Andrea McBeth — founder of [Thaena](https://thaena.com), taught at the Regen Women's Group AI workshop, May 2026. Shared here for the group and anyone else who finds them useful.

The pre-mortem technique is Gary Klein's (1989), adapted for LLM sycophancy. The brainstorming framework is built on the "ask before building" pattern from the Claude Code superpowers ecosystem. The `/finished` ritual came from six months of noticing that the end of every session was where things fell through the cracks.

If you adapt these for your own domain, I'd love to hear what you changed.
