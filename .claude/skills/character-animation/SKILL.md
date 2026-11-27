---
name: character-animation
description: "Design, implement or review real-time animated learning coach characters: original Rive rigs, layered state machines, event binding, lip synchronisation, gestures and reduced-motion fallback."
---

# Character Animation

## Workflow
1. Read the design-system skill and intent.md section 4.1. Design an original consistent fox character sheet and rig: head, brows, eyes, eyelids, mouth, paws, body and tail. Deliver editable asset and runtime export, not a static avatar or GIF.
2. Prefer Rive for skeletal animation, layered state machines and data binding; check current official runtime and authoring docs, licensing/export and actual device compatibility. Use an interchangeable adapter; do not assume deprecated APIs or provider-specific phoneme timing.
3. Define idle, greeting, listening, thinking, speaking, teaching/pointing, encouraging, celebrating and pause/goodbye. Layer facial expression, posture, mouth and gesture; avoid overlapping learning content.
4. Map typed app events (mic.started/stopped, response.pending, audio.started/ended/interrupted, answer.validated, hint.revealed, quest.completed, session.paused) to state transitions. Microphone pose reflects actual capture, speaking reflects actual playback. Cancel stale events by session/turn ID and prioritise pause/error.
5. Prefer authorised timestamped visemes if supplied; otherwise use local audio amplitude/envelope with honest limits. Reset mouth immediately on end/interruption/mute/error/navigation. Prepare reviewed timing for recorded phonics. No child audio leaves the device by default.
6. Coordinate an allowlisted gesture target ID with UI bounds and accessible visual highlight. Use the deterministic engine's validated outcome; no animation controls answer correctness or progression.
7. Cache the rig, avoid per-frame framework rerenders, release resources and provide reduced-motion/static fallback with equivalent controls and captions.

## Deliverables and verification
Character sheet, editable rig/export, state/transition and binding contract, event adapter, functional demo. Test actual tablet/phone rendering, latency, lip stop, stale events, transitions, pointing, offline load, fallback, reduced motion and memory cleanup. A placeholder is not a completed character; document asset authoring gaps honestly.
