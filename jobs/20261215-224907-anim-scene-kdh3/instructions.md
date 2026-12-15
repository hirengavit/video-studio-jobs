# Fix animated scene s355

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s355" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s355), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s354.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:ledger-cash-book-open` (and `photo:ledger-cash-book-open-cutout`, its subject cut out): an old handwritten account ledger or cash book lying open, columns of handwritten figures visible, no readable personal names (Книжка сберегательная № 880054 польской почтово-сберегательной кассы. Записи по счёту--moneymuseum-by) (shown in the scene before; use it where this scene continues that frame), 1920×1452. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s355.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The register itself is good: two tiers of columns that can be read, the green "स्थायी" stamp at 7.4 s on "हमेशा के लिए", and "हर FY के अंत में बंद" on "financial year के अंत में" (10–11 s). The opening is the problem. From 0.2 s only a small grey line, "गड़बड़ी का source ढूँढता है", shows, and it fades to an almost empty screen by about 2.4 s. The title arrives only at about 4.7 s, after the voice has already said "CBS Daily Discrepancy Reconciliation Register" (3.2–6.1 s), and the register card at about 5 s. The still stretch the check found (0.25–2.69 s) is this near-blank screen, and it is not intended.

1. Have the anchor on screen from 0 s: show `#reg-title` and `#reg-hi` at 0 s (or type `#reg-title` over 0.2–1.2 s) and drop the fade-out of the small carried line. Never leave the frame empty while the voice speaks.
2. Pop `#register` at about 3.2 s, on "CBS Daily", instead of 5.04 s, with the `#col-*` heads fading in on a 0.15 stagger, so the register and its columns are in place while its name is said.
3. Make `#fy-tag` "हर FY के अंत में बंद" at least 44 px. It is about 36 px now and sits low on the card's bottom edge; give it the soft yellow band #fde9a6, because it is a key fact.

The scene lasts 11.30 s: every time in it is between 0 and 11.30.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s355.html`: one `<section class="vs-scene" id="s355" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
