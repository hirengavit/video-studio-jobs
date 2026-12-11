# Fix animated scene s200

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s200" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s200), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s199.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s200.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The voice gives the two balances clearly, but the screen has three problems:
- The equations sit across the form's middle ink rule. The "=" in the Mails line and the "+" in the Bags line land on the divider, and "भेजे bags" (dispatched) sits in the Receipts half, which breaks the form's own logic (receipts left, dispatches right).
- The Mails yellow highlight goes off at about 1.9 s but is back on by 6.4 s, so both blocks glow and the focus on Bags is lost.
- The Hindi heads on the form are under 32 px, carried over from s199.

1. Lay each equation so its sides match the columns, with the "=" centred on the divider. Mails: "आए forward mails" in Receipts and "भेजे forward mails" in Dispatches. Bags: "आए bags" in Receipts and "भेजे bags + हाथ में बचे bags" in Dispatches. Give each side a cream backing (#fbf7ee rect, 8 px radius) so the text doesn't sit on the ruled lines. Keep 52 px, or 46 px if the Bags right side won't fit its half; nothing may cross the rule.
2. Remove whatever brings the Mails yellow rect back after 1.88 s. It should go `out` at 1.88 and stay off, so only the Bags block is highlighted from then on.
3. Keep the fades on their words: "आए bags =" at 3.10, "भेजे bags" at 6.68 (on "भेजे गए"), and "+ हाथ में बचे bags" at 8.10, with its underline at 9.58.
4. Use the same Hindi head sizes as s199 fix 1 ("प्राप्ति" and "प्रेषण" 32 px, "डाक" and "थैले" 34 px) so the form matches across the cut.

The scene lasts 10.38 s: every time in it is between 0 and 10.38.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s200.html`: one `<section class="vs-scene" id="s200" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
