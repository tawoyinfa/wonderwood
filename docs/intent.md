# Nimi's Learning Adventure — Product Intent

**Status:** Revised product vision — conversational virtual coach and voice-first learning  
**Audience:** Product designer, coding agent and parent  
**Working title:** Nimi's Learning Adventure (branding is flexible)

## 1. The vision

Build a joyful, personalised learning app that helps my daughter develop confidence in phonics, reading and numeracy as she transitions from Reception into Year 1 in England.

I want her to feel that she is playing an adventure game, not completing a digital worksheet. Educational activities should be the mechanics that allow her to explore, solve problems, help characters and build her own little world.

**A central product differentiator is a virtual learning coach that Nimi can speak to, listen to and interact with throughout the adventure.** The coach is an animated AI-powered guide, not merely a narrator or a standalone chatbot. Its role is to teach, explain, listen, personalise challenges and guide her through the app.

The app should start at her actual ability, identify gaps gently and grow with her. It should be simple enough for her to use independently, with a parent able to guide learning, review progress and practise skills together offline.

**Product promise:** Every short play session delivers meaningful practice, achievable challenges and a sense of accomplishment.

## 2. Learner profile and starting point

The primary learner is my daughter, Nimi, who is approaching Year 1.

| Area | Reported current ability | Initial learning opportunity |
|---|---|---|
| Counting | Can count to 100 | Test number recognition, counting from arbitrary numbers, quantities, backwards counting and place value. |
| Addition | Can solve simple sums such as 5 + 3 using her fingers | Build number sense, part–whole understanding, number bonds, counting on and subtraction. |
| Reading | Can read short words such as cat, bat, dog and bark | Establish which letter–sound correspondences she knows; reinforce blending, digraphs, spelling and sentence reading. |

These are parent observations, not a formal assessment. Counting to 100 does not automatically imply understanding tens and ones. Reading a particular word does not establish mastery of every sound in it.

Start with a friendly 5–8 minute discovery adventure, spread across sessions if necessary. Sample a few skills at a time without naming it a test. Establish separate starting levels for each skill rather than assigning a single overall difficulty.

For example, she might begin with addition within 10, consonant–vowel–consonant (CVC) word review and more advanced counting activities on the same day.

## 3. Learning principles

- Align with the English Reception and Year 1 curriculum, while allowing advancement at the child's own pace.
- Prioritise mastery and understanding over the number of completed levels.
- Teach or demonstrate a concept before expecting independent performance.
- Start with concrete objects and visual representations, then gradually introduce abstract symbols.
- Use systematic synthetic phonics: teach grapheme–phoneme correspondences (GPCs) cumulatively, blend sounds for reading and segment sounds for spelling.
- Allow the parent to select or configure the sequence of sounds used by her school. Do not mix incompatible phonics teaching sequences.
- For independent reading, only use texts that match taught sounds and previously taught exception words.
- Keep stories, vocabulary and parent read-aloud activities available beyond the child's current decoding level, in a clearly separate listening mode.
- Encourage explanation and transfer of knowledge to new examples rather than recognition of repeated answers.
- Treat mistakes as opportunities to learn. Never shame, penalise or compare her with other children.
- Complement physical books, talking, counting objects and handwritten work; do not try to replace school or parent-led learning.

## 4. The adventure concept

Imagine a colourful island called **Wonderwood**, with friendly original characters and three interconnected learning regions:

| Region | Subject | Example game fantasy |
|---|---|---|
| Sound Forest | Phonics and early spelling | Help an animal recover lost sounds and repair word bridges. |
| Story Village | Reading and comprehension | Discover storybooks, follow character adventures and solve clues. |
| Number Kingdom | Numeracy | Restore gardens, deliver supplies, build houses and solve number puzzles. |

A persistent, conversational coach welcomes the learner, explains activities aloud, listens to answers, offers hints and celebrates progress. The coach travels with her across all three regions and remains visibly available during learning activities. The child can choose and customise an avatar and explore a small map.

Completing learning quests earns stars or materials that are used to decorate a home, grow a garden or discover new areas. Cosmetic choices must not change academic difficulty or access to essential learning content.

The parent can choose the day's focus; the child can still choose which themed activity to play within that focus.

### Core gameplay loop

1. Choose a quest or ask the coach aloud to start **Today's Adventure**.
2. Meet a character with a short problem.
3. Interact with the coach, who demonstrates a new skill and invites a spoken or touch response.
4. Solve 3–6 interactive challenges.
5. Receive immediate, informative feedback and retry where useful.
6. Earn a small reward for effort, completion or demonstrated mastery.
7. Apply the reward to the world, and either finish or choose another quest.

Default daily adventure: approximately 10–15 minutes, across two or three brief activities, with an obvious stopping point. The child may pause or finish at any moment.

## 4.1 Virtual coach — Pip, the learning guide

The coach should be a first-class feature of the app. Working concept: **Pip**, an expressive, animated fox with a playful British English voice. Nimi may choose a character and voice from a curated set. Pip is clearly introduced as a computer-generated learning guide, not a real person.

### Conversation and teaching experience

