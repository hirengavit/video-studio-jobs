# Fix animated scene s034

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s034" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s034), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s033.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:data-centre-server-room`: Inside a data centre: an aisle between tall server racks with status lights, no people (NOIRLab HQ Server Racks (6V6A0375-CC)) (shown in the scene before; use it where this scene continues that frame), 330×238. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s034.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s033 is exact. Stop 2 lands on "December 2012", stop 3 on "शुरू" (5.2 s), and the arrow plus "बाद में" on "उसके बाद" (7.3–7.8 s), so the timing is right. Readability on a phone is the problem. The three labels run into each other: "contract commencement" ends where "implementation" begins, and "Data Centre चालू" is pressed against the photo. "बाद में" is tiny and faint, and the source line is unreadable. The 1.15 push hardly makes up for any of it.

Fixes:
1. Use the stop positions from the s033 fix (x 160 / 560 / 960, labels left-aligned and at most 360 px wide, with "contract commencement" on two lines), so no two labels are closer than 40 px. Keep stop 3's label ending before x 1300 so it stays clear of the photo.
2. Make "बाद में" amber #8a5d00, Noto Sans Devanagari Bold 40 (about 22 px and pale now). Put it above the middle of the arrow from stop 2 to stop 3, and make the arrow 3 px amber #8a5d00 instead of the thin pale line.
3. Set the stop labels to Inter Bold 40 and the dates to Inter Bold 44 red, the same as in s033. Set "CAG Table 3.3" to 30 px grey.
4. Make the push at 4.86 s zoom 1.25 on '#strip' (not 1.15), so the strip fills the width once the labels are bigger. The table's top edge may leave the frame; the strip's ends and the photo's left edge must stay in.

The scene lasts 9.12 s: every time in it is between 0 and 9.12.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s034.html`: one `<section class="vs-scene" id="s034" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
