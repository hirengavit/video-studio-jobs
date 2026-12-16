# Fix animated scene s043

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s043" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s043), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s042.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s043.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam matches s042 exactly. The ≈ 4 m × 4 m part of the pill lands at once, the tick at ~1.8 s, "Department of Posts" on its words (3.5–4.2 s), "IIT Hyderabad" at ~5.9 s and "+ NRSC" with the pill "ISRO का NRSC" and its tick at ~7.8–9.8 s, all in time with the voice. The problem is the text size, not the timing: "Department of Posts" (about 28 px) and the "≈ 4 m × 4 m" second line (about 30 px) are below the 44 px floor.

1. Grey sub-lines "Digital Postal Index Number" and "Department of Posts": set them to 44 px #6f6a63, and the row terms to 56 px bold. In row 2, put "Department of Posts" above the term, inside the 120 px row (sub-line baseline at about row top + 46, term baseline at about row top + 102).
2. Row 1 pill: one line, "10 alphanumeric · ≈ 4 m × 4 m", at 42 px #8a5d00, about 560 px wide, so the part that fades in at 0.00 is "· ≈ 4 m × 4 m" at the end of the line, not a tiny second line.
3. Pill "ISRO का NRSC": 44 px Noto Sans Devanagari / Inter, centred in the pill. Use the same sizes as s042, s044 and s045.

The scene lasts 9.86 s: every time in it is between 0 and 9.86.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s043.html`: one `<section class="vs-scene" id="s043" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
