# Fix animated scene s051

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s051" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s051), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s050.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s051.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The seam with s050 is right: same map, the houses' cells light yellow on "उनके DIGIPIN". The point is clear, but three text items read poorly on a phone.

1. Label "DIGIPIN: अलग-अलग" (from 1.74 s) is bare ink text lying over the grid and street lines, and it runs to the map card's right edge beside the red pill. Put it in a pill drawn in the scene: fill #fde9a6, 2 px #f2b705 outline, text #8a5d00, 48 px Noto Sans Devanagari bold. Place it on its own line just under the "PIN code: एक" pill (about 70 px lower) with at least 40 px clear of the card edge. Keep the `pop` at 1.74.
2. The second line in the bottom bar, "जगह नहीं लेता" (7.98 s), renders at about 34 px, far smaller than the 52 px line above it. Make it 48–52 px. Grow the bar to y 880–1000 so both lines sit inside it at 1.3× line height, then keep the `underline` on "नहीं" (`words: 'नहीं'`) at 8.74.
3. The per-house "code tags" are hairline grey dashes that read as nothing. Draw each as a small white tag, 110×40 with a 2 px #ead9a8 border, holding a 70×10 grey (#6f6a63) bar, beside its house. Keep the 0.12 stagger and still use no invented codes.
4. The bottom bar covers the map's bottom grid row and border, so it looks pasted on. Either move the bar fully below the map card (scale the map to 0.95 and shift it up so the card ends at about y 860) or give the bar the full card width with a 2 px #ead9a8 top border, so it reads as a deliberate footer.

The scene lasts 11.71 s: every time in it is between 0 and 11.71.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s051.html`: one `<section class="vs-scene" id="s051" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
