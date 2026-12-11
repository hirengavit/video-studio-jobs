# Fix animated scene s120

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s120" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s120), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s119.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s120.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

It is a new group, so the cut is right. The "Mail office" tag pops at 3.48 on "Mail office", the row 1 text slides up at 4.52, and the underline on "कारण के साथ" draws at 9.34, on its words. The van icon fits the idea.

Problems:
- The highlight on "खास जगह" is on by about 1 s and was planned for 0.64, before the voice says "खास" at about 1.6–2.1.
- There is a wide empty gap between "GROUP 4 ·" and "खास जगह" in the header.
- The row text (about 36 px) and the tag pill (about 30 px) are small, while two empty row slots fill most of the card.
- The header style differs from the other group screens.

Fixes:
1. Move the "खास जगह" highlight from 0.64 to 1.60, so it lands on "खास".
2. Close the header gap: set "खास जगह" as a tspan straight after "GROUP 4 · " (a single space, no fixed x), so the header reads as one line.
3. Make row 1's text 46 px ("local PO से mail देर से आना या भेजना") with "कारण के साथ" 40 px beneath it, line height 1.3. Make the "Mail office" pill text 34 px bold white, with the pill sized to its text (+28 px padding each side). Grow the row slots to about 150 px so the three rows fill the card. Redraw the underline from the new bbox of "कारण के साथ".
4. Match the Group 2 and Group 3 screens: put the header on a red #9e1b1b banner across the top of the card, with white bold text and the van icon in white or ink at the right, at the same size and position as Group 2's parcel icon. s121 must keep the same header.

The scene lasts 10.60 s: every time in it is between 0 and 10.60.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s120.html`: one `<section class="vs-scene" id="s120" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
