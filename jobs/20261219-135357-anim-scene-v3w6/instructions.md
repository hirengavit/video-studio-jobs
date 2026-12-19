# Fix animated scene s286

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s286" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s286), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s285.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `myth-fact` (Myth vs fact): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: myth-fact: the myth (strike one word with words:, or the whole line dimmed), the Hindi wrong-reasoning line, the fact, the highlighted word, one or two reason lines (English + Hindi), the postmark word.

## What to change

The current file is `inputs/current/s286.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The myth/fact idea is right and the beats follow the voice:
- The strike on "हर कदम" and the slate cross come by 3.31, just after the voice says "हर कदम पर" (~1.8–3.0).
- The fact card arrives with "मकसद" (4.47; the voice says it at 5.1).
- "compensation" highlights at 6.57, and the voice says it at 6.6.
- "न रखे" is underlined at 9.59 (voice ~9.0–10.9).

The fact card's text layout is broken.

1. The fact text wraps into three ragged lines with big holes ("मकसद: कोई / compensation  और  item, / दोनों अपने पास      न रखे"), and the right half of the card is empty. Lay it out as one text block from x 520 to x 1700:
   - line 1 "मकसद:" (red heading, 52 px);
   - lines 2–3 "कोई compensation और item, / दोनों अपने पास न रखे" at 56 px, with normal word spacing and line-height 1.3.

   The highlight and underline spans then sit directly on their words.
2. Scale `scales-icon` from 0.8 to 1.2 at x 260, centred vertically in the fact card (y 520–960), so the picture balances the text instead of sitting small in the corner.
3. The pills "भ्रम" and "सही" render at about 22–24 px. Make each pill 150×56 with 34 px Noto Sans Devanagari text, still slate and green.
4. The fact card leaves the bottom 60% of the screen empty until 4.47 while the myth sits alone. Make the myth card taller and its text bigger while it is alone: text 64 px, card y 200–480. Keep the fact card's slide-up at 4.47.

The scene lasts 10.93 s: every time in it is between 0 and 10.93.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s286.html`: one `<section class="vs-scene" id="s286" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
