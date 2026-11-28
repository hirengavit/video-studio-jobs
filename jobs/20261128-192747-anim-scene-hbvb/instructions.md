# Fix animated scene s154

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s154" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s154), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s153.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s154.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The #excess half is good: the SB card slides in on "Post Office Savings Account", "4%" pops at 4.22 on "4 percent", and the rate line carries the date and source. In #track (5.86 to the end) the whole idea is a thin line at y 860 with small labels, and the top 60% of the screen stays empty for about 6 s. The track has to stay at y 860 because s155 starts from it. The pin labels fade out at 0.90 in s155, so they can move without breaking the seam.

1. In #track, make the pin labels larger and higher: "जमा की तारीख" and "refund से पिछले महीने का आख़िर" at 60 px ('Noto Sans Devanagari', weight 700, ink), baseline y 700, with a 3 px ink leader from each label down to its pin. Make the pins taller (stem y 720–860, head r 14).
2. Raise "4% SB ब्याज" to 64 px in #8a5d00 and centre it above the band at y 800, clear of the leaders. Make the sand band 40 px tall (y 830–870) so it reads as a span.
3. Bring the right pin and its label in at 7.6 ("refund वाले महीने से") instead of 9.32. Let the label's words finish by 10.9, so the band at 10.46 grows after the right end is known.
4. In the SB card, raise "डाकघर बचत खाता" to at least 44 px. It renders at about 34 px now. If it doesn't fit, widen the card to x 1260–1800.

The scene lasts 11.69 s: every time in it is between 0 and 11.69.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s154.html`: one `<section class="vs-scene" id="s154" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
