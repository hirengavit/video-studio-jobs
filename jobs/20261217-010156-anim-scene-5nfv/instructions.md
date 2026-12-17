# Fix animated scene s015

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s015" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s015), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s014.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s015.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. **The wrong statement is never marked wrong.** The voice says "...founding member लिखा हो, तो गलत" (4.4–6.5), but nothing moves from 2.0 s to 5.47 s, and "भारत = founding member" stays plain until the cut. Add `strike` on the remember-bar line at 4.50 s (slate #4b4f58, 0.5 s). Then `pop` a slate cross (#4b4f58, ink-line 3 px, about 44 px) just right of the text at 4.84 s. Hold untouched to 5.52.
2. **The `#timeline` sub-shot (5.52) doesn't match the s013 timeline, so it's a continuity break.** The title turns into a centred "UPU की कहानी", and card 1 drops "General Postal Union" and the "22 देशों के प्रतिनिधि" chip. Rebuild it exactly as s013 ended:
   - red title "UPU: पाँच तारीख़ें" left-aligned at y 200;
   - card 1: "9 OCT" / "Treaty of Bern" / "बर्न संधि" / "General Postal Union" / chip "22 देशों के प्रतिनिधि";
   - slot 2: the yellow key-event card (320×360, #fde9a6 fill, #f2b705 line) with "1 JULY" / "भारत member बना" and "1876" above.

   Only "1878" and card 3 are new.
3. **Card 2 uses an English sentence label.** "India joined / भारत जुड़ा" breaks the kit's language rule (no English labels except terms) and the screen notes ("भारत member बना"). Replace it with "भारत member बना", as in fix 2.
4. **The "दो अलग साल" pill is about 28 px and straddles both cards' bottom borders.** Raise it to 36 px (Noto Sans Devanagari, #8a5d00 on #fde9a6). Centre it at x 960 at the stamps' mid-height, so it sits in the gap between the cards as a bridge between the two stamps, clear of the card borders. Fade it in at 0.40 as planned.
5. **"भारत = founding member" appears at 1.70, before the voice reaches it.** Move the remember-bar `reveal` to 2.80 (just before "founding member" at 3.0), set it in slate #4b4f58 as the storyboard asks, and keep the strike at 4.50.

The scene lasts 10.74 s: every time in it is between 0 and 10.74.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s015.html`: one `<section class="vs-scene" id="s015" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
