# Fix animated scene s265

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s265" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s265), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s264.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s265.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The answers are on screen before the voice says them. At 0.2 s row 4 already shows "6 साल" and its whole grey line, and row 5 already shows "Form 121 records" and "7 साल". "7 साल" is only spoken at s266 1.1 s, so it sits there about 10 s early. The kit says: "Do not show anything before the voice reaches it." The seam also jumps: s264 ends with row 4's line as "लेनदेन के FY के अंत से" and a row-5 line "प्राप्ति के tax year के अंत से". At s265 0.2 s the row-4 line has changed wording and the row-5 line is gone. Apart from one highlight, nothing moves from 0.25 to 5.1 s.

1. Hide `#r4-val` ("6 साल") and `#r5-val` ("7 साल") at 0 (opacity 0). Pop `#r4-val` at 4.18 on "6". Leave `#r5-val` hidden to the end of the scene so that s266 pops it at 1.14 on "7".
2. Hide row 4's grey line at 0 and fade it in at 1.44 on "लेनदेन". Hide row 5's name "Form 121 records" at 0 and reveal it at 5.08 on "Form 121". Fade "जिस tax year में मिले," at 7.86 as now. (Also flag s264: its last frame must not show the row 4–5 values or the old wordings, or the seam will still jump.)
3. The grey Hindi lines under the values ("जमा होने से", "लेनदेन वाले FY के अंत से", "जिस tax year में मिले, …") render at about 28–30 px, below the kit's 32 px floor for Hindi. Set them to 34 px with line-height 1.3. Let the long row-5 line wrap to two lines inside the value cell rather than shrinking it.
4. When rows 2–3 turn grey at 5.08, also clear the "अंत से" highlight on row 4 (keep "6 साल" amber), so only one highlight shows once row 5 starts.

The scene lasts 9.32 s: every time in it is between 0 and 9.32.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s265.html`: one `<section class="vs-scene" id="s265" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
