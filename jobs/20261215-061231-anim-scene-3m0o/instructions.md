# Fix animated scene s097

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s097" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s097), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s096.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:network-router-cables` (and `photo:network-router-cables-cutout`, its subject cut out): A network router with ethernet patch cables plugged into its ports, ports and cables clearly visible (Network cables plugged to router 20170903) (shown in the scene before; use it where this scene continues that frame), 1920×1442; `photo:network-switch-ports`: A network switch with a row of ethernet ports and cables plugged in, front view (RJ45 Switch Ports) (shown in the scene before; use it where this scene continues that frame), 1920×1280. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s097.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s096 is clean, the caption lands on "ये सिर्फ क्रम" and the heading swap lands at 8.0 s on "Original deployment". The point of the first line, though ("जानकारी दोनों दिशाओं में चलती है", 0.0–2.4 s), never shows: the check finds nothing moving from 0.25 s to 3.23 s, so the slot-5 pulse and the arrowhead pulse at 1.58 s are too faint to see. The arrows stay tiny grey "↔" glyphs.

1. At 1.58 s, make the "both ways" readable: run `pulse` on all four ↔ arrows with scale 1.4 and colour them highlight #f2b705 during the pulse (back to ink after ~1.2 s). Better still, `draw` a small highlight dot that travels Exchange→PC along the arrow row, then a second one PC→Exchange (about 1.2 s each, starting 1.58 s).
2. Make the arrows larger (at least 44 px glyph or a drawn 3 px double-headed line about 50 px long) so they read on a phone.
3. Make the 0.0 s `pulse` on slot 5 (PC) visible: scale 1.12, with the PC card border flashing highlight for 0.6 s, so the scene opens on "PC" as the voice says it.
4. The grey Hindi descriptions under each device look about 28–30 px. Raise them to at least 32 px with 1.3 line height (the "Router" one wraps to three lines, so widen that text box or shorten the line to two).

The scene lasts 10.48 s: every time in it is between 0 and 10.48.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s097.html`: one `<section class="vs-scene" id="s097" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
