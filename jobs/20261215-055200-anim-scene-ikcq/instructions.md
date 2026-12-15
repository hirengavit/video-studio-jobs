# Fix animated scene s037

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s037" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s037), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s036.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Components.** The storyboard asks for `exam-trap` (Exam trap): their code is in `inputs/components/`. It is a starting point, never a template to fill in: mould it to this moment. Change anything (layout, size, number of items, wording, motion, timing to the words, how it combines with the rest of the scene), remove every part that doesn't serve the idea, add what's missing, and improve it wherever you can see how. Use only the parts that help; if it doesn't fit once you're writing, build something better instead. Easiest to change: exam-trap: the banner sentence, the two cards' labels, names, Hindi lines and stamp numbers or short codes (up to about 4 characters), which card is the trap, the underlined words, the remember bar.

## What to change

The current file is `inputs/current/s037.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The exam-trap banner, the big "DRC", the green card with its tick on the full form, and the slate card struck and crossed after "गलत" (7.3 s) all follow the voice and use the right colour roles. The cut to "DRC किससे बचाता है?" and the card on "usable backup" with "backup" highlighted are right. The problem is that both sub-shots use only the top half of the frame. The two trap cards sit at about y 280–540 and the lower 450 px stay empty. "Data Recording Centre" is small, so its strike-through is hard to see on a phone.

Fixes:
1. In #trap, enlarge both cards to about 800×420 each, at x 140 and 980, y 400. Put "DRC" Inter Bold 110 at y 330, so the pair fills y 270–820 with even margins.
2. In the slate card, set "Data Recording Centre" to Inter Bold 56 and give the strike a 5 px slate line. Put the slate cross (about 90 px) at the lower right, in the same spot as the green tick on the other card.
3. In the green card, set "Disaster Recovery Centre" to Inter Bold 56 and the Hindi beneath it to Noto 40 grey. That way the two cards match in weight and only the colour and mark differ.
4. In #protect, make card 1 1400×200 at y 360 with its text at 56 px. Pop it at 10.0 s, when "DRC किससे बचाता है?" ends, instead of 11.0 s, so the screen doesn't sit as a heading alone for about 2.6 s. Keep the "backup" highlight on 13.4 s.

The scene lasts 13.58 s: every time in it is between 0 and 13.58.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s037.html`: one `<section class="vs-scene" id="s037" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
