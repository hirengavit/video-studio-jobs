# Fix animated scene s040

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s040" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s040), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s039.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:data-centre-server-room`: Inside a data centre: an aisle between tall server racks with status lights, no people (NOIRLab HQ Server Racks (6V6A0375-CC)) (shown in the scene before; use it where this scene continues that frame), 330×238. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s040.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The beats follow the voice. The DCF band clears and the NI band fades at 0.86 s, "Network Integrator" types on "Network Integrator" (2.5 s), and work line 1 comes at 4.9 s, with "WAN" highlighted on "WAN" (~7.6 s). Line 2 comes on "और Data Centre से" (8.8 s) and the icon on "जोड़ना" (9.8 s). Fixes:

1. Seam. The data-centre photo from s039 vanishes on the cut (it's there in s039's last frame and gone at 0.2 s). Keep it at the start and fade it out at 0.86 s (dur 0.4), together with the DCF band going back to cream.
2. Text size, same as s039. "Network Integrator" (~24 px on screen) and "सब locations → एक WAN" / "+ Data Centre से जोड़ना" (~28 px) are too small for a phone, and the Hindi is under 32 px. Set the full name to 32 px and the work lines to 34 px, line-height 1.3, with row 2 grown to fit two lines (about 110 px) as in s039.
3. The network-links-icon at scale 0.4 is a ~40 px speck at the right of the work cell and can't be read. Draw it at scale 0.9 (about 90 px), centred vertically in row 2, 24 px right of the longer work line.
4. Framing. Keep the table inside x 80–1840 with the same framing as s038's end and s039. At the 1.3 zoom, its left and right edges are cut off now.

The scene lasts 10.91 s: every time in it is between 0 and 10.91.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s040.html`: one `<section class="vs-scene" id="s040" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
