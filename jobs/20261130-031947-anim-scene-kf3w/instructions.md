# Fix animated scene s324

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s324" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s324), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s323.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s324.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam matches s323, and the cut to the APY form plus the Protean card on "Protean का CRA system" (8.3 s) works well. But on the order card the new keyword line collides with the postmark, and the effective-date row is too small to read on a phone.

1. Keyword line (from 2.2 s): "APY · revised Subscriber Registration Form" (Inter Bold 46 at y 640) runs right up to the postmark circle (x ≈ 1310 against the circle's left edge at ≈ 1320, and the circle's bottom at about y 635). Move the keyword block below the postmark: English line to y 700, keeping 46 px.
2. Move the Hindi keyword "अटल पेंशन योजना का नया पंजीकरण form" to y 755 and raise it to 44 px (it reads as a faint 40 px line now). Keep the supporting colour #6f6a63, and keep it from touching the line above.
3. The label row "लागू: 1 October 2025 से" (5.6 s) is tiny (about 30 px) on a pale pill. Make it 44 px, bold, amber #8a5d00, as in the s296 order card, and place it at y 815 inside the card (the card's bottom is y 840; keep about 15 px of margin). If it doesn't fit, shrink the number line's gap above, not the Hindi.
4. Keep the stamp on "1 October 2025 से" (5.6 s) and hold it until the 8.3 s cut. Nothing else changes.

The scene lasts 10.44 s: every time in it is between 0 and 10.44.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s324.html`: one `<section class="vs-scene" id="s324" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
