# Fix animated scene s311

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s311" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s311), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s310.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s311.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The beats are right: "No tipping off" / "उसी दिन" lands on "उसी दिन", the padlock pops, card 7 cuts in on "eKYC", pill "₹20,000 या कम" lands on the amount, then "निकासी बिना voucher" and the tick. Three problems. The seam jumps: at 0.2 s the CTR row reflows, with the title rewrapping to "CTR · Cash Transactions / Report", the rupee stack moving and the pill lines shifting, compared with s310's last frame. The CTR pill's small lines are still unreadable. And the "No tipping off" row's Hindi sub-line sits on the source line.

1. Open on s310's final layout exactly: same CTR/STR title wrapping, pill size and rupee-stack position. Only #r3 slides in. Don't re-lay out #r1/#r2 here.
2. Carry over the s310 fix: the CTR pill in two 32 px+ lines ("₹10 lakh से ज़्यादा cash" / "या एक महीने के जुड़े लेनदेन"), without the extra worked-example lines.
3. Give #r3 room above the source line: with the rows at the s306 pitch, row 3's sub-line "ग्राहक को सूचना नहीं" (32 px) ends at least 24 px above the source text.
4. Keep the padlock next to the tick circle, not in its place, so #r3 can still tick green at 2.24 s with #r2 as the storyboard asks. The padlock goes at scale 0.3 to the left of "No tipping off", inside the title column.
5. Card 7: bring "निकासी बिना voucher" in with the #e1 row on "eKYC" (about 3.2 s), not at about 8.5 s. The row then sits as a single English title for 5 s. The kit wants the card to arrive with its item's meaning, and the voice says "निकासी" at about 5 s.

The scene lasts 9.27 s: every time in it is between 0 and 9.27.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s311.html`: one `<section class="vs-scene" id="s311" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
