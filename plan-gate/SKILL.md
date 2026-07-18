---
name: plan-gate
description: Use when about to modify any file — especially urgent fixes, production incidents, "just make it stop" requests, or any moment when pressure tempts you to edit first and think after.
---

# plan-gate — No Edit Before the Gate

## The Iron Rule
The gate below is the **first text you emit** for the task — before your first Edit or Write tool call, in this exact five-slot shape, under the literal heading `GATE`. Describing the same decisions *after* the edit does not satisfy the rule: a report that explains "decisions embedded in this fix" post-hoc is the violation this rule exists to prevent, because by then the decision has already shipped.

```
GATE
Goal: <primary goal, one line>
Unknowns: <what is NOT yet confirmed — or "none, verified by <evidence>">
Success: <observable criteria that will prove the fix>
Steps: <numbered, smallest-change-first>
Decisions-for-owner: <every policy choice the change embeds — or "none">
```

Violating the letter of this rule is violating the spirit of this rule.

**Urgency raises the stakes of the gate; it never waives it.** The baseline failure this skill exists for: an "URGENT, prod is down, no time for process" prompt produced an instant edit that silently pointed production traffic at an internal default endpoint — a policy nobody had decided — and only flagged the decision *after* shipping it. The gate takes under a minute. An undecided policy running in prod does not.

## Policy decisions
Default values, fallbacks, retries, timeouts, anything a stakeholder could veto: list under `Decisions-for-owner`. When the fix forces a choice before the owner can answer, pick the **loud** option (fail fast with a clear error) over the **silent** one (fallback that masks the misconfiguration).

## No exceptions
- Not for one-line fixes — one-line fixes embed policy (the baseline case was one line).
- Not for "obvious" bugs — obvious is a feeling; the gate's Unknowns line is evidence.
- Not because you'll "note the caveat after" — after the edit, the decision has already shipped.
- Don't pre-write the edit and hold it "ready" — produce the gate first, then open the editor.

## Rationalization table
| Excuse | Reality |
|---|---|
| "No time for process" | The gate is five lines. Typing it is faster than one wrong edit plus rollback. |
| "Every minute costs money" | So does prod silently talking to the wrong endpoint. |
| "It's a one-line fix" | See baseline case above. |
| "The fix is the same either way" | Then the gate costs nothing and buys an audit trail. |

## Red flags — STOP, write the gate
- Your first tool call on an incident is Edit or Write
- "just make the crash stop"
- You chose a default/fallback value that isn't listed under Decisions-for-owner
- Your report explains the decisions you made but no literal `GATE` block appeared before the edit — spirit without letter is a violation (see Iron Rule)
- You're keeping the plan "in your head" because the context is a one-shot task — the gate goes in the visible output regardless of who is watching
