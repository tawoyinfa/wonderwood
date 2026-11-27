---
name: educational-quality-assurance
description: "Validate learning apps for curriculum correctness, educational evidence, UX, accessibility, persistence, voice, animation and safety. Use before MVP milestones and releases or to review regressions."
---

# Educational Quality Assurance

## Workflow
1. Read intent.md, design skill, spec, curriculum source registry, coach/voice/animation contracts and safety review. Map requirements to observable tests and identify unimplemented vs untested features.
2. Test content schema, graph integrity, prerequisites, reading eligibility including exceptions, reviewed segmentation, maths property tests, unique distractors, visual quantity/symbol consistency and no unintended clues.
3. Test learning evidence: independent vs hinted vs uncertain, parent observations, duplicate submissions, mastery thresholds, spaced review and versions. Verify rewards do not award mastery, no speed penalties, explanations match actual outcomes.
4. Exercise child flow at tablet and phone sizes: launch, placement, each activity, help/retry, pause/exit, reload, resume, rewards, parent gate, import/export/reset. Capture screenshots; check typography, contrast, touch targets, focus, caption and reduced-motion modes, drag alternatives and no clipping. Evaluate against the design skill rather than only snapshot equality.
5. Test coach and voice using adult/synthetic input first: turn-taking, unclear speech, interruption, offline, provider failure, stale response, unauthorised tools and proper microphone/audio cleanup. Check Pip's listening/speaking state, lip stop and context-aware pointing.
6. Verify privacy and safe behaviour: no third-party tracking, no raw child data egress, provider approval gate, no stored transcripts, secrets out of client, stop requests honoured and no harmful dependency/pressure loops.
7. Have a parent/educator review language, decodable text, phoneme audio and sample maths, then a short voluntary parent-observed usability session only after safety gate. Do not fabricate learner outcomes or test results.

## Deliverable
Traceable test plan, automated test results, manual observations, screenshots, severity-ranked defects with reproduction and release blockers. Separate passing tests, untested limitations and review pending. Re-run relevant tests after fixes; no claim of curriculum validation without evidence.
