# Fix animated scene s104

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s104" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s104), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s103.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s104.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam matches s103 (rows 1–2 held). Row 3 and "forfeited" land on their words, and row 4 writes along "गिनती ... आखिरी दिन से". The cut to #notall comes on "पर paper IPO की", with each phrase written as it is spoken.

Fixes:
1. Meaning: striking "अपने-आप लागू" and writing "नहीं" leaves "paper IPO की हर प्रक्रिया eIPO पर ~~अपने-आप लागू~~ नहीं". That reads as "no paper process applies to eIPO", which contradicts s102–s103 (some rules do apply). Don't strike. Write "नहीं" in bold slate #4b4f58 right after "लागू" at 13.0 s, so the line reads "eIPO पर अपने-आप लागू नहीं". Put the one annotation as a yellow underline under "हर" (or "अपने-आप").
2. Row 4 is complete only ~1.3 s before the 8.42 s cut, so the full four-row list barely reads. Start writing row 4 at 3.9 s with "गिनती:" (planned 3.92 s; it now starts ~5.3 s) and finish "...आखिरी दिन से" by ~7.0 s. Keep the highlight on "आखिरी दिन" at 7.04 s.
3. "ज़ब्त" under "forfeited" renders at ~24 px. Set it to 34 px #6f6a63, 1.3× line height below "forfeited", and check that it clears the row-3 bottom line.
4. On #notall, "eIPO" sits alone at line start for ~1 s before "पर" (frame 11.4 s). Write "eIPO पर" as one unit on its word so the second line doesn't show a fragment.

The scene lasts 14.12 s: every time in it is between 0 and 14.12.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s104.html`: one `<section class="vs-scene" id="s104" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
