---
name: hundred-x-optimization
description: Run a delusional 100x target through three separated stages — exploration with no changes, independent verification against raw data, and implementation of only what passed — for any system, agent, game, product or process.
---

# 100x Delusional Prompt Optimization

Distilled from a public article on the "100x prompt" (Digital Life Kazik, 2026-12-08). The principle: the size of a target changes the level of thinking. A target set beyond what the current path can reach forces a rethink of the architecture — and of whether the work needs to exist at all.

## Fill the six blanks before running anything

- Identify the target object, the one measurable metric, the multiple, the resource that must not grow, the bottom line that must not break, and the raw evidence the run must read.
- Reject adjective metrics. Replace "better" or "more fun" with a counted number: adoption rate, human edit words, next-day returns, p99 latency, token cost, cycle time.
- Set the multiple beyond what the current path can deliver — 100x, cut by 90%, down to one tenth. A real final gain of 5–10x is a success; the multiple exists to change the thinking level, not to be hit literally.
- Use the fill-in sheet and exact prompt wording in TEMPLATE.md.

## Stage one — explore, with a hard no-change rule

- Run the exploration prompt against the real code, data, logs or records named in the evidence blank. Never explore from memory or a summary alone.
- Push the explorer to question everything: architecture, technology choices, process, and whether each piece of work needs to exist at all.
- Require every proposal to carry its evidence, estimated gain and verification method.
- Change nothing during exploration. A hallucinated direction that reaches production untested is the main failure this skill exists to prevent.
- Present a ranked proposal list, each entry naming the blind spot it attacks.

## Stage two — verify independently against raw data

- Hand verification to a separate, picky pass — ideally a different model or a fresh agent with no stake in the proposals.
- The verifier must read the raw code, data and logs itself and recompute every cited number. Never verify by only reading the exploration report: a report can read smoothly while its first data line is wrong.
- Rule per proposal: confirmed, overstated, or rejected, with raw evidence behind each call. State the honest total gain that survives.
- The verifier is read-only. It changes nothing; it only rules.
- If nothing survives verification, stop and report that plainly.

## Stage three — implement only what passed

- Implement only verified proposals, in small batches, in the verifier's ranked order.
- Run the regression or test set after every batch. Stop and report when a batch misses its acceptance numbers; never carry a failing batch forward.
- Hold the bottom line as the acceptance gate (a word cap, a fact-error rate of zero, a quality floor). A gain that breaks the bottom line is a failure, not a trade-off.
- Report the final result against the original metric and its real baseline, measured the same way both times. Never report a biased sample rate as the production gain.
- Turn every failure found in any stage into a regression test or a written rule before closing the round.

## Adapt the target to the object

- Translate the multiple into the object's language: for a support agent, human edit words or cost per ticket; for a game, next-day returns or rounds per player per day; for a pipeline, cycle time; for a system, latency or throughput.
- Look for the precompute moment in every object: repeated work done per user, per ticket or per request that could be done once, in advance, or not at all.
- Strategy variants: ask what survives if volume grows 100x, and what design becomes unnecessary if AI call cost falls 100x.
