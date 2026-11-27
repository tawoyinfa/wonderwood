---
name: curriculum-engineering
description: "Research and implement curriculum-as-code for Wonderwood or early primary learning apps. Use for Reception/Year 1 objective mapping, phonics progression, prerequisite graphs, content schemas, coverage and curriculum validation."
---

# Curriculum Engineering

## Workflow
1. Read intent.md and existing curriculum.md, source registry, schema and learner evidence types. Use official England DfE Development Matters (non-statutory Reception guidance), Year 1 English and maths programmes, Reading Framework, primary maths guidance and NCETM mastery materials. Record URLs, sections, stage, access date and original paraphrased objective. Distinguish statutory expectations, guidance and product decisions.
2. Ask for or configure the school's systematic synthetic phonics sequence; until confirmed, label any sequence provisional. Never claim fidelity or use a commercial programme's proprietary content without rights.
3. Model stable skill IDs, measurable objectives, subject/stage, prerequisites, teaching strategies, linked activity templates, mastery evidence types and review policy. Keep prerequisite edges acyclic and allow independent progression by skill.
4. Build versioned YAML/JSON curriculum bundles and a source map. Include explicit coverage status (planned, implemented, reviewed) and migrations for changed IDs. Do not infer mastery from age, number recitation or a single recognised word.
5. In phonics, represent graphemes, phonemes, reviewed segmentation, alternative sounds and taught exception words. Word/text eligibility must check cumulative taught GPCs and exceptions; not letter count or regex alone. Separate independent decoding and listening comprehension.
6. In maths, progress from quantities and composition to operations; use concrete, pictorial and abstract representations. Consult ready-to-progress guidance but use app mastery rules as configurable hypotheses.
7. Validate schema, stable IDs, prerequisites, cycles, broken links, source references, activity compatibility and coverage. Test positive/negative content eligibility and version migrations. Have a parent/educator review source mapping and sample content before release.

## Deliverables
- curriculum.md: sources, objective mapping, progression assumptions, coverage and gaps.
- curriculum/sources.yaml, schema.json, skill graph and configurable phonics sequences.
- Validation tests and a report of unresolved school sequence or content review needs.

## Do not
Invent official attainment targets; duplicate proprietary schemes; let an LLM decide curriculum, eligibility or advancement; mark unsupported text as independently readable.
