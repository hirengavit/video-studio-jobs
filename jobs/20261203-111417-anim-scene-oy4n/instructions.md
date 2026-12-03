# Fix animated scene s173

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s173" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s173), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s172.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s173.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The chips land on their words: cheque at 0.0, DD at "demand draft", payment order at 3.3, bank credit on "beneficiary के bank खाते में". The 2×2 grid is the right idea. But the chip text is far too small to read on a phone. "Account-payee cheque" is squeezed into two tiny lines beside the cheque-leaf, and every Hindi line ("खाता-प्राप्तकर्ता चेक", "भुगतान आदेश", "beneficiary के खाते में सीधा") is about 22 px.

1. Chip text: English term 40 px bold Inter, in one line ("Account-payee cheque" can be 36 px if needed). Hindi beneath at 32 px, 'Noto Sans Devanagari', fill #6f6a63, line height 1.3. Grow the chips to fill the row 4 right cell: two columns of about 380 px each (x 775–1155 and 1170–1550) and two rows of about 120 px (y 708–828 and 836–956).
2. Shrink the cheque-leaf and bank-icon to scale 0.18. Put each at the chip's right end (not the left), so the English term starts at the chip's left padding and gets the full width. If they still crowd, drop the icons to scale 0.14 rather than shrinking the text.
3. "beneficiary के खाते में सीधा" under "Bank credit" must be 32 px. If it doesn't fit in one line, let that chip's text take two lines and start row 4 at y 690 so the chip can be taller. Don't shrink it.
4. Header "सवाल" / "सीमा" 34 px, subtitle 36 px, row 2 44 px, row 3 value 52 px with the note at 34 px: keep the s169–s172 fixes so the seam stays exact.
5. Push in a little on the grid as the last chip lands: `[5.2, {on: '#r4-right', zoom: 1.06}]`, and hold it to the end. s174 opens on a cut to a new screen, so no return is needed. This helps the small chips read.

The scene lasts 8.50 s: every time in it is between 0 and 8.50.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s173.html`: one `<section class="vs-scene" id="s173" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
