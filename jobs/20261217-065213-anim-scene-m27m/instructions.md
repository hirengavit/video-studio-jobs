# Fix animated scene s310

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s310" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s310), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s309.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s310.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The cut from the compare cards is fine (a new idea, "Continues: no"). The automatic check's sudden changes at 3.67 and 3.91 s are the stamp landing, and the one at 7.58 s is the planned cut to the banks; all are intended. The phone icon anchors the opening on "किसी भी नाम का मतलब ये नहीं". But the stamp's headline is an English sentence, "Never share an OTP", over a Hindi line: the kit allows only terms in English, and no sentence in two languages. The phone icon is also small for the space above the card, and the issuer's grey Hindi line is under 32px.

1. Fact-stamp card: make the Hindi line the headline, "OTP या PIN किसी को नहीं बताना", at 56px white in Noto Sans Devanagari, and drop the English sentence (the white strip can hold just "OTP · PIN" in Inter, or be removed). Keep the `stamp` at 3.64 s.
2. Phone icon #i-otp-phone: raise the scale from 1.6 to about 2.4 and centre it in the space above the card (about y 330), so the opening frame isn't a small icon on an empty canvas.
3. Shot 2 grey line "customer का खाता रखता है": 34px in #6f6a63, at least 16px below "Issuer bank".

The scene lasts 11.05 s: every time in it is between 0 and 11.05.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s310.html`: one `<section class="vs-scene" id="s310" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
