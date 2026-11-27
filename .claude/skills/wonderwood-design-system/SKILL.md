---
name: wonderwood-design-system
description: Design, prototype, implement and visually review child-friendly educational adventure games and learning interfaces, especially Wonderwood/Nimi's Learning Adventure for Reception and Year 1. Use for art direction, component styling, typography, colour tokens, character design, game screens, responsive layouts, accessibility, and visual QA. Avoid generic AI and SaaS interfaces.
---

## Workflow

1. Read the product intent and existing UI, if any. Preserve functional learning requirements and the established visual identity.
2. Establish or inspect design tokens, typography specimens, original character art, illustrated regions, iconography and the component states. Use the proposed defaults below unless an existing approved direction supersedes them.
3. Design representative child flows before implementing large numbers of screens. Separate the playful adventure experience from parent settings.
4. Implement reusable, accessible components and test actual screenshots at tablet and phone sizes. Inspect the visual quality gate before calling work complete.
5. For a new design direction, capture a small set of concept mockups in `design.md`; for a narrow edit, preserve the direction and perform the relevant visual checks without redesigning unrelated screens.

# Wonderwood design system

**Design intent:** The learner should want to open the app because it looks like a beautifully illustrated children's adventure game. The visual design is a product requirement, not an afterthought. Aim for a playful, premium picture-book aesthetic with tactile, hand-crafted qualities, expressive original characters and a world she can explore. Avoid making the child-facing experience feel like business software, a chatbot or a collection of digital worksheets.

**Working creative direction: Wonderwood, a living illustrated storybook.** Think layered paper-cut landscapes, soft rounded shapes, painted textures, oversized flowers, woodland animals, friendly buildings and winding paths. Use a little visual imperfection and personality in illustrations, while maintaining precision in educational content. This is a proposed direction; validate the theme with the learner and allow them to choose between a small set of original character concepts. Do not recreate existing commercial game artwork, branding or interfaces.

## Visual language and colour

Use a warm, bright, carefully balanced palette of natural and playful colours, with each learning region having a distinctive identity. Example starting tokens (test contrast before use):

| Role | Suggested colour | Use |
|---|---|---|
| Storybook paper | Warm cream #FFF6DF | Main canvas and calm learning surfaces |
| Ink | Deep forest #203C35 | Text, outlines and high-contrast labels |
| Brand / forest | Leaf green #319768 | Sound Forest, natural accents |
| Story Village | Ocean blue #3387C7 | Story region and reading accents |
| Number Kingdom | Sunny orange #ED9B36 | Maths region and number activities |
| Celebration | Golden yellow #F4C64E | Stars, quest rewards and badges |
| Secondary accent | Watermelon coral #E76D58 | Friendly character details and selected controls |
| Sky | Pale blue #DFF1FA | Environment and background scenery |

Use coloured illustrations and distinct regional scenes for excitement; keep the actual learning workspace quieter, with solid, light surfaces and strong text contrast. Choose button foreground/background combinations based on measured accessibility, not the decorative palette alone. Never communicate correct/incorrect, world identity or microphone state solely through colour.

**Explicit anti-patterns:** generic purple/indigo AI gradients, glassmorphism, glowing neon orbs, stock AI imagery, excessive pills, uniform grids of SaaS-style cards, dense dashboards, black-and-purple cyber aesthetics, default component-library styling, gratuitous emojis, and a chat-window-first interface. Do not replace art direction with random bright colours, excessive confetti or decorative clutter. No default framework fonts or generic AI app template as a shortcut.

## Typography

Use a deliberately designed two-family type system, with a third specialised educational font only if necessary.

- **Display / brand:** use a warm rounded, bold, expressive typeface (e.g. evaluate Fredoka or Baloo 2) for short headings, world names, celebratory phrases and illustrated signage. Make the lettering feel like part of the storybook; avoid all-caps paragraphs.
- **Interface / instructions:** use a highly legible rounded humanist sans serif (e.g. evaluate Nunito) for buttons, instructions, captions and the parent area. Use normal sentence case, generous line spacing and strong contrast.
- **Learning glyphs:** use a separately configurable education-friendly font whose lower-case letterforms and numerals match the learner's school teaching convention. Review single/double-storey a and g, b/d/p/q distinctions, clear I/l/1 and O/0 differentiation, and unambiguous 6/9, +, − and =. Do not assume the display font is appropriate for phonics. Keep grapheme and whole-word letterforms consistent within learning activities. Verify the font's licensing, available weights, glyphs and local/offline availability before choosing it.
- **Tablet typography starting point:** world titles 36–48 px; activity heading 26–34 px; controls and captions 18–24 px; reading words and sums 52–80 px when shown in isolation; passages approximately 26–34 px with comfortable line height. Adjust to device size, accessibility settings and actual reading comfort.
- Avoid cursive, decorative glyphs, tightly tracked text, excessive uppercase and overly faint text during learning. Support text resizing without clipped words or inaccessible controls.

## Illustration and original visual assets

