# Fix animated scene s132

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s132" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s132), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s131.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s132.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. Wrong font: the title "Part 5 और 6", "सीमा status से", "Sanction सीमा", "निपटान समय", "हर case" and the source line render in a Times-like serif. Set `style="font-family:'Noto Sans Devanagari', Inter, sans-serif"` on each `<text>` and any `<tspan>` inside it, exactly as in s131.
2. The split values are unevenly spaced: "₹50,000/ ₹1,00,000 / ₹5,00,000" and "1 और  7 days" have uneven gaps, and the row shifts at the cut from s131. Place each amount and slash as its own `<text>` with equal gaps (about 14 px each side of a slash, one normal space round "और"), so the row matches s131's.
3. The amounts run past the dividers (end near x 1690, dividers near x 1640). Extend the dividers to x 1700 and use the same value column as s131 (x ≈ 1000).
4. The beats barely show, so the eye stays on the highlighted "Office status". Start with no highlight on row 1 (its tick stays), and add `highlight` in #fde9a6 behind "Sanction सीमा" at 2.40 and "निपटान समय" at 7.32. Keep the `pulse` on each amount as it is said.
5. Show the pale empty tick circles on all unticked rows from 0 s, and set the source line to 32 px, as in s131.

The scene lasts 9.45 s: every time in it is between 0 and 9.45.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s132.html`: one `<section class="vs-scene" id="s132" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
