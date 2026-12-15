# Fix animated scene s324

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s324" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s324), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s323.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s324.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The first part is fine: the lower card holds over the cut, "बार-बार / अपने-आप" is highlighted, and the two example chips land on their words. The problem is the #cases sub-shot at 7.32 s. It puts all eight cases into one 2-column table with ~32 px bold titles and ~28 px grey Hindi sub-lines. That breaks the kit ("Hindi never under 32px", "at most four or five items on a screen"), and it won't read on a phone. The next scenes also don't match it: s327 cuts to a different 3-row table, so the table jumps mid-sentence. Build it the way the storyboard plans (the other five cases get their own table in s328, so all eight still reach the screen):
1. Replace the 8-case grid with a 3-row white table, x 120–1800, y 290–980, rows about 220 px tall. Its header row is "विशेष मामले" | "हिसाब कहाँ और कब" (red, bold). Row 1 is "Counter maturity की रकम / दूसरे SOL के SB में जमा" | "दोनों legs: शुरू करने वाला SOL". Row 2 is "NSC / KVP की maturity / ब्याज सहित" | "शुरू करने वाला SOL / भुगतान की तारीख". Row 3 is "Cash certificates का / accrual-interest accounting" | "1 April 2025 से बंद". These are the same wording and layout s327 uses, so the seam matches.
2. Set the row text at 40–44 px, ink #2b2622 (regular weight, not light grey), with Hindi at 1.3× line height and ≥24 px padding from the cell edges.
3. Keep the red title "8 ख़ास cases" (56 px, y 220) and the "ध्यान: 3 · बाकी: 5" chip, and pulse the chip at 7.84 s. The chip tells the viewer that the other five come later.
4. Keep the cut at 7.32 s with the title, table and all three rows there at once, because the voice says "screen की table में" (the jump at 7.41 s is that cut, which is intended).

The scene lasts 10.42 s: every time in it is between 0 and 10.42.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s324.html`: one `<section class="vs-scene" id="s324" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
