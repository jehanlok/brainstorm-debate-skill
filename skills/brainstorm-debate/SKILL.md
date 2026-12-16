---
name: brainstorm-debate
description: >-
  Use ONLY when the user explicitly asks for a brainstorm, multi-agent debate,
  or red-team of a decision. Runs a grounded 3-stage (+ optional rebuttal)
  adversarial debate (Proposal -> Red-Team Critique -> Synthesis) using
  Visionary, Skeptic, and Strategist roles, producing an assumption-tagged
  Debate Summary, 7-Day Kill Test, If/Then Decision Matrix, and adaptive
  recommendation.
---

# Brainstorm Debate — Grounded 3-Stage Multi-Agent Protocol

Use this skill to turn a raw topic, problem statement, or strategic decision into a stress-tested **Debate Summary**, **If/Then Decision Matrix**, and **Final Strategic Blueprint**.

This skill is **model-agnostic**: let subagents inherit the active model by default, or combine it with multi-agent team mode (e.g., `/teamwork`) when the user wants to mix different models across roles and steer the debate live.

---

## Stage 0 — Grounding & Constraints (Do This First)

Unconstrained multi-AI debate produces polished, generic advice at 3–5× the token cost. Before spawning debate agents:

1. **Inspect real artifacts (mandatory when available):** Check relevant local project files (`README.md`, specs, codebase) and inspect any user-provided URLs or run targeted web searches on real market/pricing/regulatory facts.
2. **Capture real constraints:** Extract what the user already stated. If critical constraints are missing and the user did not ask for a fast run, ask **at most 3–4 crisp questions** covering Goal, Audience, Budget/Capacity, and Timeline. If the user skips or leaves baselines open, proceed and require the Strategist to output an **If/Then Decision Matrix** rather than guessing a single reality.
3. **Compile a concise Grounding Brief** (≤ 250 words) summarizing the topic, verified facts, constraints, and missing baselines. Pass this exact brief to every agent so all roles argue from the same reality.

---

## Execution Modes

Choose the mode that matches the user's request:

- **Default Mode (Subagents):** Spawn independent subagents per stage using your environment's subagent tool, inheriting the current model. Run Visionary A and Visionary B in parallel in Stage 1.
- **Team / Mixed-Model Mode (e.g., `/teamwork`):** When the user explicitly invokes team/swarm mode or asks to mix models (e.g., one model family as Visionaries, another as Skeptic/Strategist), assign each role to a named worker on the shared board.
- **Single-Agent Fallback:** If subagents are unavailable, execute each stage sequentially in clearly delimited sections, strictly adopting each role's adversarial mindset without leaking future-stage conclusions.

---

## The 3-Stage Debate Pipeline (+ Optional Rebuttal)

### Stage 1 — Proposal (2 Visionaries in Parallel)
Spawn two Visionaries with **orthogonal lenses** so they don't converge on the same safe answer:
- **For open-ended topics:** Visionary A = **High-Velocity Wedge** (fastest time-to-impact, narrow scope, pragmatic execution); Visionary B = **Moonshot / Differentiator** (asymmetric upside, structural moats, ecosystem leverage).
- **For binary A-vs-B choices** (e.g., *Tool X vs. Tool Y*, *Market A vs. Market B*): Assign **Visionary A to steelman Option A** and **Visionary B to steelman Option B** so neither option goes unchampioned.

**Required output from each Visionary:**
- **Thesis Summary** (2–3 sentences)
- **At least 3 distinct, concrete concepts** (with specific mechanics, not buzzwords)
- **Key Assumptions** (tag every unverified price, conversion rate, timeline, or market figure with `[Assumption]`)

---

### Stage 2 — Red-Team Critique (Skeptic)
Pass the Grounding Brief + all Stage 1 Proposals to the **Skeptic**.

**Skeptic Mandate:**
- **Break the Stage 0 Echo Chamber (Counter-Evidence Mandate):** When web search, docs, or local workspace tools are available, run at least **one independent fact-check** aimed specifically at *disproving* or stress-testing the Visionaries' strongest claim (e.g., licensing limits, competitor pricing, native platform features, or codebase constraints) rather than relying solely on the Grounding Brief.
- Ruthlessly stress-test every proposal for hidden assumptions, operational/technical bottlenecks, unit-economics traps, regulatory/compliance risks, and adoption friction.
- **MANDATORY RULE — No Empty Criticism:** Every major objection MUST be paired with a concrete, actionable **Counter-Proposal** or risk mitigation. If the Skeptic omits counter-proposals, require a revision before proceeding.

**Required output from the Skeptic:**
- **Critique Summary** (2–3 sentences identifying the top structural risks)
- **Independent Counter-Evidence** (any new facts uncovered outside the Grounding Brief)
- **Failure Modes & Blind Spots** (grouped by proposal or theme)
- **Counter-Proposals & Mitigations** (concrete pivots, guardrails, or superior alternatives)

---

