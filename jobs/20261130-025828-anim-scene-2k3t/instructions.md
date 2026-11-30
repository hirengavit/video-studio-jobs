# Fix animated scene s264

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s264" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s264), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s263.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s264.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The seam carries rows 1–2 exactly. Row 3 "Report" comes at 0 s, "HPR" + "से भेजी जाती है" at 0.7–2.5 s (spoken at 0–2.2 s), row 4 "SBCO" at 3.2 s and "नया ब्याज जाँचता है" at 4.1 s (spoken at 2.2–7.1 s). "ज़रूरत पर" and "HAINTRPT" come at 6.6–7.4 s, on "ज़रूरत पर HAINTRPT से" at about 7.1 s. The long hold after 3.4 s is a reading hold while the voice finishes, and it is fine.
1. Same as s263: the Hindi lines ("से भेजी जाती है", "नया ब्याज जाँचता है") are about 26–28 px. Set them to 36 px, and "Report"/"SBCO" to 52 px, to match the s263 fix so the rows stay consistent.
2. "ज़रूरत पर" before HAINTRPT is grey at about 26 px. Set it to 36 px (still supporting grey #6f6a63) so the condition reads together with the menu name.
3. Row 3 puts "HPR" (red bold) on the second line next to the Hindi, while rows 2 and 4 put their menu names (HACINT, HAINTRPT) on the right as highlighted tags. Move "HPR" to the right column in the same Inter Bold 52 red style at x ≈ 1500, and keep "से भेजी जाती है" as the Hindi line, so all three menu names line up in one column.

The scene lasts 10.34 s: every time in it is between 0 and 10.34.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s264.html`: one `<section class="vs-scene" id="s264" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
