# Fix animated scene s186

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s186" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s186), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s185.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s186.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The beats fall on their words: row 3 comes in as "Aadhaar वाली" is said, ₹50,000 at 2.24 and ₹20,000 at 4.80, then row 4 "CIF ID वही" at 7.84. The stills are reading holds. Problems:
- At the cut the header jumps from s185's layout to a squeezed one.
- In that squeezed header, "दोहराव" touches the "Recap · Parts 7–8" title and the seal "4" sits on "दोहराव" (text overlap).
- Row 3's Hindi sub-line and pills are too small for a phone.
- The "OTP → BPM" pill pops about 0.6 s before the word "OTP".
- s187 restyles and moves that pill on its cut.
Fixes:
1. Use s185's header unchanged (title, "दोहराव" beneath with a clear gap of at least 12 px, seal at about y 420, nothing overlapping). Keep rows 1–2 exactly where s185 leaves them (y 470 and 598, height about 112), and put row 3 at y 726 and row 4 at y 854. Nothing in the header or in rows 1–2 may move at the cut.
2. Row 3: set the sub-line "प्रति खाता प्रति दिन" to at least 34 px (it's about 28 px now) with 1.3 line height. Set the pill text "₹50,000 जमा" and "₹20,000 POSA निकासी" to at least 36 px, widening the pills rather than shrinking the text. Change the English label "BO Aadhaar limits" to "BO Aadhaar सीमा", keeping the term in English and putting the meaning in Hindi.
3. Move the "OTP → BPM" pill `pop` from 10.94 to 11.6, on the spoken "OTP" just before 12.1.
4. Pop "OTP → BPM" straight into the slot and style it keeps in s187: a white pill starting at x≈790 and about 270 px wide, leaving the space to its right (x≈1064–1636) free for s187's "biometric → depositor" pill. Then nothing moves or changes style at the s187 cut.

The scene lasts 13.38 s: every time in it is between 0 and 13.38.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s186.html`: one `<section class="vs-scene" id="s186" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
