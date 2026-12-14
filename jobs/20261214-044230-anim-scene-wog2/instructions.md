# Fix animated scene s108

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s108" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s108), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s107.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s108.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Shot a: the SPM badge and the "Personal" stamp land on their words, but they are crammed onto the s107 list. Shot b shows the sign, stamp and bundle idea, but small, with the right half empty.

1. Shot a: the `role-badge` "SPM · उप डाकपाल" is squeezed against the "समय पर" pill, with its name at about 28–36 px, and the "Personal ज़िम्मेदारी · व्यक्तिगत" stamp sits on the "निर्देश" row. Move the badge to x 1380–1780, y 820–1000 at scale 1, with the name at 44 px and the Hindi at 40 px. Put the stamp pill above the badge at y 730, 44 px, clear of the list rows.
2. Shot b: the stack is small and left of centre, and nothing fills the right half. Scale the stacked `invoice-sheet` to 1.6 (x 260–900, y 220–1000). Put the "महीने का bundle · file" tag at x 1080–1700, y 460, with 52 px for "महीने का bundle" and 44 px for "file".
3. The `date-name-stamps` impression is a tiny circle you can't recognise as a date stamp. Scale it to about 0.9 and place it on the top slip at (640, 760). Stamp it at 5.9 s ("date-stamp" is said at about 5.7–6.5 s) with `stamp`.
4. The "ink band" draws as a thin red rectangle across the middle of the sheets, so it reads as a highlight box. Draw it as a 14 px-wide ink (#2b2622) strap wrapping the stack's left edge to its right edge at y 600, with the bundle tag hanging from it.
5. The bottom line "पैसा समय पर न आए →" appears only near the end (about 11.9 s). Type it from 9.8 s as planned so it is readable while "उम्मीद वाला पैसा समय पर न आए" is spoken. Make it 52 px.

The scene lasts 12.34 s: every time in it is between 0 and 12.34.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s108.html`: one `<section class="vs-scene" id="s108" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
