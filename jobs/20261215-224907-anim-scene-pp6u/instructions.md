# Fix animated scene s358

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s358" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s358), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s357.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s358.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The formula card follows the kit's document rule: Georgia text on a white card with a #ead9a8 border, the source in grey and a "सार (gist)" under it. The two parts of the formula are highlighted in order, and the SFTP card lands on "SFTP" with "max 3 महीने" highlighted at about 10.8 s. The still stretches the check found are holds and are fine. The problems are at the start and in the small text. The scene is meant to carry s357's frame ("signatures carried"), but its first frame shows a different layout. The PAO card turns into a white card with smaller type, the "सिर्फ explanation" pill moves left, and the signature labels shrink and move. That is a visible jump at the cut. The signatures themselves are two tiny ticks that can hardly be seen. The grey line "copy → Divisional Office; date → SBCO की Monthly Progress Report (ICO(SB))" is about 26 px.

1. Make `#shot-sign` copy s357's last frame exactly: the same `#expl` pill position, the same PAO card (envelope panel, "PAO" big and red, yellow band on "अगले महीने की 4 तारीख तक", "तय formats" chip), and the same report sheet and signature labels at the same size and place. Only `#sig-1` and `#sig-2` are added.
2. Draw `#sig-1` and `#sig-2` as real ink signature strokes, each about 180 px wide and in dark ink, on the signature lines above "SBCO In-charge" and "HO Postmaster". Write them over 0.3–1.4 s, which fits "दोनों sign करते हैं" (0–1.6 s).
3. Make the grey line under the document card at least 38 px. Either split it into two lines ("copy → Divisional Office" / "date → SBCO की Monthly Progress Report (ICO(SB))"), or move it below the SFTP card at y ~990 where there is room.
4. Make the source line "SB Order 09/2026, Annexure IV" and the gist at least 38 px. They are about 30–34 px now, and the card has empty room on the right to grow into.

The scene lasts 12.42 s: every time in it is between 0 and 12.42.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s358.html`: one `<section class="vs-scene" id="s358" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
