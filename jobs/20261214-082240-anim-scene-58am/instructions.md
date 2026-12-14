# Fix animated scene s190

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s190" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s190), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s189.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:post-office-counter-scale` (and `photo:post-office-counter-scale-cutout`, its subject cut out): A post office counter with a letter or parcel weighing scale on it, counter and scale clearly visible, no identifiable faces (HK Sheung Wan Post Office 上環郵局 Des Voeux Road Central 322 West Exchange Tower Nov-2013) (shown in the scene before; use it where this scene continues that frame), 1920×1440. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s190.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The automatic check found, after the director's fixes:
- error at 0.25 s: no frame came back
- error at 0.5 s: no frame came back
- error at 0.75 s: no frame came back
- error at 1 s: no frame came back
- error at 1.25 s: no frame came back
- error at 1.5 s: no frame came back
- error at 1.75 s: no frame came back
- error at 2 s: no frame came back
- error at 2.25 s: no frame came back
- error at 2.5 s: no frame came back
- error at 2.75 s: no frame came back
- error at 3 s: no frame came back
- error at 3.25 s: no frame came back
- error at 3.49 s: no frame came back
- error at 3.74 s: no frame came back
- error at 3.99 s: no frame came back
- error at 4.24 s: no frame came back
- error at 4.49 s: no frame came back
- error at 4.74 s: no frame came back
- error at 4.99 s: no frame came back
- error at 5.24 s: no frame came back
- error at 5.49 s: no frame came back
- error at 5.74 s: no frame came back
- error at 5.99 s: no frame came back
- error at 6.24 s: no frame came back
- error at 6.49 s: no frame came back
- error at 6.74 s: no frame came back
- error at 6.99 s: no frame came back
- error at 7.24 s: no frame came back
- error at 7.49 s: no frame came back
- error at 7.74 s: no frame came back
- error at 7.99 s: no frame came back
- error at 8.24 s: no frame came back
- error at 8.49 s: no frame came back
- error at 8.74 s: no frame came back
- error at 8.99 s: no frame came back
- error at 9.24 s: no frame came back
- error at 9.49 s: no frame came back
- error at 9.73 s: no frame came back
- error at 9.98 s: no frame came back
- error at 10.23 s: no frame came back
- error at 10.48 s: no frame came back
- error at 10.73 s: no frame came back
- error at 10.98 s: no frame came back
- error at 11.23 s: no frame came back
- error at 11.48 s: no frame came back
- error at 11.73 s: no frame came back
- error at 11.98 s: no frame came back
- error at 12.23 s: no frame came back
- error at 12.48 s: no frame came back
- error at 12.73 s: no frame came back

The scene lasts 12.78 s: every time in it is between 0 and 12.78.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s190.html`: one `<section class="vs-scene" id="s190" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