Create a coherent original asset library before implementing all learning screens. A small set of high-quality assets used consistently is preferable to a large set of disconnected images.

- Pip needs an identifiable silhouette, friendly facial expressions, a consistent colour scheme and animation-ready poses for greeting, listening, speaking, thinking, encouraging and celebrating.
- Create three distinct illustrated regions: a woodland sound trail, a village of books and a sunny kingdom of gardens, markets and number trains. Use a common illustration style and scale.
- Produce illustrated collectible objects, game props, numeracy manipulatives, grapheme tiles, map landmarks, badges and a small icon system with consistent line weight and corner shapes.
- Use original or appropriately licensed assets. Image generation may support illustration and sprite creation, but use a shared character sheet, palette and consistent prompts; inspect outputs for malformed objects and style drift.
- Do not use generated images containing baked-in educational text, mathematical symbols, counts or answer choices. Render learning text and mathematical quantities from structured data and accessible UI so they are always correct.
- Organise art by region and component with reusable assets, efficient responsive formats, transparent sprites where needed, local caching and accessible labels. Do not use emoji as the final primary illustration style.

## Screen and interaction composition

| Screen | Visual direction and hierarchy |
|---|---|
| Welcome / home | A full illustrated scene with Pip greeting the learner; one prominent illustrated doorway or sign for Today's Adventure, and clear secondary choices for exploring, books and the garden. |
| World map | An explorable landscape with three visible landmarks linked by winding paths, not three interchangeable dashboard cards. Large labelled hotspots work without precise dragging or reading. |
| Phonics | A calm, large central grapheme or word; oversized tactile tiles, sound-slot indicators and an obvious listen/repeat affordance. Pip sits nearby, never overlapping the word. |
| Reading | Open-book composition with generous text space; illustrations complement comprehension after independent decoding and never provide an unintended shortcut to the target answer. |
| Numeracy | A playful scene with accurate manipulatives (apples, counters, blocks, ten-frames), a clear equation and one obvious next action. Real counters animate into place to demonstrate meaning. |
| Coach interaction | Pip is an animated in-world guide, not a floating chatbot bubble. Display a large mic control with clear listening/speaking states, captions and a visible mute/stop control. |
| Rewards / My World | Delightful tangible collectibles placed in a personal garden or home; a short, celebratory transition to a natural session ending. |
| Parent area | Separate, calmer and more structured visual language, with clear data and settings; keep the child-facing world free of analytical dashboards. |

Design the child flow landscape-tablet first, while supporting portrait tablet and phone orientations. Preserve the central activity and coach area on smaller screens. Make the primary action recognisable through shape, illustration, text and optional audio. Avoid nested menus and scrolling on the primary learning workspace where possible. Use generous touch targets (prefer 56–64 CSS px for primary controls), spacing and a clear focus state, with alternatives to precision gestures.

## Motion, sound and delight

- Give Pip an expressive idle pose, short entrance, speaking animation, listening pose and gentle thinking indicator. Make microphone and speaking state reflect actual application state, not an arbitrary looping animation.
- Animate educational transformations such as combining groups, grouping ten ones or highlighting graphemes. Give the learner enough time to observe the movement and replay it.
- Use small, tactile button feedback, quest transitions and short celebrations for accomplishments or sustained effort. Keep background motion minimal during decoding and problem solving.
- Use a coherent, gentle sound palette: soft clicks, short chimes and distinct success cues. Never use harsh buzzers for mistakes. Keep background music optional and off or subdued while phonics audio plays.
- Provide reduced-motion mode, a quiet mode, captions and controls for stopping audio; no flashing, autoplay loops or time-pressure effects.

## Implementation and design quality gate

Create a project design brief (`design.md`) and implement the design system before scaling the full app. The brief should include a moodboard or original visual concept, palette with contrast checks, typography specimens including educational letterforms, character sheet, icon and illustration style, spacing/touch targets, component states, screen mockups and responsive behaviour.

Prototype at least four key screens: the illustrated home/map, one phonics or reading activity, one interactive numeracy activity and the conversational coach's listening/help state. Test them at real tablet and phone sizes. Show the parent the direction before scaling the art assets or creating dozens of screens.

Implement reusable design tokens and purpose-built components. A component library may support accessible primitives, but default visual styling is not acceptable. Prioritise custom illustrations, map layout, instructional tiles, manipulatives and Pip's states over a generic layout dressed up with colours. Capture screenshots for visual QA; review actual typography, contrast, art consistency, interaction states, content readability, responsiveness and whether the screens look like a children's adventure rather than enterprise or AI software.

**Visual acceptance criteria:** The learner can identify the three worlds from illustrations alone, recognise how to start and exit a quest, recognise when Pip is listening, and distinguish instruction text from words she is learning to read. The parent should recognise a consistent, original art direction across the app. The app must remain attractive when animations are disabled and usable without audio. Ask the learner which character and scene she likes through a short, voluntary parent-observed trial; do not optimise the design for addictive use.
