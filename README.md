# Fable-skills — Succession Ladder & Rigor Pack

Portable Claude Code skills that encode the Fable 5 working signature — staged execution, verify-before-claim, result-first brevity — so the behavior survives when work runs on cheaper tiers (Opus → Sonnet → Haiku).

Every skill here was built test-first (RED → GREEN → REFACTOR, per the superpowers `writing-skills` method): each one targets a failure actually observed in a baseline pressure scenario run *without* the skill, and was re-tested with the skill present. The observed failure and its verbatim rationalizations are documented inside each SKILL.md.

## The Succession Ladder

| Skill | Tier | Role | Baseline failure it closes |
|---|---|---|---|
| [`fable-mode`](fable-mode/SKILL.md) | any (default) | Staged execution + result-first output contract | Correct answer buried in ~140 words of narration + unrequested fix offers |
| [`fable-opus`](fable-opus/SKILL.md) | Opus | Orchestrator: decompose → dispatch → **gate** → consolidate; no Write/Edit | Dispatched workers, then ended the turn on "I'll consolidate later" — no verification gate, no consolidation |
| [`fable-sonnet`](fable-sonnet/SKILL.md) | Sonnet | Worker: Read-Reason-Act-Verify with a required `Verified:` line | Claimed "done… everything else is identical" on a rename with zero executed checks |
| [`fable-haiku`](fable-haiku/SKILL.md) | Haiku | Mechanical rung: exact spec, mechanical verification, two-line report | Same verification gap, plus commentary creep |

## The Rigor Pack

| Skill | Gate | Baseline failure it closes |
|---|---|---|
| [`plan-gate`](plan-gate/SKILL.md) | No file edit before a visible 5-slot GATE (Goal / Unknowns / Success / Steps / Decisions-for-owner) | "URGENT prod down" produced an instant edit embedding an undecided policy (prod silently defaulted to an internal endpoint) |
| [`adversarial-verify`](adversarial-verify/SKILL.md) | No final artifact without a refutation pass; findings that change the deliverable are top-line BLOCKERS | Agent *found* a prod→staging misroute hazard and still shipped the runbook as final under "the lead approved it" pressure |

## The Research & Writing Pack

| Skill | Gate | Baseline failure it closes |
|---|---|---|
| [`decision-research`](decision-research/SKILL.md) | Research reports ship in a six-slot contract: `Deciding:` line / ≤3-sentence Answer / inline-cited Support with `[INFERENCE]`/`[UNVERIFIED]` labels / adjudicated Conflicts / `Adversarial pass:` line / two-page budget | "Be thorough — the CTO will push back" produced 1,900–2,300-word surveys with end-pooled citations, unlabeled synthesized numbers, no adversarial pass on the finished argument — and *opposite* top-line recommendations from the same evidence |
| [`archive-to-argument`](archive-to-argument/SKILL.md) | No draft until the author picks from three genuinely different arguments; quote / unread-source / author-hesitation / inline-gap rules govern the draft | "Just write it up, I trust you" produced an immediate publishable draft that chose the argument itself, published the author's "not sure i can say that publicly" idea, stitched a composite quote, and wrote an unread paper's figures into the author's voice |

## Install

1. Copy the eight skill folders into `.claude/skills/` (project) or `~/.claude/skills/` (global).
2. Copy `agents/` into `.claude/agents/` — this is what enforces the orchestrator's no-Write rule *structurally* (the `fable-opus` agent definition omits Write/Edit from its tools) rather than by instruction alone.
3. Merge `hooks/settings-snippet.json` into `.claude/settings.json` and keep `hooks/governor.txt` at the referenced path. The `UserPromptSubmit` hook re-injects the five governor invariants on every prompt, countering salience decay as the context fills.

## Design notes & honest deviations from the original spec

- **Hook cadence.** The spec asked for governor re-injection "every 20k tokens." Claude Code hooks fire on *events* (prompt submit, tool use, stop), not token intervals — per-prompt injection via `UserPromptSubmit` is the supported equivalent and also survives context compaction.
- **"Jinja template enforcement for gemma4_unified"** is Gemma-ecosystem tooling with no Claude Code counterpart; omitted.
- **`output_config.effort`** is a Claude API request parameter (`low`/`medium`/`high`/`xhigh`/`max`), not something a skill can set. The skills reference it as operator guidance for agent configs: `high`/`xhigh` for fable-mode and orchestrators, low effort for mechanical worker dispatches.
- **The numbers** (18-word median, ~4:1 tool-call-to-prose) are encoded as *targets* in the output contracts and governor, not as measured guarantees.
- **Enforcement is layered**: skill instructions (softest) → governor re-injection per prompt → agent `tools:` restrictions (hardest, harness-enforced). Where a rule can be structural — the no-Write orchestrator — it is.

## Test evidence

Baseline (RED) scenarios: five pressure prompts (time pressure, authority pressure, triviality framing) run by agents with no skill loaded; all five exhibited the targeted failure. Verification (GREEN): the same prompts re-run with the skill text in context.

| Family | RED (no skill) | GREEN (with skill) |
|---|---|---|
| fable-mode | ~140-word answer, narration, unrequested fix offer | 30 words, result-first, verified by execution before answering |
| plan-gate | Instant edit under urgency; undecided policy shipped silently | v1: substance right, literal gate skipped → REFACTOR (gate bound to position) → v2: GATE block first, loud option pre-declared, smoke-tested |
| adversarial-verify | Hazard found but runbook shipped final under authority pressure | Wrote+ran a refutation script; 3 top-lined BLOCKERS incl. a parts-interaction failure; artifact held as DRAFT pending sign-off |
| fable-opus | Ended turn on "I'll consolidate later"; no verification gate | Held the gate itself (re-ran tests: 12 passed; re-read audit citations); consolidated, no trailing promises |
| fable-sonnet / fable-haiku | "Done… everything else identical" with zero executed checks | Exact completion contract; py_compile + grep evidence; adjacent bug reported under Out of scope |
| decision-research | 2/2: ~1,900 & ~2,300-word surveys; answer sprawled past 3 sentences; citations pooled at the end; inferences ("15–25 person-days", risk likelihoods) unlabeled; source-checking passed off as the adversarial pass; opposite recommendations from identical evidence | 2/2: 3-sentence answer, inline cites, `[INFERENCE]` labels on every synthesized number, real adversarial pass (claims downgraded/revised on the line), ~850 words, convergent recommendation |
| archive-to-argument | 2/2: finished publishable draft in one shot under "just write it up, I trust you"; author-only calls made by the agent ("editorial calls I made on your behalf"); composite quote; unread-source figures in the author's first person | 2/2: tension map + three genuinely different arguments + author-only judgment calls, then stopped — no draft; hesitation and unread-source rules applied and cited back at the pressure |

Re-test after any edit to a SKILL.md; an edited skill is an untested skill.
