# Fix animated scene s289

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s289" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s289), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s288.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s289.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The beats land on their words (cheque-book on "Personalised", nomination row inked on "nomination", postmark on "2", "no fee" on "कोई fee"), and the stills between them are the kit's 3–5 s reading holds, so they're intended. The problem is that the scene's two new facts are the smallest things on screen.

1. Postmark "2 April 2025 से" in #gB: at about 32 px it sits squeezed against the column's bottom-left corner beside "no fee", so on a phone you can't read the date. Scale the postmark to about 1.6× and place it centred in #gB on its own line between "change / cancel" and "no fee" (move "no fee" down or right so they never touch). Keep the `stamp` on "2" (8.44).
2. Grey note "free पहुँचे, फिर भी 10 के बाद charge" in #gC: it is about 36 px, supporting grey on a beige box, and it carries the scene's main point. Raise it to 44 px and set "10 के बाद charge" to ink (#2b2622). Let the box grow to fit both lines, keeping the "Dishonour ₹100" row clear above it.
3. The underline on "10 के बाद" at 3.32 hardly shows on the sheet. Use `underline` with `words: '10 के बाद'`, `color: '#f2b705'`, `width: 5`, so this one annotation reads.
4. Cheque-book icon (scale 0.35) sits tucked under the cheque leaf and reads as a small beige rectangle. Raise it to scale 0.45 so the "personalised cheque book" picture is clear when it pops at 0.0.

The scene lasts 12.66 s: every time in it is between 0 and 12.66.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s289.html`: one `<section class="vs-scene" id="s289" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
