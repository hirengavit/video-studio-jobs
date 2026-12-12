# Fix animated scene s208

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s208" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s208), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s207.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s208.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s207 is clean, and the timing is right. "List of Articles की जाँच" is highlighted and the term card arrives on "List of Articles" (3.5–5.4 s). "झाड़ू, सब व्यवस्थित" is highlighted on "office, साफ़ और व्यवस्थित". Column 1's items stay clear of the term card. The problem is the look of the term card. The storyboard and the kit ask for the key-term card: a white card with a perforated red stamp edge, the English term bold and large, the Hindi beneath. What renders is a small sand-coloured chip with about 44 px red English, which reads as a caption rather than the lecture's key term. The scene does say "सबसे ज़रूरी", so this item needs the most weight.

Fixes:
1. Restyle the term card at column 1's foot (x 140–640, y 840–980) as the storyboard's term card: a white (#ffffff) fill with the perforated stamp edge in #9e1b1b. "List of Articles" in Inter bold, ink #2b2622, at 56 px (as large as fits the 500 px width). "वस्तुओं की सूची" in Noto Sans Devanagari at 40 px, #6f6a63, beneath, fading in 0.5 s after the English lands.
2. Make the "Office" pill `pulse` at 0.36 s visible: scale it to 1.08 and back over 0.4 s, with a soft #fde9a6 `highlight` on both Office items until 3.5 s. Then the highlight moves to "List of Articles की जाँच" as planned, so the voice's "office साफ़ करके बंद करना या सौंपना" has something on screen that answers it.

The scene lasts 11.56 s: every time in it is between 0 and 11.56.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s208.html`: one `<section class="vs-scene" id="s208" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
