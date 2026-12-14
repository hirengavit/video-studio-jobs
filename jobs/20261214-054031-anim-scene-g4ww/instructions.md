# Fix animated scene s178

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s178" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s178), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s177.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s178.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The beats are on time ("Divisional Head" dims and the card slides up near "Sunday या holiday" at 2.7; "कौन से लेन-देन" ~7.3; "items की कितनी सीमा" ~9.8). But the new card is a thin strip with tiny type (about 40 px, the pills about 34 px), and the middle of the screen (y 430–820) stays empty. On a phone the main point of the scene can't be read.
1. Make the Sunday/holiday card the main element: x 200–1720, y 380–960 (it fills the space the chips and grey line leave). Set "Sunday / holiday पर office खोलना" at 56 px on line 1 at y 470. Put "→ Circle Head या Regional Head" on line 2 at y 580, also 56 px, in ink with the two Head names bold. Keep the SUN calendar icon at scale 2 at the left of line 1.
2. Change the two lines "कौन से लेन-देन" and "items की कितनी सीमा" from 34 px pills to 44 px pills at y 760 (x 360–900 and 1020–1560). They still arrive at 7.28 and 9.84, each `fade` 0.4.
3. Keep the "Reg. 4(1) · Regulations 2024" postmark at bottom right from s177 (it vanishes at the cut now). The rule is the same, and it shouldn't jump out on a cut.
4. Move the Circle Head + Regional Head `pulse` from 4.26 to 4.6, on the spoken "Circle Head". The pulse doesn't show on the sheet now; use scale 1.08 so it reads.

The scene lasts 11.66 s: every time in it is between 0 and 11.66.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s178.html`: one `<section class="vs-scene" id="s178" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
