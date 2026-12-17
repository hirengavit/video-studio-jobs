# Fix animated scene s102

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s102" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s102), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s101.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s102.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The timing matches the voice: kB at 0.64 s, "= 1000 bytes" at 2.08 s, "MB (decimal)" at 4.14 s, and "= 1000000 bytes" plus "10 लाख bytes" at 7.42 s. But every item snaps on with no entrance, and the motion check reads the scene as frozen. The rows are small (about 44–48 px) and squeezed into the bottom of the card: "10 लाख bytes" nearly touches the card's bottom edge while the middle of the card is empty. The rows are left-aligned under a centred "kilobyte", with a wide gap between "kB" and "= 1000 bytes".

Fixes:
1. Re-lay the left card (x 100–940, y 330–940) as two clear rows, centred like the title. Row 1 at y 640: "kB = 1000 bytes", with kB in Inter Bold 64 and the rest in Inter Bold 56, as one text with no gap. Row 2 at y 770: "MB (decimal) = 1000000 bytes", Inter Bold 52. The Hindi "10 लाख bytes" goes at y 840 in 44 px Devanagari, #6f6a63, at least 60 px above the card's bottom edge. Move "kilobyte" up to y 560 (Inter 52, #6f6a63) as the label of row 1.
2. Give every arrival an entrance: kB `pop` 0.3 s at 0.64 s, "= 1000 bytes" `type` 0.5 s at 2.08 s, "MB (decimal)" `pop` 0.3 s at 4.14 s, "= 1000000 bytes" `type` 0.6 s at 7.42 s, and the Hindi `fade` 0.4 s at 7.92 s.
3. Keep kB / MB in ink, or in highlight-amber #8a5d00 while each is spoken, not postal red. Red is for headings and cards, and here it reads as a third colour role.

The scene lasts 8.84 s: every time in it is between 0 and 8.84.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s102.html`: one `<section class="vs-scene" id="s102" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
