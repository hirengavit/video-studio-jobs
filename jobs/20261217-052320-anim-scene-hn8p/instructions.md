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

**Components.** The storyboard asks for `exam-trap` (Exam trap): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: exam-trap: the banner sentence, the two cards' labels, names, Hindi lines and stamp numbers or short codes (up to about 4 characters), which card is the trap, the underlined words, the remember bar.

## What to change

The current file is `inputs/current/s152.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The trap half works. The banner is there at the cut (3.43), the trap line fades in, AOPU slides in from the left on "AOPU" (about 4.8 s) and APPU from the right on "APPU" (about 7.4 s), and "दो अलग" gets underlined. But the timeline at the start breaks continuity with s148–s151. The title changes from "APPU की कहानी" to "APPU की समयरेखा". The cards are a different, smaller design: no "1 APRIL" or yellow key card, no "तैयारी का सम्मेलन" or "कानूनी शुरुआत" tags, and the card texts are rewritten ("AOPU बना", "नाम: APPU" in grey). The storyboard says "as s151's first shot", and a viewer sees the timeline jump.

1. `#tl`: rebuild it with exactly the s151 timeline. Title "APPU की कहानी", the same five slots, card sizes and texts (card 1 with the chip and the "काम:" line, yellow card 2 with "1 APRIL" and the AOPU pill, card 3 "भारत member बना", card 4 "Yogyakarta Congress / Indonesia / नाम: APPU"), and both tags under cards 1–2. Then pop "2002" and grow the track to the end.
2. Card 5: same style and size as the others, yellow key card. "Headquarters" 40 px bold, then "Bangkok" 44 px red, sliding up at 0.39 as planned (now it says "Bangkok मुख्यालय" at about 28 px).
3. Trap line underline: move the `underline` of "दो अलग" from about 11 s to 9.24 s, so it lands with the voice's "दो अलग" (7.4–10.1).
4. Trap cards: they sit at y about 380–830 with an empty bottom third. Scale both cards and the "=" by 1.2, centred at y about 640, so the comparison fills the frame.

The scene lasts 11.35 s: every time in it is between 0 and 11.35.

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
