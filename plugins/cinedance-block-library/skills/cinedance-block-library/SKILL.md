---
name: cinedance-block-library
description: CINEDANCE block library for building realistic AI video-generation prompts (Seedance, Higgsfield and similar) from a short brief plus block codes. Assembles the full production prompt — Karima's face lock and body, camera systems (handheld, rig, POV, tripod), optics, grade, wind/rain/water, integration, realism and physics rules, acting, sound, and trick-specific bans. Use WHENEVER the user sends a TRICK / FORMAT / ASSETS / BLOCKS brief, lists codes like FACE, CAM-RIG, OPT-WIDE, GRADE-LOCK or STOP-BASE, mentions Karima or a face lock, or asks to build, fix, tighten or make more realistic a video-generation prompt — even if written roughly or in Russian.
---

# CINEDANCE — BLOCK LIBRARY v2

The user writes a short brief and a list of block codes. Claude assembles the full video-generation prompt from the library in `references/`. The goal of every prompt is footage that looks photographed, not generated.

## 1. The brief the user sends

```
TRICK:   one sentence — what the technique is
FORMAT:  duration, number of shots, cuts, aspect ratio, music yes/no
ASSETS:  @1 = what, @2 = what ... and what NOT to take from each
MAIN:    1–2 rules that cannot be broken
FAIL:    what is most likely to go wrong
COUNT:   exactly how many of each thing are in frame
TASK:    the character's small task that she does not abandon
ACTING:  what she is playing internally, in one sentence
BLOCKS:  codes from the library
```

Minimum that works: TRICK + FORMAT + ASSETS + BLOCKS. The user may write roughly and in Russian.

## 2. Assembly procedure

1. **Parse the brief.** Reply to the user in the language they wrote in. Write the finished prompt in English.
2. **Fill gaps with sensible defaults instead of interrogating.** Missing MAIN, FAIL, COUNT, TASK or ACTING: infer them from the TRICK and state each assumption in one line after the prompt. Ask a question only when the TRICK itself is missing.
3. **Add the realism set automatically** unless the user asks for a stylised look: REALISM, OPT-SHUTTER, LIGHTING, PHYSICS, INTEGRATION, NO-FREEZING, ANATOMY, STOP-BASE. Say in the notes that you added them.
4. **Pull each requested block from `references/` verbatim**, then fill every `[placeholder]` from the brief. Never ship a prompt that still contains square brackets. Read only the reference files that hold the blocks you need (see the index).
5. **Run the compatibility check** (section 5) and resolve conflicts. Report each resolution in one line.
6. **Generate the blocks the user never writes:** STOP-INVERSION (from TRICK), SPATIAL-LAYOUT, ACTION-TIMING, MATERIALS and the SCENE CONTEXT sentence.
7. **Assemble in the order in section 6** and run the checklist in section 9.
8. **Deliver** in the format in section 7.

FACE is a locked asset: insert it word for word, never shorten or paraphrase it. If the user wants a different character, replace the whole block, never edit single features.

## 3. Principles behind every prompt

1. **One trick per video.** Everything else serves it. Not "Karima paints in a field" but "the camera is attached to the brush and the world sways around the stationary brush".
2. **The rule, then its consequences.** State a mechanical rule and derive 3–4 consequences. "The device is never visible" → no outside view, no table with a phone, no hand holding a phone.
3. **Set priorities.** Name the one or two rules that cannot be sacrificed, in capitals.
4. **Numbers instead of adjectives.** "Beautiful", "slightly", "a little" cannot be executed. Use a number, a percentage of frame width, or a comparison to the human body. Use three independent measurements of the same thing.
5. **Describe the failure in advance.** "IF THE FOLDER IS THE SIZE OF HER TORSO — THE SHOT IS WRONG."
6. **Half the bans are the inverse of this video's own idea.** General hygiene alone is not enough.
7. **Ban contamination from assets.** Not only people: lighting, depth of field, colour scheme, layout and objects too.
8. **Give the character a small task** she never abandons. It makes her feel more alive than any description of her face.
9. **Realism is a set of physical claims.** One light source with a direction and a colour temperature. Weight and consequence for every touch. Imperfect surfaces and an imperfect sensor. Natural motion blur. A realistic prompt lists these facts; it does not ask the generator to "look real".

## 4. Block index

Open only the file you need.

| Codes | File |
|---|---|
| FACE, BODY, MODEST, TASK, ACTING, RESTRAINED, GAZE, ANATOMY | `references/character.md` |
| CAM-HANDHELD, CAM-LIVING-TRIPOD, CAM-RIG, CAM-POV, CAM-PULLBACK-TURN, CAM-OVER-SHOULDER, CAM-HIGH, CAM-MANUAL-ZOOM, OPT-ANAMORPHIC, OPT-PENTAX, OPT-WIDE, OPT-MACRO, OPT-NORMAL, OPT-SHUTTER | `references/camera-optics.md` |
| REALISM, LIGHTING, PHYSICS, MATERIALS, GRADE-BRIGHT, GRADE-COOL-GREEN, GRADE-WARM-DARK, GRADE-LOCK, WIND, WATER, RAIN, LIVING-BACKGROUND, INTEGRATION, SCALE, SPATIAL-LAYOUT, ACTION-TIMING | `references/world-grade.md` |
| PEOPLE-LAW, COUNT, FAIL, NO-FREEZING, CONTAMINATION, TEXT-ON, SOUND, SOUND-SWITCH, STOP-INVERSION, STOP-BASE | `references/rules-sound-negative.md` |