- Greet the child and explain the next mission using short, concrete sentences, one question at a time.
- Understand supported voice requests such as "I want maths", "Can you help me?", "Say that again", "I don't know", "Let's read a story" and "I want to stop".
- Ask spoken questions, listen to answers, explain mistakes gently and provide escalating hints without immediately giving away the answer.
- Respond to the current on-screen challenge: highlight a grapheme, animate counters, demonstrate a number-line jump or turn the page of a story.
- Let the child choose whether to answer aloud, tap or drag. Voice should add agency, not become a prerequisite for completing an activity.
- Adapt instructional language and challenge selection using the learning engine's current skill evidence, not inferred personality, background or emotional state.
- Offer limited, curriculum-relevant conversation, including questions such as "Why is that eight?" and "What does this word mean?", grounded in reviewed content.
- Use appropriate pauses, tolerate hesitations, avoid interrupting the child mid-answer, and allow replay or interruption of instructions. Prefer a visible push-to-talk button for the first release; explore hands-free turn-taking only with suitable approvals and parent controls.
- Animate speaking, listening, thinking and celebration states with captions and a clear microphone indicator.
- End gracefully when the child requests a break. Never solicit private details, encourage secrecy, claim friendship or exclusivity, or pressure the child to continue.

### Virtual coach animation and behaviour

Pip must be a **fully animated, real-time 2D character**, integrated into the learning experience rather than displayed as a static avatar, animated GIF or conventional chat window. The character should visibly react to what is happening in the app and to the child's voice interaction.

