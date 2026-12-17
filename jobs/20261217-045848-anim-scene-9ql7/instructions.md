# Fix animated scene s103

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s103" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s103), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s102.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s103.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam is good: the decimal card is unchanged and the Binary card appears beside it. "+ i" pops on "i जुड़ता है", the four rows come up together on "screen पर" (3.4 s), and the KiB row is highlighted on "1 KiB" (5.1 s). All 4 screen-notes rows are there and correct, including "= 1048576 bytes". But the binary text is too small for a phone: the rows read about 32–36 px, not the planned 44 px with 52 px units. The "1 KiB, kibibyte = 1024 bytes" row has a big gap before "1024", the MiB row wraps unevenly, and the planned pulse on "1024" isn't visible. The decimal rows only partly go grey.

Fixes:
1. Enlarge the binary rows to the storyboard size: unit (1 KiB, with the "i" yellow-banded) Inter Bold 52, name and value Inter 44. Give each row 2 lines in a fixed layout: line 1 "1 KiB · kibibyte" and line 2 "= 1024 bytes"; for MiB, line 2 is "= 1024 KiB = 1048576 bytes". Use row height about 140 px, so the four rows fill the card (y 420–940) with no gap inside the line.
2. At 3.84 s set every decimal row (kB, MB, values and "10 लाख bytes") to #6f6a63, including the red "kB"/"MB (decimal)" labels.
3. At 7.6 s (on "1024") `pulse` the "1024" in the KiB row (scale 1.0→1.08→1.0, 0.5 s, colour #8a5d00) so it actually shows.
4. Give the "Binary" title and the card a short `fade` (0.3 s) at 0.00 rather than a hard on.

The scene lasts 9.48 s: every time in it is between 0 and 9.48.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s103.html`: one `<section class="vs-scene" id="s103" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