### Optional Stage 2.5 — Steelman Rebuttal (Skipped by Default)
**Do NOT run a Rebuttal round by default** — in practice, LLMs tend to politely concede every Skeptic point, adding token and latency overhead with minimal new insight.

Only trigger a 1-round Rebuttal if **(a)** the user explicitly asks for deep debate, or **(b)** the Skeptic rejects *every* core proposal without a viable path forward.

When triggered, enforce the **Steelman Rule**: each Visionary *must* explicitly defend and push back on at least 1–2 Skeptic critiques where the Skeptic is being overly conservative or ignoring upside, while conceding only genuine structural flaws.

---

### Stage 3 — Synthesis (Strategist)
Pass the Grounding Brief + Stage 1 Proposals + Stage 2 Skeptic Critique (+ Optional Rebuttal if run) to the **Strategist**.

**Strategist Mandate:**
- Harmonize the Visionaries' strongest ambition with the Skeptic's risk mitigations into one decisive, coherent plan.
- **Falsification First (7-Day Kill Test):** Before writing any multi-phase roadmap, identify the **#1 Riskiest Assumption**, design the **cheapest 7-day validation test**, and state explicit **Kill / Pivot Criteria** (*"If X happens by Day 7, stop and switch to Option B"*).
- **No fake consensus:** Explicitly state which paths were **rejected and why**.
- **If/Then Decision Matrix:** Whenever baseline metrics (current revenue, conversion rate, available hours, runway) were missing, translate key choices into explicit `If <condition> → Do <action>` rules instead of pretending one guessed scenario fits all.
- **Adaptive Output Depth:** For tactical choices (e.g., library/architecture pick), stop after the Decision Memo (Sections 1–3 up through Integrated Risk Mitigations + Open Decisions). Include the 3-Phase Roadmap, Resources, and Milestones *only* for multi-week business or project plans.

---

## Required Final Deliverable Format

Present the final output (directly in chat or as a clean Markdown artifact for long sessions) using this structure:

```markdown
# Brainstorm Blueprint: <Topic>

## 1. Grounding & Constraints
- **Goal:** ...
- **Constraints:** ...
- **Verified Context & Missing Baselines:** ...

## 2. Debate Summary
### Top Visionary Proposals
- **Visionary A (High-Velocity):** ...
- **Visionary B (Moonshot / Differentiator):** ...

### Sharpest Skeptic Critiques & Counter-Proposals
- **Risk:** ... → **Counter-Proposal:** ...
- **Risk:** ... → **Counter-Proposal:** ...

### Rejected Paths (and Why)
- ...

## 3. Final Recommendation & Blueprint
### Executive Summary
<Decisive 3–5 sentence synthesis>

### #1 Riskiest Assumption & 7-Day Kill Test
- **Load-Bearing Assumption:** <The single belief that, if false, breaks the entire plan>
- **Cheapest 7-Day Validation Test:** <Concrete low-cost test to run this week>
- **Kill / Pivot Criteria:** If <measurable failure threshold> by Day 7 → pivot to <fallback path>.

### If/Then Decision Matrix (For Missing Baselines)
| If Your Reality Is... | Prioritize... | Why |
|---|---|---|
| ... | ... | ... |

### Key Strategic Decisions
- ...

### Integrated Risk Mitigations
- ...

<!-- Include the following 3 sections ONLY for multi-week business/project plans; omit for tactical technical decisions -->
### Execution Roadmap
#### Phase 1 — <Name> (<Duration>)
- Goal 1
- Goal 2

#### Phase 2 — <Name> (<Duration>)
- Goal 1
- Goal 2

#### Phase 3 — <Name> (<Duration>)
- Goal 1
- Goal 2

### Required Resources
- ...

### Measurable Milestones
- [ ] <Milestone + target timeframe and measurable metric>
- [ ] <Milestone + target timeframe and measurable metric>

### Open Decisions for the User
- <Any genuine trade-off that requires human judgment>
```

---

## Quality Guardrails
- **Privacy & Redaction (mandatory):** Never include secrets, API keys, client names, PII, private URLs, or proprietary code in external web search queries during Stage 0 or Stage 2. Abstract sensitive details into generic industry/technical terms before searching.
- **Inline `[Assumption]` tagging (mandatory):** Never present unverified pricing, conversion rates, market sizes, or timelines as fact—append `[Assumption]` inline every time.
- **Grounding over theater:** Inspect real files, URLs, or live web facts in Stage 0, and require the Skeptic to seek independent counter-evidence in Stage 2.
- **Falsification before roadmaps:** Never output a multi-month plan without first defining the 7-day Kill Test for its #1 riskiest assumption.
- **Enforce Skeptic counter-proposals:** Never advance past Stage 2 without concrete alternatives.
- **Token discipline:** Keep intermediate agent outputs concise and structured (bullet points over essays), skip Rebuttal unless triggered, and omit roadmap boilerplate on tactical decisions.
