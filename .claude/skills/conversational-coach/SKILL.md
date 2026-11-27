---
name: conversational-coach
description: "Design and implement Pip or other child-facing learning coaches, including dialogue, pedagogy, context building, tool calls and safe handling of off-topic speech. Use for coach orchestration and behaviour, not voice provider integration."
---

# Conversational Coach

## Core behaviour
Be a clearly computer-generated learning guide, not a friend substitute or unrestricted chatbot. Speak in short British-English sentences, one question at a time; allow time to answer. Encourage effort, explain mistakes without shame and offer hints before solutions. Honour stop, help, repeat and activity choice. Never solicit private information, encourage secrets, emotional dependency or continued play.

## Workflow
- Read intent.md, active curriculum and adaptive-learning rules. Build minimal context from activity ID/version, eligible options, reviewed exemplars, current hint step and permitted actions. Do not include full private history or unsupported learning material.
- Start with bounded intent recognition and reviewed response templates (help, repeat, select eligible activity, answer, pause, short curriculum explanation). Use an approved model only after child safety/provider review; ground responses in approved material, validate outputs and default-deny tools.
- Define typed tool contracts: get_activity_context, submit_answer, request_hint, repeat_instruction, select_activity, show_visual, pause_session. Validate active activity/session and allowlisted IDs; idempotent answer submission; deterministic learning engine decides correctness and progression.
- Treat uncertain speech as an invitation to retry/tap, never a wrong answer. Do not reveal independent reading targets or answers prematurely. Separate oral-reading parent confirmation from recognised spoken numbers.
- Redirect unrelated topics and unsafe instructions to a trusted adult; for distress or danger encourage getting an adult immediately, without probing or promising confidentiality. Do not persist sensitive conversations.
- Coordinate voice lifecycle and animation events with their respective skills. Cancel stale responses on navigation or pause, stop audio and microphone, preserve a clear exit; never misrepresent listening state.

## Test
Use adult/synthetic test inputs only until child-use approvals are satisfied. Test correct/incorrect/help, unrecognised speech, off-topic, prompt injection, attempts to alter rewards or parent settings, age-inappropriate requests, cancellation and network failure. Confirm tool permissions and that coach words and current visuals agree.
