# Fix animated scene s144

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s144" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s144), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s143.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `formula-card` (Formula card): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: formula-card: the formula, its name and the letter key; the question (English + Hindi) and 2 to 3 working lines; the answer; the cream follow-on box or drop it. Keep the working in Georgia and the numbers right..

## What to change

The current file is `inputs/current/s144.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The "उदाहरण" heading and the two given chips land on their words: "Original deposit / मूल जमा / ₹2,00,000" around 2 s and "Eligible balance / पात्र शेष राशि / ₹2,15,427" around 5 s. The values are large and correct. At 9.2 s, though, the white working card fades in with only its heading and four empty ruled lines, and it stays mostly empty until the scene ends at 13 s. The only thing added is a small "principal entry" tag (about 30 px) at the right end of an empty line, so the viewer sees a blank form while the voice says "ज़्यादा से ज़्यादा निकासी के लिए principal entry".

Fixes:
1. The working card should not show four empty ruled lines for 4 s. Draw only the heading "अधिकतम निकासी के लिए" when the card fades in (9.18 s), and let each ruled line draw on with its own Georgia working line in s145. Or start the card at y 460–760 and grow it to y 980 as the lines arrive.
2. Set the "principal entry" tag (x 1460–1760, y 630) in Inter 600 at 44 px, inside a chip sized for that text. Fade it in on "principal entry" (11.9 s) so it reads as the label for line 1, which arrives next.
3. Raise the heading "अधिकतम निकासी के लिए" to 48 px (Noto Sans Devanagari, red #9e1b1b) so it reads as the card's heading on a phone.
4. In both given chips, raise the Hindi sub-labels "मूल जमा" and "पात्र शेष राशि" to at least 36 px. They currently look about 30 px, below the kit's 32 px minimum for Hindi.

The scene lasts 13.02 s: every time in it is between 0 and 13.02.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s144.html`: one `<section class="vs-scene" id="s144" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
