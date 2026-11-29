# Fix animated scene s120

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s120" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s120), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s119.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s120.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

All 16 rows from the screen notes are present, in order and correct: ₹1,171, ₹1,208, ₹1,247, ₹1,286, ₹1,328, ₹1,370, ₹1,414, ₹1,459, then ₹1,506, ₹1,554, ₹1,604, ₹1,655, ₹1,708, ₹1,763, ₹1,819 and ₹2,000. The rows reveal at the start, so the whole table is up while the voice says "पूरी table screen पर है". The long still (1.5–8.5 s) is the intended reading hold. The problem is the qualifiers the voice stresses. "प्रति ₹1,000 deposit · ब्याज समेत" (highlighted at 1.54 and 3.46) is about 32 px, and the source line, the "1 April 2023…" line and the red header "अवधि | रकम" are about 28–32 px. A phone viewer can't read the two things the narration points at.

1. Subline: put "प्रति ₹1,000 deposit · ब्याज समेत" on its own line under the title, left-aligned, at 40 px Hindi. Keep the highlights on "₹1,000" (1.54) and "ब्याज समेत" (3.46) and make the highlight band match the larger text.
2. Make room by cutting the row height from 82 to 76 px (text stays 44 px). That frees about 48 px for the title block: title 44 px at y 185, subline 40 px at y 240, red header row from y 300 to 350, rows from y 356 to 964.
3. Red header "अवधि | रकम": raise to 36 px bold white.
4. Move the source line "स्रोत: … Kisan Vikas Patra Scheme, 2019" and "1 April 2023 या उसके बाद खुले KVP" to one 32 px line beneath the card (y 1010–1050). Supporting colour is fine there, as long as it no longer crowds the title.

The scene lasts 8.58 s: every time in it is between 0 and 8.58.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s120.html`: one `<section class="vs-scene" id="s120" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
