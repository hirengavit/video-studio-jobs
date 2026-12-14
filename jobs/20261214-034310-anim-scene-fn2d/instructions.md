# Fix animated scene s030

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s030" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s030), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s029.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:india-post-delivery-van` (and `photo:india-post-delivery-van-cutout`, its subject cut out): a red India Post mail or delivery van on a street or outside a post office, whole van visible, side or three-quarter view (Mail Van) (shown in the scene before; use it where this scene continues that frame), 1920×1440; `photo:rms-mail-van-railway` (and `photo:rms-mail-van-railway-cutout`, its subject cut out): an Indian Railway Mail Service (RMS) mail van / postal railway coach on a train, side view, the coach clearly visible (Mail Service Coach) (shown in the scene before; use it where this scene continues that frame), 1184×888. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

## What to change

The current file is `inputs/current/s030.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The table holds, then the cut to #apply comes at 2.4 s, and the three rows arrive on their words (2.7, about 4, 5.7 s). "MAXIMUM" lands on "ये maximum हैं" (7.8 s) and the Head of Circle badge on its words. Problems:
- The red label "सीमा घटा सकते हैं" with the down arrow is on screen by 10.1 s. The voice only says "घटा सकते हैं" at 2.4 s into s031, and s031 plans exactly that label then (kit: never show before the voice).
- The left card is sized for many more rows. Its three rows sit in the top half, and the bottom half of the card is empty the whole scene.
- The English office names have no Hindi translation beneath (kit: postal terms in English with the translation under them).

1. Remove the down arrow and the "सीमा घटा सकते हैं" label from s030. s031 brings "घटा सकते हैं" in at 2.02 s.
2. Spread the three office rows over the card height: rows at about y 380, 600 and 820, with icons scaled about 1.3×. Or shrink the card to end about 60 px below "BOs", so it's sized for what it holds and isn't half-empty.
3. Under each office name, add its Hindi meaning in 34–38 px warm grey (#6f6a63), e.g. "RMS Head Record Offices" over "RMS प्रधान अभिलेख कार्यालय", "Sub Record Offices" over "उप अभिलेख कार्यालय", "BOs" over "शाखा डाकघर".
4. Move the "local police से बात करके" chip to 11.3 s (its spoken word), not 10.46 s.

The scene lasts 12.64 s: every time in it is between 0 and 12.64.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s030.html`: one `<section class="vs-scene" id="s030" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
