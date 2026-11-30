# Fix animated scene s249

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s249" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s249), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s248.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s249.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The beats land on their words (SBCO at 0.0, "principal का अंतर" at 3.1 against "principal" at 2.8, "ब्याज का अंतर" at 4.34, divider + "अलग-अलग" at 5.98, card 4 at 7.12, "eligible cases" at 9.4), and the stills the check flagged are the intended reading holds. The seam with s248 is clean: the same grid is carried over. The problem is size. The scene's key idea, principal and interest worked out separately, sits in chips about 30 px high inside a card that is half empty.

1. Card 3 chips: raise "principal का अंतर" and "ब्याज का अंतर" to font-size 40 (Noto Sans Devanagari, bold) and widen each chip to about 340 px. Put them on one row at y≈470 inside card 3 (x 130–890), with the ink divider between them, so they fill the card's empty lower half.
2. "अलग-अलग" pill: set it to 40 px and centre it under the divider at y≈530, keeping a gap of at least 12 px from the chips and the card's bottom edge. It now touches the chip row.
3. "बचत बैंक नियंत्रण संगठन": take it off the "SBCO" line and put it on its own line under "SBCO" at 34 px, colour #6f6a63. At about 28 px inline it is below the kit's 32 px minimum for Hindi.
4. "balance जाँचता है": raise it to 40 px, and keep its 1.0 s entrance.
5. Card 4 "eligible cases": raise it to 40 px. The card has the space.

The scene lasts 10.78 s: every time in it is between 0 and 10.78.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s249.html`: one `<section class="vs-scene" id="s249" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
