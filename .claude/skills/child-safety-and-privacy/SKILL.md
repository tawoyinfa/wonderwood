---
name: child-safety-and-privacy
description: "Review or implement child safety, privacy, parent controls, AI guardrails, consent, provider approval and security for Wonderwood and child-directed learning applications."
---

# Child Safety and Privacy

## Review before implementation and release
- Treat the child as a young learner (Reception/Year 1) and use private, local-first, data-minimising defaults. No public profiles, ads, tracking, chat with strangers, open web access, unnecessary identifiers, manipulative engagement or private secrets.
- Map data flows for learner progress, audio, transcripts, identifiers, analytics, backups and external model/providers. Document retention, deletion, access, egress, failure modes and parent controls. Verify local processing rather than trusting marketing claims.
- Check the current UK ICO Children's Code, UK GDPR/DPA and applicable child privacy rules before any wider launch; do not claim legal compliance from this checklist. Escalate legal/provider questions to qualified review.
- ElevenLabs: verify its current use and privacy policies. Child-directed experiences require written approval and under-18 voice data is restricted; block activation and child data submission absent explicit documented authorisation covering the use and processors. Parent consent alone does not override restrictions.
- Gate parent settings, export/import, deletion, microphone and future sync. Use only adult/synthetic test data until approved. Do not store raw audio/transcripts by default; no child voice cloning, biometric identification or sensitive inference.
- Bound coach dialogue to approved activities, allowlisted narrow tools and vetted responses. Never encourage secrecy, dependency, collection of private information or pressure to continue. For distress/danger, calmly direct the child to a trusted adult without probing.
- Validate all tool arguments, activity IDs and permissions; reject arbitrary network/file access and state mutation. Use server-side secrets and short-lived scoped credentials if approved. Test injection, replay, stale events, mic lifecycle, unauthorised settings and network egress.
- Maintain a threat/data-flow register with severity, evidence, mitigation and release-blocking issues. Prefer constructive safer alternatives (local voice, curated audio, tap controls).

## Reviewer output
Provide findings by severity, exact affected files/flows, reproducible evidence, recommended fixes, and release decision. Do not certify absence of harm or legal compliance; unresolved high-risk issues block child testing/deployment.
