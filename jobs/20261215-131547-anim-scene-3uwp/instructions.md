# Fix animated scene s192

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s192" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s192), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s191.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s192.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The cut from s191 holds the left cards and the source line. The swap to "बाकी 5" is clean. Items 6–10 match the screen notes in full: Grid cheque clearing; NACH (DBT, ECS); APY, PMJJBY, PMSBY auto-debits; PLI–POSB credits/debits; tax deductions, interest corrections, annual interest, maintenance charges. They hold for over 8 s, so there's time to read them. The "अगला: APT + Finacle" line lands on its words. The RICT/DARPAN chip is the weak spot:
- Its Hindi line "लेनदेन उसी BO के" has large gaps between the words, because the highlighted part was split into separate pieces.
- The highlight is red text rather than the kit's highlight (a yellow band with amber text).
- The line is about 40 px and sits against the chip's bottom edge.
Fixes:
1. Write "लेनदेन उसी BO के" as a single text line, with the highlighted words as a tspan inside it (or measure each piece and place them with normal word spacing), so there are no gaps between the words.
2. Use the kit's highlight for "उसी BO": a band of #fde9a6 swept behind the words (`highlight` at 4.3, on "उसी BO के रहते हैं"), with the text in #8a5d00. Keep it out of the heading red.
3. Make the chip taller (about 150 px rather than about 120) so it holds both lines with at least 16 px padding. Set "RICT / DARPAN BO" to 44 px and the Hindi line to at least 40 px at 1.3 line height, so the Hindi doesn't touch the chip's edge. Keep it under the full name card, at about y 800–950.
4. Item 10 wraps to two lines of about 36 px. Let its row grow to two full lines at 38 px or more, with 1.3 line height, rather than squeezing it into the single-row height. Rows 6–9 move up a little if needed, and the source line stays below them.

The scene lasts 8.88 s: every time in it is between 0 and 8.88.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s192.html`: one `<section class="vs-scene" id="s192" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
