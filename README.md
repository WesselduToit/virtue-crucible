# Virtue Crucible Engine v1

A Codex-ready skill library for virtue-centered coming-of-age fiction, boyhood formation stories, and manhood narratives grounded in pressure rather than preaching.

Core idea: these stories work when outer tests, inner fracture, rival pressure, family models, and scene-level consequences move together. "Manliness" is treated here as governed strength in service of truth, duty, courage, and care - not swagger, lecture, or nostalgia.

The engine now carries 25 skills across seven modules. Skills prefixed `virtue-crucible-` are designed to be invoked by name and to cross-link with each other.

## Layout

Skills live in two mirrored locations so the library works across agent ecosystems:

- `.agents/skills/<skill-name>/SKILL.md` — Codex-style agent layout.
- `skills/<skill-name>/SKILL.md` — standard top-level layout for browsing on GitHub and for any agent that looks at a repo's top-level `skills/` directory.

The two trees are kept in sync; edit one and copy the change to the other (or pick one as your editing source and sync before committing).

## Modules

### Foundation
- `virtue-premise-spine`
- `protagonist-virtue-heart`
- `virtue-ladder`
- `father-son-pressure`
- `rival-shadow-pressure`

### Planning
- `virtue-arc-blueprint`
- `book-one-growth-ladder`
- `opening-hook-middle-grade` (middle-grade or upper-teen)
- `capstone-integration`

### Rival and theme
- `antagonist-pressure`
- `rival-strategy-escalation`
- `theme-and-moral-pressure`

### Drafting
- `virtue-scene-forge`
- `journal-lesson-weaving`
- `boyhood-voice-and-stakes`
- `authorial-style-imprint`
- `dialogue-and-subtext`
- `exposition-smuggling`

### Weaving and pace
- `carryover-weave`
- `chapter-rhythm`
- `emotion-cue-weaving`

### Revision
- `revision-scene-triage`
- `didacticism-triage`
- `prose-humanizer`

### Audience lock
- `sa-highschool-audience-lock`

## Source blend

- `Manvotionals` and `Art of Manliness` for the virtue frame.
- `Mastery`, `The 50th Law`, and `The 33 Strategies of War` for self-command, pressure, and strategic opposition.
- Snowflake, Swain, Truby, Cron, and other craft texts for premise, laddering, scene pressure, and cause and effect.
- Middle-grade and upper-teen calibration drawn from the project brief and the local boy-focused material.
- Craft and voice additions adapted from the sibling `dao-crucible-engine-v3` library where the patterns cross over cleanly (scene triage, chapter rhythm, exposition smuggling, emotion weaving, dialogue subtext, authorial imprint, prose humaniser, antagonist pressure, theme and moral pressure).

See:
- `RESERVOIR_SUMMARY.md`
- `STYLE_PROFILE.md`
- `.agents/references/CRAFT_CROSSWALK.md`
- `.agents/references/VIRTUE_AND_PRESSURE_PATTERNS.md`
- `.agents/skills/prose-humanizer/references/AI_TELL_PATTERNS.md`

## Suggested workflow

### Phase 1 - premise and spine
1. Build the story promise with `virtue-premise-spine`.
2. Forge the protagonist with `protagonist-virtue-heart`.
3. Turn the abstract virtues into tests with `virtue-ladder`.

### Phase 2 - pressure web
4. Build the family guidance web with `father-son-pressure`.
5. Build the rival and counterfeit code with `rival-shadow-pressure`.
6. Sharpen rival tactics with `antagonist-pressure` and `rival-strategy-escalation`.
7. Articulate the moral engine with `theme-and-moral-pressure`.

### Phase 3 - plan
8. Outline the book with `virtue-arc-blueprint`.
9. Expand it into chapters with `book-one-growth-ladder`.
10. Tune the opening with `opening-hook-middle-grade`.
11. Design the climax with `capstone-integration`.

### Phase 4 - audience lock
12. If targeting South African English-speaking high-school readers, apply `sa-highschool-audience-lock` before drafting so dialect, sport, and Christian-family texture are pinned from line one.

### Phase 5 - draft
13. Draft scenes with `virtue-scene-forge`.
14. Ground the voice with `authorial-style-imprint`.
15. Weave distinct adult voices with `dialogue-and-subtext`.
16. Move backstory through action with `exposition-smuggling`.
17. Integrate mentor talks and journal entries with `journal-lesson-weaving`.
18. Calibrate readability and embodied stakes with `boyhood-voice-and-stakes`.

### Phase 6 - weave and pace
19. Enforce earlier-virtue reuse with `carryover-weave` from the second test onward.
20. Control expand-versus-compress and chapter hooks with `chapter-rhythm`.
21. Keep emotion embodied with `emotion-cue-weaving`.

### Phase 7 - revise
22. Audit scenes for structure with `revision-scene-triage`.
23. Strip sermon, repetition, and hollow uplift with `didacticism-triage`.
24. Remove AI-tells without sanding the voice with `prose-humanizer`.

## Engine laws

1. Every virtue must be dramatised before it is explained.
2. Every lesson must cost status, comfort, certainty, or ease.
3. The father, grandfather, mentor, and rival must model different codes, not the same sermon in different mouths.
4. The rival should embody counterfeit manliness, not cartoon evil, and his tactics should change across the book.
5. Journal entries crystallise pressure; they do not replace scene work.
6. The capstone virtue must integrate the earlier ones under live pressure, and every chapter from the second onward must reuse at least one earlier virtue.
7. Middle-grade and upper-teen stakes still need strategic seriousness: school, family, friendship, and reputation are not "small" to the protagonist living them.
8. Do not confuse passivity with goodness or aggression with strength.
9. Regional voice, Christian-family texture, and cultural defaults are load-bearing; do not sand them off for imagined neutrality.
