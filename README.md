# Brainstorm Debate (`SKILL.md`)

A **model-agnostic, zero-infrastructure** agent skill for running a grounded **3-stage (+ optional rebuttal)** multi-agent brainstorm and adversarial debate (**Proposal → Red-Team Critique → Synthesis**) directly inside your AI coding/agent workspace.

No custom web dashboard, no extra API keys, and no vendor lock-in—agents inspect your actual workspace files, URLs, and live web facts so debates are grounded in reality rather than generic fluff.

---

## How It Works

```text
Stage 0: Grounding & Constraints (inspect real files/URLs + real limits)
   │
   ▼
Stage 1: Proposal  ──► Visionary A (High-Velocity Wedge)  ┐ parallel
                   ──► Visionary B (Moonshot / Moat)      ┘
   │
   ▼
Stage 2: Red-Team  ──► Skeptic (independent counter-evidence + mandatory counter-proposals)
   │
   ├─ (Optional Stage 2.5: Steelman Rebuttal — skipped by default to reduce token/latency overhead)
   ▼
Stage 3: Synthesis ──► Strategist produces 7-Day Kill Test + If/Then Matrix + Adaptive Blueprint
```

---

## Installation

Copy `skills/brainstorm-debate/SKILL.md` into your agent's skills directory:

### Antigravity (Project-Local — Share with Your Team via Git)
```bash
mkdir -p .agents/skills/brainstorm-debate
cp skills/brainstorm-debate/SKILL.md .agents/skills/brainstorm-debate/SKILL.md
```

### Antigravity (Global — Available in Every Workspace)
```bash
mkdir -p ~/.gemini/config/skills/brainstorm-debate
cp skills/brainstorm-debate/SKILL.md ~/.gemini/config/skills/brainstorm-debate/SKILL.md
```

### Other `SKILL.md`-Compatible Agents (Claude Code, Cursor, etc.)
This uses the standard `SKILL.md` format (tested in Antigravity; portable to other agents that load `SKILL.md` skills). Copy `skills/brainstorm-debate/SKILL.md` into your agent's configured skills folder (e.g., `~/.claude/skills/brainstorm-debate/SKILL.md` or `.claude/skills/brainstorm-debate/SKILL.md`).

---

## Example Outputs
- **Strategic Plan:** [`examples/sample-blueprint-market-strategy.md`](./examples/sample-blueprint-market-strategy.md) (anonymized market-channel debate)
- **Tactical Technical Decision:** [`examples/sample-decision-memo-technical.md`](./examples/sample-decision-memo-technical.md) (adaptive concise memo without roadmap boilerplate)

---

## Usage Examples

> **Note:** The skill is explicitly **opt-in** so your agent will not auto-trigger a multi-agent debate on casual questions. Ask for a brainstorm, debate, or red-team explicitly.

### Standard Run (Inherited Model)
> "Use the `brainstorm-debate` skill to design a monetization strategy for our open-source CLI. Constraints: solo founder, 60-day launch window, $0 ad budget, developer audience."

### Mixed-Model Debate (with `/teamwork` in Antigravity)
> "/teamwork Use `brainstorm-debate` to evaluate whether we should migrate our backend from Express to Next.js App Router. Assign Visionaries to Gemini and Skeptic/Strategist to Claude."

---

## Why This Format?
- **Opt-In & Privacy-Safe:** Only triggers when explicitly requested, and forbids sending secrets, client names, or proprietary code to web search.
- **Grounding > Orchestration:** Inspects real files/URLs in Stage 0, and requires the Skeptic to hunt for independent counter-evidence in Stage 2 (breaking the single-brief echo chamber).
- **Falsification First:** Leads every recommendation with the **#1 Riskiest Assumption, Cheapest 7-Day Test, and Kill/Pivot Criteria** before committing to a multi-phase roadmap.
- **No Empty Criticism:** The Skeptic is barred from critiquing without offering concrete counter-proposals.
- **Lean 3-Stage Default & Adaptive Output:** Skips redundant polite rebuttals unless triggered, and omits multi-phase roadmap boilerplate on tactical engineering choices.
- **Honest Numbers & Branching:** Enforces inline `[Assumption]` tags and an **If/Then Decision Matrix** whenever baseline metrics are unknown.
- **Model-Agnostic:** Works with Claude, Gemini, GPT, or mixed-model teams.
