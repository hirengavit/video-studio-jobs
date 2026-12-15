# Fix animated scene s038

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s038" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s038), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s037.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s038.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cause comes before the effect: the primary gets its slate cross on "बंद कर" (about 5 s), then the green arrow to the DRC. The bottom line "एक site पर निर्भरता कम" lands on its words. The first problem is that card 2, "recovery की व्यवस्था", is on screen for only about 1.6 s before the cut to #sites, so it can't be read. The second is that the two `rmfs-server` icons are about 100 px tall inside 640×560 white cards, so the main objects are tiny and the cards are mostly empty. The DRC's status dot also never turns visibly green, so the only "it took over" signal is the arrow.

Fixes:
1. Bring card 2 in at 0.1 s (slide from down, same spot as storyboarded) so it holds about 2.5 s together with card 1. Move the cut to #sites from 2.30 s to 2.6 s; the voice is on "कोई बड़ी खराबी" there.
2. Scale both `rmfs-server` pieces from 0.7 to 1.6 and centre them in their cards (at about (500 640) and (1420 640)). Make the primary's slate cross the same size as the bigger server.
3. At 5.92 s `color` the DRC server's status dots to #2e7d4f (dur 0.4) together with the arrow, so the DRC visibly comes alive. Apply `pulse` (amount 0.08) to the DRC card at 8.74 s.
4. Make the bottom line "एक site पर निर्भरता कम" Noto Bold 52 ink at y 960, with "निर्भरता कम" in amber #8a5d00. It is the scene's point and reads like a caption now.

The scene lasts 13.36 s: every time in it is between 0 and 13.36.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s038.html`: one `<section class="vs-scene" id="s038" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
