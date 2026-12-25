# Fix animated scene s159

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s159" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s159), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s158.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s159.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The surviving (sand) figure stops about 8 px above the ground line while the grey one touches it. Lower it so its base sits on the line.
2. When the joint-holder picture opens (8.0 s) only the NSC and KVP placeholders show; the RD and TD places are bare, so the row looks lopsided and unfinished until about 11 s. Show all four empty sand placeholders from 8.0, and pop the red RD pill (10.11) and TD pill (11.09) over theirs.
3. The key-fact stamp "Nominees 4 · Continue 3" is only about 32 px text squeezed into the bottom bar, which almost touches the cards. Make its text at least 44 px and the stamp about 640 px wide, right-aligned in the bar. To make room, shorten the Nominees and Continue cards by about 50 px at the bottom, moving "4 तक" and both number stamps up with them (same positions in s158), and start the bar about 24 px below the cards, ending by y 1030.
4. The Continue card has no line to match "4 तक" on the Nominees card. Fade in "3 तक" in the same style and place at about 2.6, after the "3" stamps in.
5. Move the joint-holder picture up to leave room for the line s160 adds: heading up 70 px, pills and placeholders up 100 px, figures, ground line and labels up 110 px. Use the same positions in s160.

The scene lasts 11.91 s: every time in it is between 0 and 11.91.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s159.html`: one `<section class="vs-scene" id="s159" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
