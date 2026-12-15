# Fix animated scene s152

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s152" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s152), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s151.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:nsc-certificate-paper` (and `photo:nsc-certificate-paper-cutout`, its subject cut out): A National Savings Certificate (India Post) paper certificate, the whole certificate visible and readable as an NSC, no holder's personal details legible (India 1953 50R Post Office National Savings Certificate front and back) (shown in the scene before; use it where this scene continues that frame), 1388×1446. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s152.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
The Passbook / Statement chips pop and are struck through in slate on "से अलग है" (about 3 s), which is clear. The certificate card's rows land on time: CINTC at about 5.5 s, 30 April 2025 at about 7.7 s, the Internet Banking line at about 10 s, and the download arrow at about 12.3 s. But the rows are set as words scattered across columns: "Office में  …  Finacle  से  [CINTC]" and "Online उपलब्ध  …  30 April 2025  …  से". They read like broken sentences, and "Finacle से CINTC" says the wrong thing; the voice says "Finacle के CINTC से". After the header strip shrinks, "ब्याज प्रमाण-पत्र" is about 28 px, below the kit's 32 px minimum for Hindi.
1. Row 1: set it as one phrase, "Office में: Finacle के [CINTC] से", left-aligned with normal word spacing. Keep CINTC in the menu-style pill inside the line.
2. Row 2: set it as one phrase, "30 April 2025 से online उपलब्ध", with the date bold red at the start, left-aligned. Row 3 stays "Internet Banking: customer खुद download कर सकता है".
3. Header strip: keep "ब्याज प्रमाण-पत्र" at least 34 px and "तय अवधि के ब्याज की जानकारी" at least 40 px; make the strip taller (about y 170–400) instead of shrinking the text.
4. Raise the row text to about 44–48 px (Hindi at least 40 px) and spread the three rows evenly over the card (about y 480, 640, 800), so the card doesn't keep an empty fourth band at the bottom.

The scene lasts 13.70 s: every time in it is between 0 and 13.70.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s152.html`: one `<section class="vs-scene" id="s152" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
