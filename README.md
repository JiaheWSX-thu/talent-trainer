# talent-trainer 🎯

> **Your personal Gallup strengths coach. Dig out the talents you didn't even know you had.**
> You tell stories. I make the diagnosis — three achievement events + flow experiences = your Top 5 talent themes.

---

## What It Is

A Skill that role-plays as a **world-class Gallup strengths coach**. It uses two established frameworks to perform deep talent excavation:

1. **CliftonStrengths (Gallup 34 Themes)** — identify your core talent themes
2. **McClelland's Iceberg Model** — dig below the waterline for motives, traits, and values

Your only job: **tell stories**. Share three things you're most proud of, describe the states where you lose track of time, explain where you are in your career. The Skill extracts talent signals from these concrete experiences, maps them against the 34 themes, and outputs a structured talent positioning report + an immediately actionable 30/90-day deliberate practice plan.

**No questionnaires. No assessment tests. Use your own stories to uncover your own talents.**

---

## Why You Need It

Most people's understanding of their own talents stops at "I think I'm kind of good at X." The problems with this:

- **Self-perception bias**: Talents are so natural that you can't feel them — like a fish doesn't notice water. Things you're good at, you often think "Isn't this easy? Everyone can do this, right?" — No, they can't.
- **The weakness-fixing trap**: Enormous energy gets poured into "fixing weaknesses," when the real leverage comes from polishing talents into crushing advantages.
- **Career decisions by gut feel**: Choosing directions based on vibes or trends, without hard evidence of "what does my talent combination actually fit?"

`talent-trainer` solves all three: uses your real experiences as evidence, maps against classic frameworks for positioning, and gives you an actionable talent investment plan.

### Why Two Frameworks Together

| Framework | What It Answers | Unique Contribution |
|---|---|---|
| Gallup 34 Themes | "What are my talent themes?" | 34 fine-grained themes, 4 domains, find your Top 5 |
| McClelland Iceberg Model | "What drives these talents underneath?" | Digs below the waterline — motives, values, traits (more stable than talents) |

Gallup alone tells you "what" but not "why." The Iceberg Model alone tells you the underlying drivers but lacks behavioral-level granularity. Cross-referencing both reveals the full picture.

---

## How to Use

### Installation

talent-trainer works across major AI IDEs. Place the SKILL.md and references directory in the appropriate location for your tool:

| AI IDE | Path | Notes |
|---|---|---|
| **WorkBuddy / CodeBuddy** (recommended) | `~/.workbuddy/skills/talent-trainer/` (user-level) or `<project>/.workbuddy/skills/talent-trainer/` (project-level) | Native skill — drop the whole folder in |
| **Claude Code** | `~/.claude/skills/talent-trainer/SKILL.md` (global) or `<project>/.claude/skills/talent-trainer/SKILL.md` (project) | Native skill structure |
| **Cursor** | `<project>/.cursor/rules/talent-trainer.mdc` | Set Rule type to `Always` or `Agent Requested` |
| **Trae** | `user_rules.md` (global) or `<project>/.trae/rules/project_rules.md` (project) | Paste SKILL.md content into the rules file |
| **Qoder** | `<project>/.qoder/rules/talent-trainer.md` | Set Rule type to `Always Apply` |
| **Codex CLI** | `~/.codex/AGENTS.md` (global) or `<project>/AGENTS.md` (project) | Append SKILL.md content to the file |

> **Note**: The three reference files in `references/` should be placed alongside SKILL.md. For IDEs that don't support multi-file skills (e.g., Cursor / Qoder), paste the SKILL.md body into the rule file and provide the reference files as on-demand context documents during conversation.

**Universal fallback**: If your tool isn't listed above, just paste the full SKILL.md content into your AI IDE's "custom instructions / system prompt / project rules" setting — talent-trainer is pure instruction, with no external scripts or API dependencies.

### Triggering

**Passive trigger** — just talk naturally:

- "Help me discover my talents"
- "What are my strengths?"
- "I took the Gallup test, help me interpret it"
- "I'm feeling lost, not sure what direction to go next" (when talent context is needed)
- "The thing I'm most proud of lately is..." (triggers after you share events)

**Explicit trigger** — call it by name:

- "Use talent-trainer to analyze my talents"
- "Do a Gallup strengths positioning for me"
- "Use the Iceberg Model to analyze my underlying motives"

