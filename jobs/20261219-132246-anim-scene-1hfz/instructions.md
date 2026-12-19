# Fix animated scene s238

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s238" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s238), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s237.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s238.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The ITPS tag, the highlight on row 2's "6 महीने" and the bottom strip land on their words. But row 3's "4 महीने" and "Posting से" are already on screen from s236 (only the label text changes at 0.2 s), so the EMS row doesn't build.

1. Build row 3 on the voice from an empty row: label "EMS · International Speed Post" words at 0.0 s, "Posting से" fade at 1.0 s, "4 महीने" pop at 2.3 s ("4 महीने" spoken at 2.1–3.3).
2. Make the "+ ITPS" tag on row 2 at least 36 px text (it is about 18 px now) and put it to the right of the label, not squeezed under it. Keep the pop at 3.9 s and the highlight on "6 महीने" at 5.3 s.
3. Make the bottom strip "समय निकला → कोई claim नहीं" 44 px text with a full-width strip under the card (x 140–1780). It is about 28 px and narrow now. Keep the reveal at 7.5 s and limit the slate strike to the word "claim" at 11.0 s (it now runs across "कोई claim नहीं").
4. Clear the leftover yellow highlights on the row 1 and row 2 labels at the scene start, so the only highlight is the row 2 period at 5.3 s.

The scene lasts 13.00 s: every time in it is between 0 and 13.00.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s238.html`: one `<section class="vs-scene" id="s238" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
