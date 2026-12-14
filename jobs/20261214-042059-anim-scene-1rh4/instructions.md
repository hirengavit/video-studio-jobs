# Fix animated scene s073

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s073" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s073), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s072.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s073.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. Seam break: s073 is marked "Continues: s072" and arrives by cut, but its first frame shows a different slide (two "ज़्यादा कमाने/देने वाला office" cards with bars) from s072's last frame (the "कमाने वाला SO / भुगतान वाला SO" cards with the Maximum/Minimum gauges, the "minimum से ऊपर का सारा" note, the "भेज देता है / पैसा मँगाता है" arrows and the two green "नतीजा" pills). Rebuild the s073 drawing from s072's final state: same two cards, gauges, labels, pills and positions, so the cut is invisible; only the footer changes.
2. Footer swap overlaps: at 0.2 s the old footer "HO या cash office से पैसा मिलने पर भी यही नियम" is still visible, ghosted, just above the new summary bar, so two texts share the footer area. Use `swap` from the old footer text to "कमाने वाला → minimum तक · देने वाला → maximum तक" in the same spot (y about 950) at 0.0, dur 0.45, so the old text has left before the new one lands.
3. Pills: the storyboard pulses the left green pill at 2.14 and the right one at 5.52; only the footer words get highlighted. Add `pulse` on the left "नतीजा" pill at 2.14 (amount 0.08) and on the right pill at 5.52, together with the existing footer highlights, so the eye goes from the rule back to the matching card.
4. "तीन examples →" tag: it is about 32 px and sits inside the right card, between "पैसा मँगाता है" and the arrow, where it crowds the arrow. Move it out of the card to the top right of the content area (x about 1640, y 175, right-aligned) at 40 px Noto Sans Devanagari, supporting grey #6f6a63, still fading in at 7.43.

The scene lasts 9.17 s: every time in it is between 0 and 9.17.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s073.html`: one `<section class="vs-scene" id="s073" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
