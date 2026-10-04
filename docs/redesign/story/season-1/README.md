# Season 1 review packet (Chapters 1–3)

**For:** Jon  
**Date:** 4 October 2026  
**Scope:** Part 1’s free chapters and the paywall cliffhanger. The full-season packet (bible §11) comes after Chapters 4–60 are drafted.

Authority order: `docs/redesign/decisions.md` → `story/canon.md` → `story/bible.md` → `story/strengths.md` → `story/prompts.md`.

---

## What to read

| Read in full (about 25 minutes aloud) | Skim |
|---|---|
| `s1-ch01.md` · The Fox at the Window | `arc.md` (shape of all 12 parts) |
| `s1-ch02.md` · I'll Help! | `parts/part-01.json` (this week’s sheet) |
| `s1-ch03.md` · The First Night on the Keepers' Way | `outline.json` (job list for Ch 1–3) |

Read the chapter-book telling first. The picture-book telling is underneath it in the same file. Pause & ask and the last page sit after both tellings.

Checker status (sample family): **Ch 1–3 all PASS** (warnings only; see each file’s Packet card).

---

## Checklist while you read

Tick these as you go (bible §11’s ten questions, trimmed for three chapters):

1. [ ] Would I happily read this to my own three?
2. [ ] Is each child’s act real, and does it change what happens?
3. [ ] Does the youngest do real things, not token ones?
4. [ ] Is there a laugh in every chapter?
5. [ ] Does any page preach, shame, or praise who a child is instead of what they did?
6. [ ] Is anything too scary for a 3-year-old at bedtime? (all three are fear level 2, turning warm)
7. [ ] Do Ember, Grandma Ruth and Hild sound like themselves?
8. [ ] Are the classical echoes quiet enough that a child would never notice a lesson?
9. [ ] Does the Chapter 3 ending make me want Chapter 4 / accept a paywall?
10. [ ] Is anything here I’d be uncomfortable seeing on a real family’s fridge?

---

## Where the classical engine shows

| Chapter | Golden mean (Brave) | Echo | Virtue rewarded |
|---|---|---|---|
| **1** | At the dim pantry: middle child nearly dashes in; eldest shuffles to the fire; youngest speaks first (“I’ll help!” / “Lantern up!”) | Odyssey 1 shape: stranger welcomed and fed before questions (“Food first. Questions after.”) | Clara’s welcome and fetch earn Ember’s thanks and a place by the fire; everyone sleeps warm |
| **2** | Too little: four “Not I”s (busy + one frightened window). Too much: Will runs into the dark with no light. Middle way: “I’ll help… with a proper light, and all of us together.” | Little Red Hen + Belling the Cat, reversed (nobody shut out; Will gets a job) | Hugh’s measured offer is met with Grandma’s “Nobody’s too small… nobody alone”; Will rings home proud, not mocked |
| **3** | Pull to rush on vs pull to run home; middle way: stop, ask the pocket question, find the lee | Odyssey 2 shape, reversed: they leave with Grandma’s yes, hugs, and a scarf cast on | Stopping protects the flame; Alfie becomes the wall; Clara spots the stone; Ember trusts them with “The way on is yours.” |

---

## Open questions (most important first)

Grouped from chapter `flags_for_jon`, bible §11, and prompts.md §15. Answer these before lock.

### Story / canon calls
1. **Season shape** — Confirm 12 weekly parts × 5 nightly chapters (≈60 / season).
2. **Parents away** — Kids stay with Grandma while Mom and Dad are on the winter drove; home for the final feast. Keep?
3. **Chapter 3 “ends warm”** — Canon’s paywall close is split into four one-speaker paragraphs; checker reads p35–p38 as one unit. Approve that, or rewrite the last paragraph to name every child before the hook? (bible §11 item 9)
4. **“Sleep now.” speaker** — Canon has no speaker after the split. Leave it, or make it Ember’s?
5. **Vote 1 → Chapter 4** — Ch 3 settles them in the lee, then Vote 1 moves the flame. OK if Ch 4 opens with the wind swinging round the stone?
6. **Pause & ask placement in Ch 1** — Canon §8 sample puts it early; full chapter puts it after the cheese rind (55%). Which does the marketing sample show?
7. **Place names & Hild** — Keep real English place names (Wardlow, Ashcombe…) and mentor name Hild (fallback Wynn)?
8. **Two grandparents / remembered grandparent** — Ch 1 flags how Ember-understanding and the beacon-as-grandmother line should work for those setups.

### Product / legal (not blocking this read)
9. **Founding price duration** — $39/yr for first 500: for life, or first year only?
10. **Trademark** — “GRIT AND GRACE” (Westminster School). Attorney before launch.
11. **Voice / BIPA** — Written release; ElevenLabs terms for under-13 products; privacy lawyer before any public family records.
12. **House Bible translation** — Needed before verse cards print exact wording.

More detail lives under each chapter’s **Flags for Jon** section and in `HANDOFF.md`.

---

## How to leave notes

Number every note by chapter and paragraph, e.g. `Ch 2 ¶39` or `Ch 3 picture 8`.

Mark each note:

- **Must** — fix before lock  
- **Should** — fix unless there’s a good reason (I’ll reply with the reason)  
- **Idea** — this season or later  

Paste notes here, in comments on the rendered `.md` files, or as a plain list. I’ll answer every note with what changed.

---

## Private copy (your kids’ names)

Never commit anything under `docs/redesign/private/`.

```bash
S=docs/redesign/story
for N in 1 2 3; do
  python3 docs/redesign/tools/render-chapter.py \
    $S/season-1/source/s1-ch0$N.json \
    --blocks $S/season-1/source/s1-ch0$N.blocks.json \
    --pictures $S/season-1/source/s1-ch0$N.pictures.json \
    --family docs/redesign/private/family-profile.json \
    -o docs/redesign/private/season-1/s1-ch0$N.md
done
```

---

## Hear Chapter 1 in your voice

Follow `docs/redesign/voice/README.md`. After the private render above, point the lab at it:

```bash
# in .env.local
STORY_CONTENT_DIR=docs/redesign/private/season-1
VOICE_ENGINE_ENABLED=true
VOICE_LAB_SECRET=…   # openssl rand -hex 24
VOICE_FAMILY_FILE=docs/redesign/private/family.json
ELEVENLABS_API_KEY=…
```

Then `npm run dev` → http://localhost:3000/voice-lab

---

## Test families (slot system)

Three edge-case families rendered for Chapter 1 under `test-families/`:

| Folder prefix | Shape |
|---|---|
| `only-girl-grandpa` | Only child, girl 6 with glasses; Grandpa; no parents set |
| `girl-eldest-three` | Three children, girl as eldest |
| `two-kids-one-parent` | Two children; one parent (Mama); Nan (no grandparent person) |

Each has a `.json` family file and a `*-s1-ch01.md` render. Checker: slot/render/md checks pass; `canon.text` is always verified against the sample family (Hugh/Alfie/Clara), not the test names.

---

## After you sign off on 1–3

1. Work Must notes into the source JSON, re-render, re-check.  
2. Voice milestone (above).  
3. Draft Chapters 4–60 via the prompt kit.  
4. Full-season review packet (bible §11: 14 chapters + variants + trials).
