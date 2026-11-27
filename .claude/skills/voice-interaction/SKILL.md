---
name: voice-interaction
description: "Implement or review voice input/output, turn-taking, local speech recognition, audio lifecycle, ElevenLabs approval gates and accessibility for child-facing learning coaches."
---

# Voice Interaction

## Non-negotiable approval gate
Read intent.md and current provider terms before integrating external voice/model services. ElevenLabs requires written approval for child-directed experiences and restricts under-18 voice data (verify https://elevenlabs.io/use-policy and https://elevenlabs.io/privacy-policy). Do not activate it for this child-directed app or send child speech/personal data without documented permission for the exact use and processing chain. Parent permission alone is insufficient. Default to verified local speech recognition, reviewed adult recordings or permitted local TTS. Verify browser speech APIs do not silently transmit audio.

## Workflow
- Define a provider-independent recogniser, synthesiser and playback interface with turn/session ID, cancellation, confidence/uncertainty, and optional timing metadata. Do not put provider secrets in clients.
- Begin with explicit push-to-talk, supported short commands, number answers and help/navigation. Clearly indicate capture, processing, playback, stop and mute. Honour child hesitations; no hot mic by default.
- Validate recognition with adult/synthetic tests first; after approved child testing, evaluate age/accent reliability. If uncertain, request retry or offer tap. Do not claim consumer ASR is a validated oral reading or isolated phoneme assessor.
- Process transient audio locally by default and discard after turn; avoid raw recordings, transcripts and sensitive logging. Store only necessary learning evidence.
- Provide captions, replay, audio settings, consistent volume, reviewed pure phoneme audio and a no-mic/touch alternative. Do not automatically read independent decoding targets.
- Coordinate actual capture/playback events with character animation; use supported timing or local envelope fallback. Stop/cleanup on cancel, pause, navigation, error or app background.
- Only after written provider and privacy approval, consider scoped short-lived tokens, server-side key management, retention controls, data-processing disclosures, cost caps and allowed platform workflows. Never test live with child data before gate passes.

## Acceptance
Test permissions denied/revoked, poor recognition, silent/noisy input, interruptions, offline, delayed audio, stale events, fallback, microphone actually released and no data egress by default. Record limitations and any approval blockers.
