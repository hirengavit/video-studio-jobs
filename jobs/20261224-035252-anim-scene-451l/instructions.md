# Fix animated scene s162

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s162" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s162), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s161.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s162.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. The due date "अगले महीने का 6th working day तक" is squeezed beside the small calendar inside the strip at about 14 px, so it can't be read on a phone. It's the scene's main fact, and the screen notes include "by the 6th working day of the next month". Put it on its own line under the strip, as the storyboard says: a `<text>` at x1820, y1050, text-anchor end, 'Noto Sans Devanagari' 36px weight 700, ink #2b2622, with "6th working day" in #8a5d00. `type` it at 1.00 (cps 26), then `underline` words:'6th working day' (#f2b705) at 1.30 in place of the ring. Make the calendar bigger (scale 0.8) at x1700, y940 so it sits in the strip's right end and doesn't collide.
2. Leave the stamp's red face empty only until "STR" is said: `stamp` the "STR" lettering at 3.6 (the voice says "STR" at about 3.6–4.0), not 4.19, so the bare red block doesn't sit 1.3 s with no meaning.
3. The empty white card on the right sits blank for the whole #str shot (about 6 s) and on into s163. Bring it in late: `fade` the right card at 8.4 (dur 0.4) instead of having it from 2.85, so it arrives just before its chips in s163.
4. The Hindi translation "संदिग्ध लेनदेन रिपोर्ट" is in the highlight yellow. Per the key-term rule, the translation sits smaller and lighter, and yellow is for highlights only. Use #f3ead6 (envelope) at 34px, weight 500.

The scene lasts 8.73 s: every time in it is between 0 and 8.73.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s162.html`: one `<section class="vs-scene" id="s162" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
