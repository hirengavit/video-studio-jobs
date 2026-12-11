# Fix animated scene s302

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s302" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s302), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s301.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s302.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The strike of the wrong arrow is good. After the cut to '#rmsdoc', the doc card sits in the top quarter of the screen with the rest empty from 2.4 to about 7 s. At about 7.7 s, a faint mini table with all 7 RMS records and their periods fades in under the card. Its text is about 28 px, far too small for a phone. It also gives away the periods that s303/s304 teach row by row. The work-paper-bundle is a tiny icon jammed against the table's lower right corner (9.4 s frame), so it reads as a mistake.

1. Remove the mini RMS table under the doc card. s303/s304 show the full table, which is what "table screen पर" leads into, and the cut to it comes right after this line.
2. Enlarge the doc card to fill the area below the header: about x 120–1800, y 200–960. Set the heading "RMS records" to about 96 px, the Georgia line "Postal Manual Volume VII, Rule 17" to at least 60 px, and the grey source to at least 44 px. Centre the content vertically.
3. work-paper-bundle: place it inside the doc card at the lower right (about 360 px wide) and `pop` it at 7.64 s. Keep it clear of the text and the postmark.
4. Postmark "Rule 17": scale it up about ×1.8 so it matches the larger card. Keep the `stamp` at 6.31 s (on "Rule 17", narration 6.0–7.3 s).
5. Delete the transliterated Devanagari line under "RMS records" ("आरएमएस अभिलेख", about 28 px). Or, if a Hindi gloss is wanted, make it 44 px or larger.

The scene lasts 9.48 s: every time in it is between 0 and 9.48.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s302.html`: one `<section class="vs-scene" id="s302" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
