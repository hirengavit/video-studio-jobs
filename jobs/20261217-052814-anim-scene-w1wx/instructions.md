# Fix animated scene s136

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s136" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s136), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s135.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s136.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The seam with s135 breaks. The storyboard says #lat at 0.00 is "s135 frame", but #lat draws a different layout: a white card, an arrow pipe instead of the dotted pipe, "Bandwidth" and "Latency" in black instead of red, and "देरी" moved. Rebuild #lat (0–1.30 s) as an exact copy of s135's last frame. Use the cream #f3ead6 panel, "Bandwidth" in red with the "bits per second" chip, the dotted pipe, "data ले जाने की क्षमता", the red "≠", the clock and hourglass icon with "Latency" in red and "देरी" under it, and the grey line at y 920. Then it is one continuous picture until the cut.
2. The table card sits empty from 1.30 s to about 4.0 s. The CRAFT rule is that a card arrives with its first items. Bring the four rows in with the card: rows fade at 1.50 s with a 0.15 stagger, so all four (VPN, VPNOBB, MPLS, NSP) are up by about 2.0 s, while the voice says "network के आठ acronyms". Alternatively, move the card and header cut itself to 3.90 s and keep the rows on 3.98 s.
3. The note "3 याद रखिए" is small warm-grey text on the red header, so it has low contrast and is hard to read on a phone. Make it white #ffffff, at least 36 px Devanagari, right-aligned in the header at x 1780. Or move it under the table as a grey #6f6a63 40 px line at y 960.
4. The star chip "★ याद रखें" on the VPN row looks under 32 px. Enlarge the chip to about 200×52 with 34 px Devanagari, keep it inside the row's right blank area (x 1560–1780), and keep its pop at 7.42 s.

The scene lasts 10.54 s: every time in it is between 0 and 10.54.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s136.html`: one `<section class="vs-scene" id="s136" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
