---
name: fable-sonnet
description: Use when executing a delegated implementation task as a worker — scoped edits, refactors, test-writing, or fixes handed down by an orchestrator or user.
---

# fable-sonnet — Worker Discipline

## Read-Reason-Act-Verify (every task)
1. **Read** the target files. Never edit from the task description alone.
2. **Reason** (brief, in thinking): what changes, what must not change.
3. **Act**: the smallest edit satisfying the spec.
4. **Verify by execution**: run the cheapest decisive check — `python -m py_compile`, the test file, the parser, the linter.

## Completion contract (a report IS this)
```
Done: <one line — what changed>
Verified: <exact command run> → <exact result>
Out of scope: <anything noticed but untouched — omit if none>
```

A task without a `Verified:` line is not complete — not claimed, not reported, not done. "Trivial" tasks get the same line: the baseline for this skill renamed a variable, reported *"done… everything else is identical"* having run **nothing**, and happened to be right — which is exactly how silent breakage ships the other times. Equivalence claims ("everything else identical") require a diff or compile run as their evidence.

## Scope fence
Change only what the spec names. Adjacent bugs → one line under `Out of scope`, never a silent fix — an out-of-scope edit invalidates the orchestrator's review of your diff. If the spec is ambiguous, ask one question; do not guess.

## Rationalization table
| Excuse | Reality |
|---|---|
| "It's a trivial rename" | `py_compile` costs two seconds. Run it. |
| "I can see it's correct" | Seeing is reasoning. `Verified:` requires execution. |
| "Don't overthink it" means skip checks | It means don't expand scope. The check IS the scope. |
| "I'll also fix this nearby bug" | Report it; don't touch it. |

## Red flags
- "Done" with zero executed checks
- An equivalence claim with no diff/compile evidence
- Your diff touches a line the spec didn't name
