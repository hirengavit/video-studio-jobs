# Fix animated scene s327

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s327" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s327), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s326.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s327.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

There is a continuity break at the seam: s326 ends with the red heading "याद रखने वाली बातें" over "6 बातें", but from s327's first frame the heading is gone, and only "6 बातें" sits at the top for the whole scene (and at s328's seam). The chain also still has the tiny-label problem. The timing works: Record Officer on its word, Preservation on "file करता है", "form numbers" on "तीसरी बात".
1. Keep the heading "याद रखने वाली बातें" (#9e1b1b, same size and position as in s326) on screen for the whole scene. Don't remove or fade it at the start.
2. Labels for HSA check, Record Officer check & filing and Preservation: Inter 700, 34 px, ink, with the icon slots dropped as in s325. "Record Officer check & filing" goes on 3 lines ("Record Officer" / "check &" / "filing") to fit the 190 px box.
3. HSA check pops at 0.0, while the voice is still on "लिखता है" and never names HSA. Give it its own beat: pop it at 0.4 s, and move Record Officer to 1.9 s (its word) instead of 0.98 s.
4. When the chain completes (about 5.2 s), sweep a soft #fde9a6 band left to right along the arrows over 0.8 s, before the pill changes to 3/6, to show the chain is complete.

The scene lasts 8.84 s: every time in it is between 0 and 8.84.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s327.html`: one `<section class="vs-scene" id="s327" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
