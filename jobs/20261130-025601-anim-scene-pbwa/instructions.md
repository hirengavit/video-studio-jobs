# Fix animated scene s256

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s256" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s256), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s255.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s256.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The office-account column fills on "office account, table में है" (0.78, spoken 0–3.4), so every row the screen notes give (POSA · CXFER · SOLID+MXSBP, PPF · CPDTM or CPWTM, REVRS · SOLID+MXPPP, SSA · CPDTM or CPWTM, REVRS · SOLID+MXSSP) is on screen, complete and correct. "Authorised PA" arrives at 3.37 on its word, and "खाते के पहले लेनदेन की तारीख" at 6.89 (spoken 6.9–8.7). The seam is clean. But HACLI, the menu the voice names at about 3.4–6.9, appears only as tiny lettering on a finacle-screen at scale 0.25 (about 20 px), so a phone viewer never reads it.

1. HACLI: keep the finacle-screen, but raise its scale to 0.4. At 4.87 also write "HACLI" beside it as a menu chip, in Inter bold 48 on #fde9a6 with deep amber text, at x≈700 y≈910, so the menu name is readable.
2. Bottom strip: make it taller (y 800–1000) so the screen at 0.4 and the chip fit with even margins. Move "खाते के पहले लेनदेन की तारीख" (44) to start at x≈1000 so it doesn't crowd the chip.
3. "अधिकृत PA": raise it to 34 px. It is about 28 px now.

The scene lasts 10.69 s: every time in it is between 0 and 10.69.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s256.html`: one `<section class="vs-scene" id="s256" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
