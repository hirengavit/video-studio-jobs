# Fix animated scene s055

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s055" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s055), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s054.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s055.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

Beats land on their words: Sub Account Assistant at ~0.3 s, "सच्चाई जाँचता है" at ~1.9 s, the "महीने के अंत" highlight at ~4.2 s, Postmaster and "verify" at ~7.5 s, Divisional Office at ~9.7 s. The 0.7–7.4 s still is a reading hold, which is fine. The storyboard shrinks the stamp "to give the chain more height", but the chain got smaller instead.
1. Scale the whole chain group up so it fills the space under the shrunk stamp (chain y ≈ 520–960, about 1.5× its current size). Right now the SO, HO and memo labels are ~20–28 px and the badge names ~28 px, which can't be read on a phone.
2. The Hindi captions ("सच्चाई जाँचता है", "महीने के अंत में consolidation") must be 44 px as the storyboard says; they are ~32–36 px now. The role translations ("उप-लेखा सहायक", "पोस्टमास्टर", "मंडलीय कार्यालय") are ~24 px; raise them to ≥32 px. If they don't fit, fade slots 1–2 to the supporting grey instead of shrinking text.
3. Each role-badge piece shows an empty white name field beside the person icon, with the name in a separate box below, so it reads as a blank form field. Write the role name ("Sub Account Assistant", "Postmaster") inside the badge's field in Inter 32–36 px bold, put the Hindi beneath, and drop the extra box.
4. The Sub Account Assistant badge sits on top of the HO building and hides its "HO" label. Place the badge right under or after the HO icon (HO label visible, badge 20 px below) so the step reads "at HO, the SAA…".

The scene lasts 11.90 s: every time in it is between 0 and 11.90.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s055.html`: one `<section class="vs-scene" id="s055" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
