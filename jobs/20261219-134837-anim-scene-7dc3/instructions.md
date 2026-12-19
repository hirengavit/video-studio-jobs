# Fix animated scene s274

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s274" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s274), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s273.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s274.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam from s273 is clean: the same card, with the date typing into the postmark. The cut to #insured at 3.58 s and the three cards on "Insured loss, abstraction and damage" (7.34 / 8.58 / 10.04 s), then the green band at 10.76 s, follow the voice. Two things fail a viewer: the scene's key fact is too small to read, and after the cut the screen is nearly empty for almost 4 s.

1. "12 August 1949" is typed at about 18–20 px inside the ring, and this is the one fact of the scene. A phone can't read it. Make the date at least 44 px bold in heading red, set on two lines inside the ring ("12 August" / "1949"), and enlarge the postmark (scale it up about 1.4× around its centre, keeping it clear of the badge "4" as fixed in s273). The pulse at 1.20 s then shows it off.
2. From 3.58 s to 7.34 s only the heading "Insured नुकसान: साफ़ रखिए" is on screen while the voice talks about insured loss. Bring in the three empty card shells (#c1–#c3 outlines with their red top bar) with the heading at 3.58 s (`fade`, dur 0.4, stagger 0.1). At 7.34 / 8.58 / 10.04 s, only their words appear (`words`), so the screen is never bare and the cards still build on the voice.
3. The cards are about 400 px tall but their words sit in the top third, so each card is mostly empty. Either shorten the cards to y 320–600 and move the band up to y 680–820, or centre the term and Hindi vertically in each card. Set the English term to 56 px and the Hindi translation beneath to 40 px (it is now about 26 px, under the kit's 32 px minimum).
4. In #war, apply the same row spacing and 32 px Hindi sub-lines as the s273 fixes, so the seam matches.

The scene lasts 12.48 s: every time in it is between 0 and 12.48.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s274.html`: one `<section class="vs-scene" id="s274" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
