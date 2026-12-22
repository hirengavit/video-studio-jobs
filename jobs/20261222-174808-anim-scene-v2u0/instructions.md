# Fix animated scene s240

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s240" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s240), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s239.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s240.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:
Card 3 pops at the cut, and "Force majeure" lands on its word with the translation after it. The meaning arrives word by word, with the highlight on "रोकें या बिगाड़ें" at about 9.7. The seam from s239's dashed slot is clean. The camera push and the small text need work.
1. The push at 2.01 doesn't read as "push 1.12 on card 3". The frames show a slight scale of the whole frame: at 4.0 s card 3 is against the right edge, about 25 px away, and then it eases back. Aim it with `{on: '#card3', zoom: 1.12}` over 2 s and hold to the cut, with card 3 fully in frame and even margins.
2. The translation "अप्रत्याशित परिस्थिति" in the key-term stamp is about 24 px. Make it 34 px 'Noto Sans Devanagari' and grow the stamp to fit rather than shrinking the term.
3. Meaning line 2, "जो service रोकें या बिगाड़ें", touches both edges of the card. Set the meaning as three centred lines: "काबू से बाहर हालात," / "जो service रोकें" / "या बिगाड़ें". Use 36 px, line-height 1.3, with at least 32 px side margin, and keep the highlight sweep on "रोकें" and "बिगाड़ें".
4. The meaning starts at 4.03, but the voice says "काबू से बाहर" at 4.6. Start line 1's first word at 4.6 so the screen doesn't run ahead of the voice.

The scene lasts 10.05 s: every time in it is between 0 and 10.05.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s240.html`: one `<section class="vs-scene" id="s240" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