**Preferred technology:** Rive, using an original rigged 2D fox, skeletal animation, layered state machines and runtime data binding. Evaluate the current Rive web/React runtime for the chosen frontend and verify authoring/export requirements, licensing and touch-device performance. Use an interchangeable animation adapter so another suitable real-time 2D rigging runtime can be substituted if necessary without changing the coach logic. Reference: [Rive character animation](https://rive.app/use-cases/character-animation) and [Rive runtime/editor features](https://rive.app/features).

#### Character asset and animation states

Create an original rigged character asset (e.g. `pip.riv`) with movable eyes, eyelids, brows, mouth, head, arms/paws, body and tail. Preserve the character and art direction defined by the standalone design-system skill. Deliver an editable source asset and a documented animation contract; do not treat a placeholder image or unanimated illustration as a completed character.

| State | Behaviour | Trigger |
|---|---|---|
| Idle | Gentle breathing, blinking, subtle tail movement | No active interaction |
| Greeting | Friendly wave and smile | Session or quest begins |
| Listening | Attentive head tilt; clear listening indicator | Microphone actually active |
| Thinking | Brief thoughtful expression | Speech processing or response preparation |
| Speaking | Expressive mouth movements and subtle gestures | Actual audio playback |
| Teaching | Points at the appropriate word, counter, number line or highlighted object | Validated instructional event |
| Encouraging | Reassuring smile, nod or thumbs-up | Incorrect or uncertain attempt; hint offered |
| Celebrating | Short jump, happy tail wag or dance | Validated success or completed milestone |
| Goodbye / pause | Friendly wave and return to rest | Child stops, pauses or completes a session |

Layer facial expressions, lip movement, posture and gestures so Pip can speak while pointing rather than requiring mutually exclusive animation clips. Ensure transitions are smooth and do not obscure the activity. Use a calm static pose and captions in reduced-motion mode.

#### Voice-synchronised animation

Synchronise the speaking state with actual audio playback, not merely the arrival of a text response. Prefer timestamped visemes or phoneme-to-mouth-shape mappings when the authorised synthesis provider supplies suitable timing data; otherwise use a lightweight audio-amplitude/envelope-driven mouth animation. For pre-recorded phonics instruction, prepare and review timing separately. Do not claim perfect lip synchronisation from amplitude alone.

On playback start, update mouth shape and expression; on completion, interruption, mute, error or navigation, immediately stop lip motion and reset to the correct rest or listening pose. Keep instructional highlights synchronised with the narration where meaningful, including replay. Speech recognition and speech output remain subject to Section 9's provider approval and privacy constraints. Never animate a microphone-listening state when capture is not actually active.

#### Event-driven animation architecture

The coach orchestrator and learning engine publish validated semantic events. The animation controller maps these events to Rive data bindings and state-machine transitions (use the current supported runtime API). The UI separately renders accessible captions and learning objects.

```text
Speech / Activity / Navigation event
        |
        v
Coach orchestrator + deterministic learning engine
        |
        v
Character animation controller
        |-- state, expression, listening/speaking
        |-- mouth/viseme timing, gesture target
        |-- one-shot greeting, encouragement, celebration
        v
Rigged Pip (Rive renderer) + accessible UI highlights
```

Proposed application-level events: `session.started`, `mic.started`, `mic.stopped`, `response.pending`, `audio.started`, `audio.ended`, `audio.interrupted`, `hint.revealed`, `answer.validated`, `quest.completed`, `session.paused`. These are application contracts, not claims about a provider's event names. Define typed payloads, transition priority rules and cancellation. An outdated response must not trigger speech, gestures or rewards after the activity has changed.

For context-aware pointing, pass an allowlisted target ID from the current activity (e.g. `tenframe.cells` or `grapheme.current`); the UI resolves the target position and coordinates appropriate gesture direction and highlighting. Do not allow the model or animation to invent answer correctness, execute arbitrary code or change mastery state. Character animations are presentation only: learning engine decisions remain authoritative.

#### Animation validation and MVP

Build a functional character vertical slice early: greeting, listening, thinking, speech-synchronised mouth, a pointing gesture, encouragement, short celebration and graceful pause. Test on the intended tablet and phone, including rapid state changes, cancellation, failed speech recognition, delayed audio, navigation, reduced motion and offline asset loading. Cache the rig locally, avoid unnecessary per-frame application re-rendering and release animation/audio resources when the view is no longer active. Provide an accessible static/low-motion fallback if the renderer fails or is unsupported.

Acceptance: Pip visibly reacts to real interaction events, his mouth stops moving when voice playback stops, pointing corresponds to the current learning object, and animations never block the child from learning or stopping. The coding agent must identify the asset authoring workflow and demonstrate a working animated prototype before scaling all learning activities.

### Example interaction

> **Pip:** "Ready for the fruit shop? We have five apples. Can you add three more?"
>
> **Nimi:** "Eight!"
>
> **Pip:** "That's right! Five and three make eight. Can you show me how you worked it out?"
>
> *The app displays a ten-frame and Nimi places the apples.*
>
> **Nimi:** "Can we read a story now?"
>
> **Pip:** "Of course. Let's visit Story Village."
>
> *The app navigates to an eligible decodable mini-book.*

If Nimi says "nine", Pip can highlight the five existing apples, add counters one by one and ask her to try again. If speech recognition is uncertain, Pip says it did not hear clearly and offers a tap response rather than marking her incorrect.

### Teaching boundaries and safeguarding

The coach is not an unrestricted chatbot, friend substitute, therapist or general internet assistant. Keep dialogue bounded to the active quest, reviewed learning material, app navigation, encouragement and safe age-appropriate questions. Use constrained intents and approved response templates in the first version, with an optional grounded conversational model only after provider and safety review. Politely redirect unrelated questions to a parent. For distress, danger or inappropriate disclosures, encourage speaking to a trusted adult immediately; do not probe for details, promise confidentiality, or store sensitive conversations.

The app's deterministic rules remain authoritative for answers, learning progression and rewards. A voice model must not independently award mastery or change settings. Adult-confirmed reading evidence remains separate from spoken-answer recognition.

## 5. Learning scope and progression

The following is a proposed learning roadmap, not a rigid level system. Build a prerequisite-based skill graph with independently tracked skills.

### 5.1 Phonics and early spelling

| Stage | Learning objectives | Illustrative content |
|---|---|---|
| Consolidate foundations | Recognise and recall known letter sounds; hear beginning, middle and final sounds | m, s, a, t; cat, dog, bat |
| Blend and segment | Decode unfamiliar CVC words; construct words using grapheme tiles | pin, hop, sun, bed |
| Multi-letter graphemes | Learn and distinguish taught digraphs and trigraphs | sh, ch, th, ng, ck, ar, ee, igh |
| More complex words | Blend adjacent consonants and read longer decodable words | stop, frog, milk, hand |
| Year 1 extension | Explore alternative spellings, split digraphs, common suffixes and exception words | rain, play, cake, dogs, jumping |

The examples are not a teaching order. The actual sequence is configurable; words are eligible only when their constituent GPCs have been taught. For instance, bark is not simply a harder four-letter word: it contains the grapheme ar and three phonemes in a typical non-rhotic British accent.

**Game ideas**

- **Sound Safari:** hear a pure phoneme and select the corresponding grapheme. Reverse the interaction too: show the grapheme and ask the child to say the sound.
- **Robot Word Builder:** listen to a word, then place grapheme tiles into sound slots (sh–i–p, not s–h–i–p). Give audio and visual feedback.
- **Word Bridge:** sound out and blend a printed word to help a character cross. Use parent-confirmed reading where spoken decoding must be verified.
- **Alien Visitors:** decode carefully constructed nonsense words containing known sounds, with a playful alien theme. Distinguish real and nonsense words explicitly.
- **Rhyme Garden:** identify rhyming words and hear sound patterns; use as supplementary oral-language practice, not as a substitute for decoding.

### 5.2 Reading

| Stage | Learning objectives | Illustrative activities |
|---|---|---|
| Word reading | Accurately decode words from the current phonics set | Read and match a printed word to an image after decoding. |
| Short sentences | Read captions and simple sentences | "A cat sat." / "The dog can run." (only when relevant words are taught). |
| Mini-stories | Read short, cumulative decodable stories | Three or four illustrated pages; repeat favourite stories for fluency. |
| Comprehension | Recall events, sequence actions, identify characters, make simple predictions | Answer "Who?", "What happened?", "Where?" and simple "Why?" questions. |
| Growing fluency | Read longer sentences, use punctuation and develop expression | Reread a familiar text with a parent; gradually introduce longer texts. |

**Game ideas**

- **Story Detective:** read a sentence and solve its clue. Present the text first; reveal picture options after a reading attempt.
- **Build a Story:** place sentence or picture events in order after reading.
- **My Little Library:** unlock original, level-matched mini-books and revisit favourites.
- **Read Together:** parent reads or marks whether the child read each page independently, with help, or not yet.
- **Listen and Imagine:** narrated stories with richer vocabulary, discussion and comprehension. Do not count listening alone as evidence of independent reading.

Independent reading mode must not automatically speak the target word before an attempt or encourage guessing from illustrations. Provide a sound-by-sound hint or optional model after the attempt; log assistance separately.

Common exception words (e.g. the, was, said) should be taught explicitly, highlighting the unexpected spelling rather than relying purely on memorisation.

### 5.3 Numeracy

| Stage | Learning objectives | Illustrative content |
|---|---|---|
| Number sense | Connect numeral, quantity and spoken number; recognise small quantities without counting each item | Match 7 to seven objects; recognise five in a five-frame. |
| Counting and comparison | Count backwards and from any number; one more/less; compare and order | Start at 37; what comes before 60? Which is greater? |
| Addition within 10 | Combine and partition quantities; count on; develop bonds to 5 and 10 | 5 + 3; 7 + ? = 10 |
| Subtraction within 10 | Understand taking away, finding the difference and missing parts | 8 − 3; 6 + ? = 8 |
| Addition/subtraction within 20 | Use number bonds and related facts; bridge through ten when ready | 8 + 5; 15 − 6; 12 + ? = 20 |
| Place value to 100 | Recognise tens and ones, count in twos/fives/tens and compare numbers | 43 = 4 tens and 3 ones; 10, 20, 30… |
| Mathematical reasoning | Solve illustrated one-step problems and choose operations | There are 8 birds, 3 fly away. How many remain? |
| Wider Year 1 maths (later) | Patterns, shapes, measurement, money, time, simple grouping/sharing and fractions | Half of 8 objects, o'clock/half past, recognise common UK coins. |

**Game ideas**

- **Fruit Shop:** gather five apples and three more; drag them into a ten-frame and find the total.
- **Number Train:** fill missing numbers, count backwards and jump along a number line.
- **Make Ten:** combine two groups to fill ten slots; use multiple possible combinations.
- **Monster Picnic:** share or remove food to model subtraction, then select the matching equation.
- **Builders' Workshop:** exchange ten single blocks for one bundle of ten; construct numbers using tens and ones.
- **Treasure Trail:** listen to a short word problem and act out the problem before entering the answer.

Finger counting is a valid strategy. Offer counters, number lines, ten-frames and part–whole diagrams, then gradually encourage counting on and internalising number relationships without forcibly removing supports.

## 5.4 Curriculum as code — source of truth

The curriculum must be a structured, version-controlled dataset, independent of the game UI and AI coach. The coding agent must research and map authoritative sources into learning objectives, prerequisites, teaching strategies and observable evidence of mastery. Do not outsource curriculum design or progression to the conversational model.

### Source hierarchy and provenance

| Source | How it informs the curriculum |
|---|---|
| DfE Development Matters | Reception foundations and developmental learning opportunities; non-statutory guidance. |
| DfE English and maths National Curriculum, Year 1 programmes | Official learning objectives for England and coverage targets. |
| DfE Reading Framework and SSP guidance | Evidence-informed methods for phonics, decoding, fluency and exception words. |
| DfE primary maths guidance and NCETM mastery materials | Mathematical sequencing, concrete and visual representations, prerequisite knowledge and ready-to-progress criteria. |
| School's phonics programme | Actual order of grapheme–phoneme correspondences and exception words; confirm with parent or school before claiming alignment. |

For each skill, record a source ID, URL, curriculum year or stage, relevant section and objective mapping. Distinguish official objectives from the app's chosen sequencing, activities and mastery heuristics. Review sources for changes when updating curriculum versions. Use original summaries, activities and illustrations; do not copy commercial phonics programmes, books or proprietary teaching assets without permission.

### Skill graph and example

Use a directed acyclic prerequisite graph, not a rigid linear year-based ladder. Number recognition, counting quantities and number composition can develop in parallel, feeding addition, subtraction and number bonds. Within phonics, each independently read word or text must depend on the specific taught GPCs and exception words it contains. Store progress by stable skill ID to support curriculum updates and advancement to later school years.

Illustrative data record (IDs and mastery criteria are proposed application rules):

```yaml
id: numeracy.addition.within_10
subject: numeracy
stage: year_1
objective: Add two non-negative whole numbers with a total of 10 or less.
source_refs:
  - dfe.maths.year1.addition_subtraction
  - ncetm.number_addition_subtraction
prerequisites:
  - numeracy.count_objects.within_10
  - numeracy.number_composition.within_10
teaching_strategies:
  - counters
  - ten_frames
  - counting_on
  - number_lines
activities:
  - fruit_shop
  - make_ten
  - missing_number
mastery:
  minimum_independent_correct: 4
  recent_varied_items: 5
  minimum_sessions: 2
  review_required: true
```

### Proposed repository organisation

```text
curriculum/
  sources.yaml
  schema.json
  reception/
    phonics.yaml
    reading.yaml
    numeracy.yaml
  year-1/
    phonics.yaml
    reading.yaml
    numeracy.yaml
  phonics-sequences/
    provisional.yaml
  content/
    words/
    stories/
    audio/
    exercises/
  tests/
```

### Content generation and validation pipeline

| Content | Authoring approach |
|---|---|
| Maths exercises | Deterministic parameterised generators with verified answers and difficulty constraints. |
| Phonics tasks | Curated word and grapheme catalogue with reviewed sound segmentation and sequence eligibility. |
| Reading passages | Original human-authored or AI-assisted draft stories; validate against the sound inventory and exception-word list, then review for naturalness and age suitability. |
| Illustrations | Original curated or AI-generated art with accessible descriptions. |
| Narration | Reviewed recordings or approved voice synthesis per the provider restrictions in Section 9; dedicated pure phoneme recordings. |
| Coach explanations | Ground in approved teaching strategies, exemplars and current activity state. |
| Progression | Deterministic mastery engine and spaced review; not an LLM decision. |

Workflow: research sources → map objectives → define skills and prerequisites → author reviewed content → run schema and content validation → publish a versioned curriculum bundle → select eligible activities at runtime. New or changed content must pass review before use. Automatic validation should detect duplicate IDs, missing prerequisites, graph cycles, unresolved references, untaught reading sounds/exception words, impossible maths items and missing assets. Track curriculum version against attempts and retain stable IDs or explicit migrations when skills change.

The parent dashboard should display coverage and skill evidence, not falsely claim that the app delivers the entire Year 1 curriculum. The coach should retrieve only relevant approved skill context, explanations, hints and next eligible activities; it must not invent learning objectives, bypass prerequisites or introduce unsupported reading content.

The coding agent must produce `curriculum.md` explaining the source mapping, progression and content quality process, alongside the initial machine-readable Reception/Year 1 skill graph and content schema. Start with a reviewed subset appropriate to Nimi, then expand to the full intended scope and later school years.

## 6. Worked example of a personalised daily adventure

**Quest:** Help Pip the fox prepare for a picnic.

1. **Phonics:** review /sh/ and build ship from grapheme tiles, if /sh/ has already been taught; otherwise introduce it with a model.
2. **Reading:** read "The dog can run." if all its words are eligible, then choose what the dog did.
3. **Numeracy:** drag five strawberries and three more into a ten-frame. Count on from five, then select 8 for 5 + 3.
4. **Transfer:** try 6 + 2 with different objects and fewer prompts if the first sum was solved independently.
5. **Reward:** earn a flower for the community garden and see a short celebratory animation.
6. **Finish:** the guide says goodbye and suggests reading a book or counting toys with a parent.

This quest is illustrative. In the real app, lessons must be generated or selected from content that fits the child's current skill state.

## 7. Adaptive learning and mastery

The adaptation engine is central to the product, not an optional enhancement.

### Observe

For every attempt, record the relevant skill, activity, item, correctness, attempt number, hints used, scaffolding provided, and whether the result was independent or assisted. Treat response time as optional diagnostic information rather than a scoring or progression condition.

### Decide

- Start at an appropriate level based on discovery activities and parent input.
- Offer mostly familiar skills, some developing skills and a small number of new challenges.
- If a learner repeatedly succeeds independently on varied examples, increase complexity or introduce a dependent skill.
- If a learner struggles, provide a concrete example, simplify the task or revisit a prerequisite.
- Reintroduce previously learned skills periodically to check retention.
- Vary examples, ordering and visuals so the child cannot progress simply by memorising a button position.

### Proposed configurable mastery model

Track each skill as **Not started → Introduced → Practising → Secure → Review due**.

An initial heuristic might require at least four independent correct answers out of the last five varied items across two sessions to mark a skill secure, followed by a later successful review. This is a tunable product rule, not a validated educational assessment.

Suggested reviews: approximately one, three, seven and fourteen days after learning, adjusted according to performance.

A correct response after a hint is useful practice, but not equivalent to an independent answer. A multiple-choice recognition task does not prove spoken decoding, spelling or expressive recall. Keep evidence types distinct.

Begin with a deterministic, explainable rules engine rather than requiring an LLM to judge progression.

## 8. Gamification and emotional design

| Mechanic | Intent |
|---|---|
| Adventure map and themed quests | Give learning a sense of purpose and discovery. |
| Stars and collectible decorations | Reward meaningful effort and let the child express creativity. |
| Companion characters | Explain challenges and encourage persistence. |
| Achievement badges | Celebrate genuine milestones, e.g. Number Bond Explorer or Sound Detective. |
| Visible progress | Show how close a quest is to completion without displaying grades. |
| Replay and choice | Encourage revisiting skills willingly. |
| Accessible celebration | Small, delightful animations and positive narrated feedback. |

Use a finite, transparent reward system. Award effort and completion without falsely marking a skill mastered. Separate world rewards from the learning record.

Avoid leaderboards, lost streaks, paid rewards, loot boxes, randomised reward wheels, time pressure, lives that run out, autoplay and endless engagement loops. No advertising or competition with other children.

On mistakes, guide rather than merely say "wrong". Example: "Let's try counting on from five. Five… six, seven, eight." Then offer another suitable example.

## 9. Experience and interface

**Primary device assumption:** a tablet or iPad, also usable on a phone and desktop. Prefer a responsive, installable web app (PWA) for the first version, subject to the coding agent's assessment.

### Art direction and design system

Follow the standalone **Wonderwood Design System** skill (`SKILL.md`, name `wonderwood-design-system`). For Claude Code, place it at `.claude/skills/wonderwood-design-system/SKILL.md` in the project. Read and apply it before designing, implementing or reviewing any child-facing UI.

The skill is the source of truth for the illustrated storybook art direction, palette, typography, original characters, responsive game layouts, motion, accessibility and visual quality checks. The app must feel like a premium children's adventure game, never a generic purple AI app or corporate dashboard. Keep the child-facing experience playful and the learning workspace clear. Use a separate, calmer style for parent controls.

Produce `design.md` and representative mockups in accordance with the skill before expanding the UI. Keep design tokens and reusable components consistent with the skill. Do not duplicate its full guidance in the intent or let the default styling of a UI framework define the visual identity.

### Child experience

- Large tap targets, clear typography, minimal written instructions, generous spacing.
- Original cheerful illustrations, a consistent palette, recognisable characters and a visually coherent world.
- Simple home screen with Today’s Adventure, Explore, My Books and My World.
- Narrated instructions with a replay button; visual equivalents for all required audio.
- One activity per screen; simple tap interactions and drag-and-drop with a tap-to-place alternative.
- British English spelling and age-appropriate pronunciation.
- Optional high contrast, reduced motion, audio controls and accessible keyboard navigation.
- No distracting animations while a word or mathematical operation is being explained.
- Consistent navigation, obvious exit/pause action and resume support.

### Audio requirements and ElevenLabs integration

ElevenLabs is the preferred provider for expressive British English narration and an eventual real-time conversational coach. Evaluate its text-to-speech service for curated instructional prompts and its ElevenAgents platform for conversational voice, turn-taking and tool interaction, subject to the approval gate below.

**Mandatory provider approval gate:** As checked on 27 November 2026, ElevenLabs requires written approval of applications intended for minors; its privacy policy also prohibits submission of under-18 voice data. Do not integrate or activate ElevenLabs for this child-directed experience, send the child's audio or personal information to it, or assume parental permission overrides these restrictions. Obtain written approval for the entire proposed child-directed use case and explicit confirmation that the proposed voice-data processing is authorised, including any STT or model providers. If only output narration is approved, use it solely within that authorisation and keep all child speech processing local. Do not deploy a live ElevenLabs agent until all relevant conditions are satisfied. Until then, use reviewed adult-recorded audio or permitted on-device TTS, with a verified on-device recogniser and bounded dialogue engine. Keep provider adapters interchangeable; validate real device compatibility and provide touch fallback. Do not use browser speech recognition unless its processing location and privacy guarantees have been verified.

[ElevenLabs use policy](https://elevenlabs.io/use-policy) · [Privacy policy](https://elevenlabs.io/privacy-policy) · [ElevenAgents documentation](https://elevenlabs.io/docs/eleven-agents/overview)

Phonics audio is especially important. Use curated, reviewed recordings of pure sounds from an appropriate British English speaker, avoiding an added "uh" on consonant sounds. Generic text-to-speech is not a reliable substitute for isolated phonemes and should not be used as the sole phonics source.

Use reviewed recordings or suitable British English TTS for narration, whole-word models and instructions. Keep sound effects quiet, short and independently adjustable.

### Voice interaction and orchestration

Voice interaction is a core MVP requirement, with a provider-independent implementation. The coach should be context-aware and able to act on the app through narrowly scoped, typed commands.

```text
Child speaks (explicit mic activation)
    → speech recognition (on-device by default)
    → constrained intent recognition / approved dialogue model
    → coach orchestrator + validated activity state
    → learning engine verifies answer or action
    → UI highlights, hints, navigation, and spoken response
    → coach voice (local audio/TTS; ElevenLabs if approved)
```

The coach receives the current quest, questions, approved explanations, permitted actions and minimal skill context. No unrestricted access to databases, browser, shell, network, external tools or parent controls.

Illustrative tool contracts (implementation details to be specified):

| Tool | Purpose |
|---|---|
| get_activity_context | Read the current activity, eligible choices and permitted hint steps. |
| submit_answer | Pass a candidate answer to the deterministic answer validator, with evidence source and recognition uncertainty. |
| request_hint | Reveal the next appropriate scaffold for the current skill. |
| repeat_instruction | Replay the approved instructions or model. |
| select_activity | Navigate to an eligible child-facing activity. |
| pause_session | Pause or end the quest and release the microphone. |
| show_visual | Select an approved explanation visual or animation. |

Validate tools against the active activity and permissions; never allow arbitrary navigation, state changes or mastery awards. Keep API credentials on a server if an approved cloud provider is later used; use narrowly scoped, short-lived session credentials where supported. Never embed long-lived provider keys in the app.

Child speech and accent variability create recognition limitations, particularly for individual phonemes, nonsense words and emerging reading. Treat uncertain recognition as no assessment, not a wrong answer. Evaluate expected spoken number/word answers on representative, consented local tests, and offer tap or parent confirmation. A standard speech recogniser is not a validated phonics assessor.

Start with spoken navigation, help requests, simple number answers and short bounded teaching exchanges. Expand to oral reading feedback only after testing. Do not retain raw audio or transcripts by default; process transiently, retain only necessary skill evidence and discard audio when the turn ends. Show clear listening states and stop capture immediately when leaving or pausing the activity. Teach with captions and touch alternatives if microphone permissions, network, speech recognition or voice synthesis fail.

## 10. Parent experience

A separate parent area, behind a parent-controlled PIN or equivalent gate, should provide:

- Profiles and starting-point settings; one child is sufficient for the MVP.
- Configurable phonics sequence, difficulty ranges, session length and learning focus.
- A weekly overview of independently demonstrated skills, developing skills and topics needing review.
- Drill-down showing recent examples, hint usage and the rationale for recommended next activities.
- Manual confirmation of spoken reading or phoneme recall; explicit microphone enable/disable, clear AI disclosure, coach voice settings, session limits and privacy controls.
- A way to replay specific skills, override the suggested starting level, and correct inaccurate records.
- Suggested 5-minute offline activities, such as counting toys, making number bonds with counters or reading a decodable book together.
- Export and reset/delete of the learner record, with confirmation.

Example insight: "Nimi can combine two groups within 10 using counters. She is practising counting on without recounting the first group. Try making 8 in different ways with Lego bricks."

Avoid percentile rankings, intelligence scores, diagnoses or promises of school attainment.

## 11. Content design and technical intent

Prefer a modular design with reusable activity engines and versioned educational content, rather than hard-coding hundreds of quiz screens.

Conceptual components:

- **Curriculum and skill graph:** subject, objective, prerequisites, teaching order and curriculum reference.
- **Content catalogue:** graphemes, phonemes, words, exception words, stories, reviewed audio, illustrations and mathematical problem templates.
- **Activity engine:** reusable listening, selection, ordering, tapping, dragging, ten-frame, number-line and reading interactions.
- **Coach orchestrator:** bounded dialogue state, activity-aware context, speech recognition and synthesis provider adapters, safe tool routing, animation state and graceful fallbacks.
- **Session planner:** selects age-appropriate items from the learner's current skill graph.
- **Progress engine:** records attempts, mastery status and review dates; explains decisions.
- **Adventure and reward engine:** quest completion, avatar and cosmetic state, independent of academic mastery.
- **Parent dashboard:** settings, evidence review and recommendations.
- **Local persistence and optional backup:** resume sessions and retain progress across reloads.

Each content item should carry an ID, content version, target skills, prerequisite skills, answer or assessment method, hints, difficulty metadata and accessible audio/visual assets. Reading items should also identify required GPCs and exception words, with reviewed phoneme segmentation where appropriate.

Use validated, original content and deterministic problem generators. Test generated maths items for valid ranges, correct answers, unambiguous distractors and representation consistency. Do not generate arbitrary phonics items solely from letter count or automatically approve reading passages using a spelling regex.

Use AI in the coach only for bounded learning dialogue and validated actions. A parent-facing AI authoring assistant may later help draft activities; review content before presenting it to the child. No unrestricted child-facing chatbot.

## 12. Privacy, accessibility and reliability

This is initially a private family app, not a commercial platform.

- Collect minimal data: nickname, settings and learning history; no school, address, full date of birth or unnecessary identifiers.
- Default to local device storage and no third-party tracking. No advertisements, public profiles, chat or social sharing.
- Keep parent functions gated; no public leaderboard or child-facing external links.
- Ensure the core learning path works without an internet connection after installation and asset caching, if achievable with the chosen platform.
- Persist progress safely; explain local storage limits and provide export/import or backup. Do not claim cloud synchronisation without implementing it.
- Obtain parent permission before enabling microphone use, cloud sync or external AI processing; no cloud processing of child data unless provider terms explicitly permit the use case, required approvals and applicable protections are in place. Use local processing by default, no retained raw audio or transcripts, and an explicit per-session microphone control. Parent approval alone does not override provider restrictions.
- Use an appropriate child-safe privacy and security design. Before any public launch, separately assess UK data protection and children's privacy requirements.
- Provide functional alternatives to drag-only actions and support screen readers, visible focus, reduced motion and audio replay.

## 13. MVP and phases

### Phase 1 — Playable learning adventure

Build a polished vertical slice rather than a large superficial product.

- Child home, animated virtual coach, avatar and three-region adventure map. Include Pip’s original rigged 2D asset, event-driven animation state machine, speech-synchronised mouth movements and contextual pointing as specified in Section 4.1.
- Interactive voice coach: spoken help, navigation, simple answers, activity-aware hints, captions and tap alternatives; local recognition/dialogue and permitted voice output first, ElevenLabs contingent on written approval.
- Gentle initial discovery activities and parent-adjustable skill placement.
- Six core activities: Sound Safari, Robot Word Builder, Story Detective, Mini-Books, Fruit Shop/Make Ten, Number Train.
- Foundational phonics review and cumulative, configurable sound progression; original decodable sentences and mini-books.
- Number recognition/counting to 100, comparison, number bonds and addition/subtraction within 10; controlled introduction to 20.
- Daily adaptive quest, hints, constructive feedback, celebrations and simple collectible garden decorations.
- Persistent progress, mastery/review rules and basic parent dashboard.
- Curated, reviewed audio assets and a sufficient varied content bank for multiple weeks of short sessions; build the voice-provider abstraction and validate local microphone privacy before child testing.
- Tablet-first PWA with usable touch and keyboard interactions.

### Phase 2 — Expand depth

- Additional graphemes, alternative spellings and exception words; additional original books and varied comprehension tasks.
- Subtraction and addition within 20, place value, skip counting and richer word problems.
- Richer adventure chapters, cosmetic choices and parent reports.
- Optional parent-controlled backup/sync and multiple children.
- More physical-world activities and wider Year 1 maths.

### Phase 3 — Explore advanced ideas

- Richer curriculum-grounded conversational coaching and reliable, consent-based oral reading assistance, evaluated for the child's accent and age; optional approved ElevenLabs real-time voice integration if all provider and privacy conditions are satisfied.
- Parent-controlled content authoring and AI-assisted content drafts.
- Printable practice sheets, further year groups or an expanded curriculum.
- Any wider distribution only after privacy, accessibility and content quality review.

Do not make backend cloud infrastructure, live AI APIs, subscriptions or multiplayer prerequisites for the MVP. The virtual coach is essential, but must also work in a bounded local mode; ElevenLabs may only be activated within documented written approval.

## 14. Definition of success

The first release is successful if:

1. Nimi can enter the app, understand narrated instructions, complete a short quest and exit without needing continuous adult intervention.
2. The experience feels like a coherent adventure, not a collection of multiple-choice forms.
3. The learning engine chooses activities based on actual skill evidence, not age alone.
4. A skill she finds difficult gets scaffolded and revisited; a skill she independently masters leads to more challenging content.
5. Reading practice never introduces unsupported GPCs or untaught exception words in independent reading mode.
6. Maths activities accurately model the meaning of numbers and operations before moving to unsupported symbolic problems.
7. Progress and earned rewards survive reloads and restarting the app.
8. A parent can identify what she has learned, where she needs support and why tomorrow's practice was recommended.
9. The app works well on a real touch device, contains no tracking or pressure loops, and lets her stop with a positive outcome.
10. The coach understands supported spoken requests, responds aloud, highlights relevant UI elements, handles uncertain speech safely and never makes mastery decisions independently. No child audio or personal data leaves the device by default, and provider integrations remain disabled until approved.

11. Pip’s animations react to actual microphone, audio and validated learning events; his gestures match current content, speech animation stops on interruption, and reduced-motion/static fallbacks preserve usability.

Measure success primarily through independent skill evidence, retention on varied items, confidence, observed enjoyment and parental feedback. Do not optimise for total screen time.

## 15. Guidance to the coding agent

Treat this document as product intent, not an exhaustive implementation contract.

Use the project-level `CLAUDE.md` and the specialised skills and subagents in `.claude/skills/` and `.claude/agents/` to coordinate specification, implementation and independent reviews. The curriculum, game design, adaptive learning, coaching, animation, educational content, voice, safety and quality-assurance skills complement the existing Wonderwood Design System. Keep the intent as the overarching product vision and avoid duplicating the skills' procedural guidance.

Before writing application code:

1. Identify assumptions, risks and ambiguities. Make reversible decisions and request clarification only where essential.
2. Create a product specification (spec.md) containing user stories, learning progression, activity rules, UX flows, data model, mastery logic, content validation, accessibility and acceptance criteria. Produce curriculum.md and the versioned curriculum dataset described in Section 5.4, with traceable source mappings.
3. Produce design.md and original visual concepts/mockups following the standalone Wonderwood Design System skill referenced in Section 9. Propose a maintainable architecture and stack, prioritising a local-first, tablet-friendly application with minimal operational burden.
4. Produce an implementation plan with milestones and a small playable end-to-end vertical slice before expanding the game.
5. Include a content manifest and validation strategy; explicitly distinguish independent reading, assisted answers, listening comprehension and parent observations.
6. Write automated tests for maths generation, eligible reading content, mastery decisions, hint handling, persistence, parent controls and core user flows. Include coach tool allowlisting, adversarial/out-of-scope dialogue, recognition uncertainty, microphone lifecycle, offline fallback and provider approval gating.
7. Test the resulting UI on phone, tablet and desktop layouts. Review phoneme audio and age-appropriate content with a parent before calling the curriculum ready.
8. Keep the intent and specification updated if implementation choices materially change the experience.

A sensible initial vertical slice: a rigged animated coach with event-driven poses, speech-synchronised mouth motion and contextual pointing that responds to supported spoken commands using local processing, a three-question phonics game, one decodable sentence activity, one interactive ten-frame addition activity, a shared progress engine and a reward that persists after refresh. Include a voice-provider interface, but no ElevenLabs child-directed deployment until written approval is obtained. Extend only after the complete loop works.

### Open decisions to confirm during specification

- Which systematic synthetic phonics programme and sound sequence is used by her school?
- Which adventure theme and characters appeal most to Nimi?
- Which device will she use most frequently?
- Is device-only storage sufficient, or is synchronisation across family devices needed?
- Who will review and record phonics audio and decodable content?
- Which on-device speech stack works reliably on the target tablet, and which coach voice/personality does Nimi prefer?
- Has ElevenLabs provided written approval for the child-directed experience and explicitly authorised the proposed processing of child voice data?

Use the suggested defaults above to make progress until these decisions are confirmed. In particular, the school phonics sequence remains unknown: use a clearly labelled provisional sequence and avoid claiming programme fidelity until it is confirmed.

## 16. Curriculum reference points

Authoritative sources for England. Use them to validate the skill graph and content before implementation; this app is supplementary practice and is not a complete validated phonics teaching programme.

- [Department for Education — Development Matters (Reception)](https://www.gov.uk/government/publications/development-matters--2/development-matters)
- [National curriculum — English programmes of study](https://www.gov.uk/government/publications/national-curriculum-in-england-english-programmes-of-study/national-curriculum-in-england-english-programmes-of-study)
- [National curriculum — Mathematics programmes of study](https://www.gov.uk/government/publications/national-curriculum-in-england-mathematics-programmes-of-study/national-curriculum-in-england-mathematics-programmes-of-study)
- [Department for Education — The reading framework](https://www.gov.uk/government/publications/the-reading-framework-teaching-the-foundations-of-literacy)
- [Department for Education — Teaching mathematics in primary schools](https://www.gov.uk/government/publications/teaching-mathematics-in-primary-schools)
- [Department for Education — Validated phonics programme criteria](https://www.gov.uk/government/publications/phonics-teaching-materials-core-criteria-and-self-assessment/validation-of-systematic-synthetic-phonics-programmes-supporting-documentation)

- [NCETM — Curriculum prioritisation in primary maths](https://ncetm.org.uk/classroom-resources/cp-curriculum-prioritisation-in-primary-maths/)
- [NCETM — Primary Mastery Professional Development](https://www.ncetm.org.uk/teaching-for-mastery/mastery-materials/primary-mastery-professional-development/)
