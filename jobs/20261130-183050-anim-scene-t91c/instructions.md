# Fix animated scene s218

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s218" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s218), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s217.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s218.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The card carries cleanly from s217. Every non-medical item from the screen notes is there and correct: PLI ₹5 लाख · 40 साल तक, PLI ₹2 लाख · कोई भी उम्र, RPLI ₹1 लाख · 45 साल तक. Each pill and tick lands on its word. The card ends with five rows, which is the most the kit allows. The holds in the check notes are intended reading time.

Fixes:
1. #l3-less "या मुख्य policy, जो भी कम हो" is small and sits loose in the middle of row L3, between the "बाल पॉलिसी" line and the pills. It reads like a stray note. Set it to Hindi 34 px (as the storyboard says) in the supporting grey. Put it right-aligned under the two L3 pills (right edge in line with the pills' right edge, about 8 px below them). Keep it inside the L3 group so it never touches the L4 divider.
2. L5 "Non-medical · RPLI" has no translation line, but L4 does ("गैर-चिकित्सीय"). The kit puts the English term first with its translation beneath. Add "गैर-चिकित्सीय" (Hindi, ≥32 px, grey) under L5's term, in the same position as L4's, and fade it in with #l5 at 10.90.
3. Make all Hindi on the card at least 32 px: the row subtitles and the Hindi inside the pills ("40 साल तक", "कोई भी उम्र", "45 साल तक"). Widen the pills to fit rather than shrinking the text. Keep the row geometry the same as s217 so the cut is invisible. Raise s217's row text to match if needed.

The scene lasts 14.86 s: every time in it is between 0 and 14.86.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s218.html`: one `<section class="vs-scene" id="s218" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
