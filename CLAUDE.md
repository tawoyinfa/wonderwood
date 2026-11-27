# Wonderwood — project instructions

Read `docs/intent.md` as the product vision. Follow it and preserve the separation of curriculum, teaching, learning evidence, game mechanics, animation, voice and safety. This is a private home-learning app for a young child, not a generic AI dashboard.

## Working order

1. Inspect the repository and read intent.md. If an existing specification or implementation exists, reconcile it; do not restart or redesign unrelated features.
2. Produce `spec.md`, `architecture.md`, `curriculum.md`, `design.md` and `plan.md` before writing the full application. Start with a reviewed small playable vertical slice. Confirm consequential decisions (school phonics sequence and device, provider restrictions) and use reversible defaults for the rest.
3. Agree shared typed contracts for skill IDs/content eligibility, attempt and evidence schemas, activity state, coach tools, playback/capture events and character animation. Define feature ownership before parallel implementation; avoid conflicting edits.
4. Build a tablet-first local-first experience: three short activities, animated Pip with bounded local voice interactions, persistence, explainable progression and one tangible reward. Extend only after the full loop passes validation.
5. Review educational content, visual quality, child safety and privacy independently before any child testing or wider release. Do not claim untested features are complete.

## Skills and delegation

Use the project skills in `.claude/skills/`. Invoke the relevant skill before work in its domain; each designated subagent preloads its principal skills. Delegate independent work where useful; coordinate shared contracts and integrate results in the main conversation. Give agents specific deliverables and exclusive file ownership. Never delegate authority to override safety gates.

| Work | Subagent | Primary skill(s) |
|---|---|---|
| Curriculum and content | curriculum-specialist | curriculum-engineering, educational-content-creation |
| Learning games | game-designer | educational-game-design |
| UI, visual design, Pip rig | creative-director | wonderwood-design-system, character-animation |
| Coach, speech, events | ai-engineer | conversational-coach, voice-interaction, character-animation |
| Mastery and personalisation | learning-engineer | adaptive-learning |
| Independent privacy/safety | safety-reviewer | child-safety-and-privacy |
| Independent release review | qa-engineer | educational-quality-assurance |

## Non-negotiable product and engineering constraints

- Curriculum is versioned data, grounded in England's Reception/Year 1 sources, with a configurable school-aligned GPC sequence. Until the school is confirmed, mark phonics progression provisional. Review content; no automatically published AI-generated exercises or proprietary scheme copies.
- The deterministic learning engine decides eligibility, answers, mastery and rewards. Never let the coach invent grades, change parent settings or reveal unattempted independent reading targets.
- Pip is an original animated learning guide; prefer a Rive rig and event-driven state, with voice-synchronised mouth movements, pointing and reduced-motion accessible fallback. Design system is the source of visual truth; avoid generic AI styling.
- Voice is core but provider-independent. Use verified on-device speech processing and bounded dialogue by default. No child audio or personal data leaves the device by default. ElevenLabs child-directed use requires written approval and explicit authorisation for processing children's voice data; do not activate it absent these conditions. Use adult/synthetic data first. Verify current provider terms, retention and data flows.
- Parent-controlled microphone, pause and exit; no persistent raw audio/transcripts, public profiles, tracking, ads, child-facing unrestricted chatbot, social sharing or pressure loops. No client API secrets.
- Prefer local, reproducible tests, stable data contracts and a simple maintainable architecture. Do not deploy publicly or provision paid services without explicit authorisation.

## Definition of done for a feature

Implement the intended scope, relevant unit/contract and end-to-end tests, educational content review status and visual verification at actual touch-device dimensions. Preserve accessibility, offline/fallback behaviour, privacy and data integrity. State assumptions and limitations; record release-blocking defects rather than hiding them.

## Start prompt

"Read intent.md and CLAUDE.md. Use the specialist agents and skills to create the specification, architecture, curriculum, design and phased plan. Reconcile their shared interfaces and safety requirements. Start implementation only after the proposed specification and architecture are established."
