# Fix animated scene s249

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s249" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s249), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s248.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s249.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
1. The slate chip "→ 1 साल बाद नष्ट" sits on top of the monitor icon in the "Scan की गई images" card (it covers the monitor's lower half). Move the chip below the "original account-opening / पहचान document" card, or above the monitor with at least 16 px clear on every side, so the chip and the icon never overlap.
2. Make the struck chip's text readable on a phone. It is about 32 px now, with the strike line through it. Raise it to 40 px Noto Sans Devanagari and widen the chip to match. Keep the slate strike and the slate cross at 2.88 s.
3. The note "नए records: अपनी अवधि, अलग" is squeezed into the top of the "Physical KYC forms" card and touches the form icon. It also reads as if it belongs only to KYC forms. Move it to a sand strip of its own under the two cards, in place of or just above the "सिर्फ CPC के scanning records" bar (y ≈ 960–1010), at 40 px Hindi. Keep it fading in at 4.38 s on "नए records".
4. In #permanent, the row-1 `words` type-on ends about 1 s after "Register" is said (12.1 s). Start it at 8.40 s and end it by 11.0 s, so the full name is up before the "हमेशा" postmark stamps at 12.10 s.

The scene lasts 13.08 s: every time in it is between 0 and 13.08.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s249.html`: one `<section class="vs-scene" id="s249" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
