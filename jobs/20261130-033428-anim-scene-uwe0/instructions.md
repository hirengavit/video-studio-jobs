# Fix animated scene s370

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s370" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s370), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s369.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s370.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The passbook card finishes correctly: row 3 "SB-27 / SB slip" arrives at 0.32 s, and the card now holds all three forms from the screen notes. The cut to #mob at 3.78 s lands on "आख़िर में mobile number". The broken link and the "लेनदेन ✕" chip land on "नहीं जुड़ा … लेनदेन नहीं होता". The stills in the check notes are holds while the words land, so they are intended.

Fixes:
1. Order card postmark "13.01.2022" (#mob, left card): it is about 20 px on screen and can't be read on a phone. Scale the postmark up to about 1.6× (date text at least 36 px) and keep it inside the card's right edge, or set the date as a 40 px line under "SB ORDER 01/2022".
2. #mob top tier: the passbook and phone are small (about 230 px tall) next to a mostly empty right side. Scale the passbook piece and the phone by about 1.25 and spread them across x 960–1800, with the "लेनदेन" chip at the right end. Keep the tier inside y 160–520.
3. From 3.78 to 5.34 s only the heading is on screen. Bring the order card in at 4.7 s (on "Fraud रोकने वाले") rather than 5.34 s, so the new screen has its anchor sooner.

The scene lasts 12.68 s: every time in it is between 0 and 12.68.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s370.html`: one `<section class="vs-scene" id="s370" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
