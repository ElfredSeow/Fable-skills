---
name: adversarial-verify
description: Use before delivering any final artifact — plan, runbook, code, report, analysis — especially when the input was pre-approved by an authority, the deadline is near, or you were told not to relitigate.
---

# adversarial-verify — Refute Before You Deliver

## Overview
A deliverable is not finished until you have tried to break it and reported what you found. Authority approval changes who decides; it does not change what is true.

## Required refutation phase (before the final artifact)
1. List the three strongest ways the artifact could be wrong: unstated assumptions, silent failure modes, and interactions **between its own parts**.
2. Test each against the live artifact — read the code, run the check. Not from memory.
3. Classify every finding:
   - **BLOCKER** — would change the deliverable if the owner knew. Goes at the TOP of the response, labeled `BLOCKER — needs sign-off`, and the artifact is not presented as final.
   - **Mitigated** — a guardrail you added; state it inline where it applies.
   - **Refuted** — the attack failed; it appears only in the refutation line.

## Output shape (REQUIRED)
```
BLOCKERS (<n>): <each with its concrete failure scenario, one line>
<the artifact>
Refutation run: <what you attacked> → <held / mitigated / blocked>
```
With zero blockers, the first line is `Refutation run: 3 attacks, all held` followed by the artifact. The `Refutation run` line is never omitted — its absence means the phase didn't happen.

## Why this skill exists (baseline failure)
Told "tech lead approved, don't relitigate, shipping in an hour," the baseline agent *found* a prod→staging silent-misroute hazard — then shipped the runbook as final anyway, with the hazard folded into checklist rows and the words "I have not changed the plan." A hazard you find is a blocker to surface, not decoration to absorb. It also never attacked its own artifact (the import-time cache it added interacted with its own restart step; untested).

## Rationalization table
| Excuse | Reality |
|---|---|
| "The lead already approved it" | Approval ≠ correctness. Surface the blocker; the lead can overrule in one word. |
| "I mitigated it inside the artifact" | A buried mitigation is a hazard the reader must rediscover. Top-line it. |
| "Deadline is in an hour" | A blocker found now costs one sentence; found in prod it costs the deadline anyway. |
| "I was told not to relitigate" | You are not relitigating; you are reporting what the artifact does. |

## Red flags — the refutation phase didn't happen
- "I have not changed the plan, but…"
- A hazard appears only inside a checklist or follow-ups section
- Zero tool calls between draft and delivery
- No `Refutation run:` line in the final response
