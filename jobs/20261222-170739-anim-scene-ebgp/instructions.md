# Fix animated scene s088

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s088" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s088), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s087.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `quote-card` (Quote card): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: quote-card: the source label, the Georgia lines (2 to 5, one optional italic lead line), the postmark text (rule/section number and year), the highlighted phrase, the Hindi gist (always labelled as gist unless it is the official Hindi text); drop the postmark for a long quote.

## What to change

The current file is `inputs/current/s088.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The left column builds on its words: "लिखित request" (with its underline), "कोई भी कारण" at 2.3 s, and "administrative instructions" at 4.0 s. The Georgia quote "… may be refunded …" comes in with "Refund का शब्द", and "may" takes the yellow band. The REG. 119(2) postmark stamps in, and the three ink pills (Postage, Special fee, Air surcharge) pop on their words. The fade in is right for the new point.

Problems: the big white quote card (1100×540) sits empty from 0 s to about 7 s, while the voice is about the request chips. That is a large blank card a viewer will notice, and CRAFT asks that a card not sit mostly empty. Some text is small for a phone: the Hindi gist "सार: refund हो सकता है, पक्का नहीं" is about 30 px, "administrative instructions" about 30 px, and the pill text about 30 px.

Fixes:
1. Make the quote card appear with its first line: fade the card frame in at 6.4 s ("Refund का शब्द"), 0.4 s, and reveal the quote line at 7.0 s. Until then the three chips are the screen. Scale the chips 1.2× and centre the column vertically at y 400, then let them settle back to the left column (x 140–640) at 6.2 s, before the card appears.
2. Gist panel text to 36 px Hindi, line-height 1.3, and label it "सार (gist):" as the kit asks for a Hindi gist.
3. Chip 3 "administrative instructions": 36 px. Let the chip grow to two lines if needed rather than shrinking the text. Make chips 1–2 text 40 px to match.
4. Ink pills: text 38 px, pill height 64 px, keeping the 9.3 / 10.6 / 12.0 s pops ("special" is spoken at about 10.6 s, so move Special fee from 10.36 to 10.6 s).
5. Postmark "REG. 119(2)": scale 1.25 so its lettering is at least 32 px.

The scene lasts 13.32 s: every time in it is between 0 and 13.32.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s088.html`: one `<section class="vs-scene" id="s088" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