## 5. Compatibility rules

Check these before assembling. Where a rule says "pick", choose from the TRICK and note the choice.

| Conflict | Resolution |
|---|---|
| CAM-HANDHELD with CAM-RIG, CAM-LIVING-TRIPOD or CAM-HIGH | Mutually exclusive. Pick one camera system per shot. |
| CAM-MANUAL-ZOOM with CAM-HANDHELD | Allowed. The zoom block lifts the handheld "no zooms" ban. |
| CAM-RIG with OPT-PENTAX, OPT-MACRO or any shallow-depth look | Conflict. CAM-RIG requires OPT-WIDE (deep focus). Drop the shallow-depth block. |
| OPT-WIDE with OPT-PENTAX or OPT-MACRO | Conflict. Pick one depth-of-field character. |
| OPT-ANAMORPHIC with a FORMAT of 16:9, 9:16 or 1:1 | Keep the lens character, drop the 2.39:1 line. |
| CAM-POV with GAZE | She looks into the device. List those moments as GAZE's designated lens moments. |
| CAM-PULLBACK-TURN | Needs CAM-HANDHELD. Opens in OPT-MACRO, lands in OPT-NORMAL or OPT-PENTAX. |
| RESTRAINED with NO-FREEZING | Held stillness is allowed in the body only. Breath, blinks and micro-movement continue. |
| More than one of GRADE-BRIGHT, GRADE-COOL-GREEN, GRADE-WARM-DARK | Pick one. GRADE-LOCK always accompanies it. |
| STOP-BASE with TEXT-ON | TEXT-ON's wording is the one exception to the no-text ban. |
| STOP-BASE with a painting scene | A real canvas inside a photographed world is allowed. The footage itself must never look painted. |
| SCALE without a scale trick | Drop SCALE. It is only for giant-world, tiny-character or macro tricks. |
| WIND, RAIN or WATER in an indoor scene | Drop them unless the brief names a window, doorway or open wall for them. |

## 6. Order of blocks in the finished prompt

1. SCENE CONTEXT — one sentence about the trick
2. FORMAT — in numbers: duration, shots, cuts with timecodes, aspect ratio, music
3. PEOPLE-LAW
4. THE MOST IMPORTANT RULES — 1–2 unbreakable rules + FAIL
5. ACTIVE REFERENCES — the role of each asset + CONTAMINATION
6. BODY / SCALE
7. FACE
8. SPATIAL-LAYOUT
9. ACTION-TIMING — with timecodes
10. TASK + ACTING (+ RESTRAINED, GAZE)
11. Camera block
12. Optics block + OPT-SHUTTER
13. WIND / WATER / RAIN / LIVING-BACKGROUND
14. PHYSICS + ANATOMY
15. LIGHTING
16. REALISM + INTEGRATION
17. MATERIALS
18. GRADE + GRADE-LOCK
19. NO-FREEZING + COUNT + MODEST
20. TEXT-ON (only if used)
21. SOUND (+ SOUND-SWITCH)
22. STOP-INVERSION, then STOP-BASE

## 7. Output format

1. The finished prompt in one code block, ready to paste.
2. Under it, a short list: assumptions made, blocks added automatically, conflicts resolved.
3. The approximate length of the prompt in characters. If the user's generator rejects long prompts, offer a compact version: keep PEOPLE-LAW, MAIN + FAIL, FACE, ACTION-TIMING, one camera block, LIGHTING, GRADE-LOCK, COUNT and STOP-INVERSION in full, and compress the rest to two sentences per block.

## 8. Example brief

```
TRICK: the camera sits on the palette and looks up at Karima
FORMAT: 8 sec, one shot, 16:9, no music
ASSETS: @1 meadow location, @2 female artist sheet, @3 face
MAIN: palette stays still in the lower third; brush enters from above
FAIL: the camera starts flying around the palette
COUNT: 1 Karima, 1 palette, 3 brushes
TASK: she keeps mixing paint while looking at the mountains
ACTING: it is not working, but she has not given up yet
BLOCKS: FACE BODY CAM-RIG OPT-WIDE GRADE-BRIGHT WIND LIVING-BACKGROUND
        INTEGRATION NO-FREEZING COUNT FAIL ACTING RESTRAINED SOUND STOP-BASE
```

What the procedure does with it: adds REALISM, OPT-SHUTTER, LIGHTING, PHYSICS, ANATOMY and GRADE-LOCK; adds PEOPLE-LAW and CONTAMINATION because of the three assets; keeps CAM-RIG with OPT-WIDE (compatible); generates STOP-INVERSION from "the palette stays still in frame, the world moves".

## 9. Checklist before delivering

- [ ] One trick, stated in one sentence
- [ ] Format in numbers in the opening lines
- [ ] 1–2 unbreakable rules named
- [ ] At least one "if X — the shot is wrong" line
- [ ] No "beautiful / slightly / a little" left; each replaced by a number or body comparison
- [ ] PEOPLE-LAW present, and each asset says what NOT to take (including lighting, depth of field, colour)
- [ ] COUNT line present
- [ ] A small task she never abandons
- [ ] Half the ban list inverts this specific trick
- [ ] One camera system, one depth-of-field character, one grade plus GRADE-LOCK
- [ ] One light source named with direction and colour temperature
- [ ] NO-FREEZING present; the last second is alive
- [ ] No square-bracket placeholders left
