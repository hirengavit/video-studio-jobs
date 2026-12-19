# Fix animated scene s292

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s292" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s292), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s291.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `recap-card` (Recap envelope): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: recap-card: title and seal number; 3 or 4 rows (English term, Hindi term, fact pill); pills can hold a date, a number or a short Hindi phrase.

## What to change

The current file is `inputs/current/s292.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
Rows 1–3 are clean and land on their words ("10 दिन" at 1.9, "8वें दिन" at 4.3, "पहुँचने से" at 6.1–8.2). Row 4 is the problem. Its "Insurance ≠ permission" pill appears at about 8.5–10 s, but the voice says "permission" only at the very end of the scene (and in s293). Both the pill and the "Duty = tax" chip are tiny (about 32 px and 28 px), and "Insurance" is written twice in the row.

1. Row 4 pill: change "Insurance ≠ permission" to "सिर्फ postal risk" and bring it in on "postal risk" (about 9.0 s). Set it at the size of the other pills (about 44 px, Noto Sans Devanagari with Inter for postal risk). Don't show "permission" before the voice reaches it; s293 row 1 already carries "Permission / अलग से चाहिए".
2. Row 4 label: replace the Hindi line under "Insurance" (currently सिर्फ postal risk, which repeats the pill) with its translation "बीमा", 40 px, #6f6a63.
3. "Duty = tax" chip: rewrite it as "Duty = सिर्फ tax" and bring it in on "duty" (about 11.4 s). Make it 40 px or more, either as a second pill in a taller row 4 (raise the row height to about 150 px and extend the card bottom to y 1000) or beside the first pill. Keep at least 12 px between the two pills, with no overlap.
4. Keep tick 4 at 12.56, after both pills have settled.

The scene lasts 12.72 s: every time in it is between 0 and 12.72.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s292.html`: one `<section class="vs-scene" id="s292" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
