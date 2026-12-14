# Fix animated scene s160

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s160" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s160), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s159.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

## What to change

The current file is `inputs/current/s160.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

The fade suits a new idea inside the section. The two lanes read clearly left → right with their deciders: Head of Circle on "Head of Circle" (about 1 s) and Head of Division on "Head of Division" (about 6.6 s). The lanes fill the frame well. Two problems: the bottom card shows its words early, and the "₹ सीमा" chip is too small to read.

1. The bottom card "खुला या थैला: कोई रुपये की सीमा नहीं" is already on screen at about 7.2 s, but the voice reaches "खुले और थैले" only at 8.7 s. Start its fade at 8.60 (the kit says nothing shows before the voice reaches it).
2. Make the "₹ सीमा" chip about 220×80 with 40 px text (now about 28 px, and the strike makes it unreadable). Draw the slate strike at 11.72 as one clean line across the chip; don't scrawl over the letters.
3. Raise the source line under the card to 30 px grey (now about 24 px), as the storyboard's grid says.
4. The deciders use a red plus-in-circle where the storyboard asks for `role-badge`. Use `role-badge` (sand badge, ink ring) for Head of Circle and Head of Division, to match the role chips in other scenes, keeping their current place and the text at the same size.

The scene lasts 12.70 s: every time in it is between 0 and 12.70.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s160.html`: one `<section class="vs-scene" id="s160" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
