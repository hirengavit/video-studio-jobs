# Fix animated scene s181

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s181" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s181), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s180.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s181.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s180 is exact. #r4 lands on "का" with its underline, then the cut to the two forms on "दो forms". The problem is the forms beat. The narration says "दो forms याद रखिए", but the names to remember are small: "SB-eKYC-1" is about 40 px inside the red header band of a form that fills only about a quarter of the width. The white label cards under each form are thin and stay empty for seconds (#f2's stays empty all scene). That isn't what the storyboard planned (a label card with "SB-eKYC-1" bold 64 px + "सहमति का form" 44 px).

1. #f1/#f2 label cards: make each label card about 420×150 (under each form, y ≈ 870–1020 after the forms move up). Type "SB-eKYC-1" in Inter bold 64 px ink on the white card at 5.57 s. Then fade "सहमति का form" in Noto Sans Devanagari 44 px grey #6f6a63 beneath it at 7.07 s. Keep the red header band as a plain band (or the same term at its current size). The key term must be the biggest text on screen.
2. Forms: raise the scale from about 0.9 to 1.2 and move the centres to x 600 / x 1320 so the pair fills the width with even margins, and keep the forms above y 840 so the label cards and s182's #note (y 900–1000) still fit. If space is short, move #note to sit under the label cards, not over them.
3. #r4 (y ≈ 820): its second line "खुद मौजूद होना ज़रूरी" and its underline sit on the card's bottom edge. Move #r4 up 20 px or grow #rules 30 px taller so the underline clears the border by at least 16 px.
4. Caption "दो forms · सांकेतिक चित्र" sits at y ≈ 170, crowding the series pill row. Move it down to sit directly above the forms (y ≈ 230), grey 36 px.

The scene lasts 8.79 s: every time in it is between 0 and 8.79.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s181.html`: one `<section class="vs-scene" id="s181" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
