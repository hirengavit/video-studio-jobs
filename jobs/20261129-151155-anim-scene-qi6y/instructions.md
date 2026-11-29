# Fix animated scene s138

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s138" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s138), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s137.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s138.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cheque on "cheque से" and "nominee या claimant को" read well. But the bottom band "death का अपवाद = आम withdrawal सुविधा" (y 900–980, across both cards) is drawn over the left card's last lines: from 3.7 s the struck slate line "DM का अपना फ़ायदा" vanishes behind the band, and the band's top edge touches the "PM CARES Fund में वापस" chip. That is a text-over-text overlap a viewer sees for 5 seconds.

1. Move the band into the right card only, where there is room under the cheque caption (which ends near y 840): a rect at x 1000–1760, y 870–960, rx 12, envelope fill #f3ead6. Write the text at 40 px in two lines if needed ("death का अपवाद" / "= आम withdrawal सुविधा"), centred, with at least 16 px padding. The left card stays exactly as s137 left it, so the struck line stays visible.
2. Keep the `strike` (slate #4b4f58) at 7.83 on "= आम withdrawal सुविधा" only. With the two-line layout, aim it at the second line's words.
3. Remove the double space before "=" in the band text ("अपवाद  = आम" → "अपवाद = आम").
4. Fade the band in at 4.2 s (on "Death का ये अपवाद") instead of 3.57 s, so it arrives on its words and not before.

The scene lasts 9.13 s: every time in it is between 0 and 9.13.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s138.html`: one `<section class="vs-scene" id="s138" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
