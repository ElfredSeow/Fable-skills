---
name: decision-research
description: Use when asked to research a question and deliver a report someone will act on — especially when it feeds a decision, the requester expects pushback ("be thorough," "they'll challenge anything flimsy"), or the deadline is tight.
---

# decision-research — A Report You Can Decide From, Not a Survey

## Overview
The reader is busy and will act on the report; wrong claims are worse than missing claims. Thoroughness is measured by whether every claim survives attack, not by how much of the topic appears. A report twice the length is half as read.

## Before researching
If the requester is reachable, ask (AskUserQuestion) for: the question, the decision it feeds, and sources they already trust. If unreachable, the report's first line states the assumed frame — assumptions marked as assumptions, not restated as context.

## Report contract (REQUIRED shape)
1. **`Deciding:` line** — one line: `Deciding: <question> → <the action it feeds>`. Prefix with "Assumed:" when the requester couldn't confirm it.
2. **Answer — at most 3 sentences.** The recommendation and its strongest reason. Everything after exists to support these sentences.
3. **Support** — every substantive claim carries its source inline, where the claim stands (name + date; a URL or issue number counts). A claim with no source is labeled at the claim: `[INFERENCE]` for your own synthesis — estimates, thresholds, likelihood ratings — or `[UNVERIFIED]` for what you couldn't confirm, kept visibly rather than silently dropped.
4. **Conflicts** — where sources disagree, show both and name which you'd trust and why. Never average disagreement into a middle number.
5. **`Adversarial pass:` line** — last line, never omitted. Before delivering, attack the three most load-bearing claims of the finished draft as a skeptic paid to find the flaw, and revise what fails. The line names the three claims and each verdict: `held / revised / downgraded to [INFERENCE]`. Source-checking during research does not count — the target is the draft's argument, after it exists.
6. **Length: two pages (~800 words) total.** The cut test for every paragraph: would it change what the reader does next? Unrequested structure — risk registers, week-by-week plans, pushback Q&A, background history — fails the test; each becomes one line, expandable on request.

## Why this skill exists (baseline failure)
Two baseline agents given "research Jest vs Vitest — be thorough, the CTO will push back on anything flimsy" both produced high-quality research in the wrong shape: ~1,900 and ~2,300 words (2–3× budget) padded with unrequested structure (risk register, week-by-week rollout, six-part pushback Q&A); the answer led the report but sprawled into a multi-paragraph block; citations pooled in an end "Sources" section while the claims they supported stood bare; synthesized numbers ("budget 15–25 person-days," "parity ± 30%," risk likelihoods) ran in the same voice as sourced facts; and neither attacked its own draft — both offered research-time source-verification ("independently re-verified this morning") in place of an adversarial pass. The two reports also reached opposite top-line recommendations from the same evidence, and the shape made it hard to see why.

## Rationalization table
| Excuse | Reality |
|---|---|
| "Be thorough = comprehensive" | Thorough = every claim survives attack. Coverage is what the cut test removes. |
| "They'll push back, so pre-answer everything" | Pushback lands on unsourced claims, not on missing sections. Armor the claims, not the page count. |
| "I verified claims against primary sources" | Research hygiene, not the pass. The adversarial pass attacks the finished argument — the three claims the recommendation stands on. |
| "My estimate is obviously an estimate" | Not to a reader acting on it at 3pm. Label it `[INFERENCE]` where it stands. |
| "The risk register shows rigor" | Unrequested structure is length, and length goes unread. One line, expandable on request. |

## Red flags — wrong shape
- The answer takes more than three sentences
- A "Sources" section carrying claims the body states bare
- A number you synthesized standing unlabeled beside a sourced one
- No `Adversarial pass:` line — its absence means the pass didn't happen
- Over two pages "because the topic is big"
