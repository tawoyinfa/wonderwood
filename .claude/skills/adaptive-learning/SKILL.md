---
name: adaptive-learning
description: "Implement or review adaptive learning, skill placement, mastery, spaced review, attempt records, hints and session planning in Wonderwood and early-primary learning apps."
---

# Adaptive Learning

## Workflow
1. Read curriculum skill graph, learning principles and existing progress model. Start from reported abilities and gentle discovery; assess each skill separately.
2. Record immutable attempts with learner-local ID, curriculum/content versions, skill/item IDs, evidence source, correctness, attempt number, hint/scaffold level, recognition uncertainty and timestamp. Distinguish independent recall/decoding from recognition, listening, assisted answers and parent observation.
3. Use deterministic configurable rules: not_started → introduced → practising → secure → review_due. Initial heuristic: 4 of last 5 varied independent correct items across at least 2 sessions, then a later retention check. It is not an official educational assessment. Do not count repeated guesses, duplicates or assisted responses as independent mastery.
4. Offer mostly familiar skills, some practising and a small amount of new material. Select only eligible items based on prerequisites, taught sounds/exception words, parent focus and open review dates. Prefer diverse examples and balanced review; never escalate due to speed alone.
5. If repeated difficulty, model, scaffold, revisit prerequisites or offer a break. Recognition uncertainty is no evidence, not incorrect. Support manual parent corrections with an audit record and re-evaluate state.
6. Schedule suggested reviews (1, 3, 7, 14 days initially, tunable); adjust using retention evidence. Make all progression explainable and deterministic given a clock/seed. Separate rewards from mastery.
7. Test cold start, partial ability, mixed achievements, hints, duplicated/replayed events, poor performance, review due, prerequisite gating, profile reset, version changes and persistence.

## Output
Implement pure planner and mastery functions with typed contracts and automated tests; provide human-readable next-step reasons and example timelines. Use local-first persistence. Keep AI coach read/submit permissions limited; it cannot mutate mastery directly.
