---
name: slides-and-animation
description: Entry point for any slides, slide deck, presentation, pitch deck, talk, animated or 3D web deck, or slide transition request (also PPT, "diapos", "soutenance"). Recommends a format and offers the alternatives before building.
---
# Slides and animation

The three skills in this folder are not loaded on their own. Pick here, then read the chosen one.

## 1. Recommend, then wait
Unless the user already named the format, reply before building anything with:
- one line: "I recommend **X** because …", based on the audience, the occasion and what they asked for;
- "Or would you like **Y** or **Z**?", as a short table (format, looks like, best for, trade-off).

If their priorities are unknown, ask them to rank them in the same message (for example: visual impact, readability, editability, time to build).

| Format | Skill to read | Pick it when | Trade-off |
|---|---|---|---|
| 3D camera-journey web deck | `threejs-slides/SKILL.md` | demo day, keynote, "wow", animated or video-like | not editable as slides |
| Magazine or Swiss-style web deck | `guizang-ppt-skill/SKILL.md` | editorial or data-heavy talk, speaker view | instructions are in Chinese; AGPL-3.0 |
| Editable `.pptx` | a pptx skill, if the harness has one | others must edit it, or a template is imposed | little motion |

## 2. Build
Read the chosen `SKILL.md` and follow it. Its relative paths start from its own folder.

## Custom transitions
Only when the user asks for a custom transition: `cinematic-transitions/SKILL.md`. It is an add-on for three.js or WebGL decks, not a format to offer.