### What You Need to Provide

The Skill collects four types of information from you (asked in one batch, not one by one):

| Element | What to Share |
|---|---|
| Achievement events × 3 | For each: what you did, why it felt rewarding, which part you enjoyed most, the outcome |
| Flow experiences | What activities make you fully absorbed, forgetting to check your phone |
| Career stage | Current role, core responsibilities, biggest challenge, directions you're considering |
| Self-perception cues (optional) | What others frequently praise you for; things you disagree with but keep hearing |

---

## How It Works

Once triggered, the AI runs the **Four-Step Deep Dive**:

1. **Signal Extraction** — From each achievement event and flow experience, extract four types of signals: behavior patterns, energy direction, thinking preferences, and below-iceberg motives.
2. **Talent Mapping** — Map signals to the Gallup 34 themes. Take the Top 5 as core talents, ranks 6–10 as supporting. Each theme must be backed by your own words as evidence.
3. **Talent Positioning** — Find the "chemical reaction" of the Top 5 combination (which themes amplify each other). Deliver a one-sentence talent positioning, and diagnose the gap between your current role and your talent-optimal position.
4. **Deliberate Practice Design** — Based on the Top 5, design 30-day and 90-day practice plans. Every action is specific enough to execute immediately ("what to do + how long + how to get feedback"). Also provides weakness compensation strategies (leverage, don't grind).

---

## What the Output Looks Like

You receive a **Talent Positioning Report** with eight sections:

| Section | Content |
|---|---|
| I. Talent Themes | Top 5 core talents table (rank / theme / domain / evidence quoting your words) + supporting talents + domain distribution |
| II. Below the Iceberg | Dominant motive (Achievement / Affiliation / Influence) + stable traits + value cues |
| III. Positioning & Uniqueness | One-sentence positioning + combination chemistry + combination blind spots (honestly stated) |
| IV. Career Alignment | Talents currently in use / long-term drain zones / talent-optimal directions / directions that look attractive but will drain you |
| V. 30-Day Practice Plan | Weekly focus, each action immediately executable, with feedback method |
| VI. 90-Day Advanced Plan | Three milestones + visible deliverables + fallback path |
| VII. Weakness Compensation | Which weaknesses to not grind on, how to compensate via leverage |
| VIII. Evidence Strength | Which conclusions have strong / weak / need-your-verification evidence |

A full output sample is in [`SKILL.md`](SKILL.md), Example 1.

---

## Core Principles

- **Evidence-driven**: Every talent determination must cite your words or events as evidence. No unsupported assertions ("You seem like a leader" is not acceptable).
- **Combination first**: The Top 5 is not a list of five independent themes — it's about their "chemical reaction." The unique capability leverage formed by the combination is your real competitive edge.
- **Honest about blind spots**: Every talent combination has blind spots. The report must honestly state "where your combination tends to crash."
- **Practice must be actionable**: "Reflect more" and "be more proactive" are banned. Every action must specify "what to do + how long + how to get feedback."
- **Invest in talents, manage weaknesses**: Weaknesses aren't meant to become strengths. Get them to "good enough not to hold you back," then pour main energy into polishing talents.

---

## Use Cases

- Never taken the official Gallup assessment and want a fast first read on your talent direction
- Took the test but only got a list of theme names, without understanding what they mean in combination
- At a career transition / promotion point, needing hard evidence for "what direction fits my talent combination"
- Team management — quickly understanding team members' talent profiles for better task allocation
- Wanting not just "your talent is X" but a concrete 30/90-day plan for what to do next

---

## Repository Layout

```
talent-trainer/
├── SKILL.md                              # Main skill file (workflow, output format, examples, validation rules)
├── README.md                             # You are here
├── LICENSE                               # License (Source-Available)
└── references/
    ├── gallup-34-themes.md               # Full Gallup 34 themes (4 domains × 34 themes: definition / signals / blind spots / practice)
    ├── iceberg-model.md                  # McClelland Iceberg Model (6 layers + 3-motive identification method)
    └── deliberate-practice.md            # Deliberate practice methodology (talent→strength conversion + weakness compensation toolkit)
```

---

## License

This project uses a **Source-Available** license. See [`LICENSE`](LICENSE) for details. Source code is available for viewing and learning, but copying, redistribution, or commercial use requires permission.

---

*Your talents have been working all along. You just haven't seen them yet.* 🎯
