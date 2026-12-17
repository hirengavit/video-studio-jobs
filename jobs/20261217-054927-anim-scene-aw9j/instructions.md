# Fix animated scene s156

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s156" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s156), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s155.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s156.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The idea is clear: HTTPS with a padlock and "connection सुरक्षित", then "website वाला ईमानदार?" underlined. The storyboard put the warning chip below the window, but the scene draws all three chips over the page's placeholder rows, so they read like page content, and the last chip covers the third checkbox. The padlock, the thing the push-in aims at, is tiny. The browser frame also nearly touches the header.

Fixes:
1. "website वाला ईमानदार?" chip (9.16): its left edge overlaps the third checkbox (x ≈ 430 at 1920). Hide the window's three placeholder checkbox rows (opacity 0 on the content lines group), or start the chip at x ≥ 520 so nothing overlaps.
2. Padlock in the address bar (4.24 `pop`): it renders about 48 px. Scale it to about 80 px, and keep the zoom target {on:'#padlock', zoom:1.05} so the push reads as "this lock".
3. Browser window: its top edge sits at y ≈ 280, just under the header pill, and the push brings it closer. Move the window down 40 px (top y ≈ 320), or end the zoom at 1.04, so the header row stays clear throughout.
4. The push (7.68) is still moving when the "website वाला ईमानदार?" fade lands at 9.16. Start the push at 6.9 with a 1.8 s duration so it settles before the question appears.

The scene lasts 11.98 s: every time in it is between 0 and 11.98.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s156.html`: one `<section class="vs-scene" id="s156" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
