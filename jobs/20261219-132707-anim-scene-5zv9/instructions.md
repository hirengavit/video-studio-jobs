# Fix animated scene s241

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s241" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s241), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s240.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s241.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The still stretches are fine: they are reading holds on the carried-over trap screen, and the jump at 4.43 s is the planned cut to #where. Two real problems: the #where layout doesn't match where s242 picks it up, so the heading and icons jump at the seam, and line 3 of the remember bar is crammed in and too small.

1. #where layout must equal s242's first frame. Right now the heading "Complaint कहाँ करें?" sits centred (x≈960) and the book/portal icons sit small at the far left (x≈190–620). In s242 at 0.0 s the heading is left-aligned at x≈160, y≈220, and the five icons are spread across x 135–1785 at y 440–700 (complaint-channel-icons scale 1.1). Use that exact heading position and those five icon slots here, with the book in slot 1 and the portal in slot 2, so the cut into s242 shows no movement.
2. Remember bar line 3 "+ सबूत: नुकसान delivery से पहले": now it's tucked at the right end of line 2 at about 28 px. Put it on its own line under line 2 (start at x≈200, the same left edge as lines 1–2) at the same size as line 1 (≥40 px, Noto Sans Devanagari, amber #8a5d00). If it doesn't fit, grow the bar upward by about 50 px (y 750–990).
3. Book icon timing: #book pops at 5.78 s, but the voice says "suggestion और complaints book" at 8.8–10.8 s. Show the icon and its label together at 8.6 s ("working hours" is at 7.0 s, so 7.0 s is also fine). Pop the portal at 10.9 s, on "Postal web portal".
4. Icon labels: keep "(working hours)" at ≥32 px (it's about 28 px now), in the supporting grey #6f6a63.

The scene lasts 12.58 s: every time in it is between 0 and 12.58.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s241.html`: one `<section class="vs-scene" id="s241" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
