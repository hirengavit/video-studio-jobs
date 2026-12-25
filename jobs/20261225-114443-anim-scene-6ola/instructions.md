# Fix animated scene s217

Read `inputs/CRAFT.md` (rules every scene follows), `inputs/storyboard.md` (the parts for this scene: "Shared",
"Continuity", its section "## s217" and its neighbours'; follow its section closely), `inputs/SCENES.md` (the narration and word times for
s217), `inputs/SCENE-API.md` (how to write a scene file on the engine), `inputs/kit.json` (the channel
kit) and `inputs/pieces.md` (library pieces:
place them with `<use href="piece:<id>" transform="..."/>` and animate their parts by id; and sets: places with
named spots and framings, pictured in `inputs/sets/<id>.jpg` with the spots marked). If the storyboard puts
this scene in a set, build it on the set (see SCENE-API.md, "Sets"): the character and props on its spots, the
camera on its framings.
`inputs/screen-notes.md` is the script writer's notes for the visuals: what goes on screen that the voice
doesn't read (full tables, lists, document cards, on-screen words). Where the narration says something is on screen
("the table is on screen", "screen पर है"), show every row or item the notes give for it, complete, spelled as the notes give them and readable: never only the ones the voice names. Fit it on screen (smaller rows, two columns), never let it run off the frame.

**The header is drawn by the app.** A fixed frame (section, series) sits above every scene: never draw a section label, a series tag or anything in the top band (y < 150). Instead put the words on your <section>: `data-section="…"` and `data-series="…"` (from the storyboard).

**Continuity.** The scene before this one, as finally written, is `inputs/previous/s216.html`. Where the storyboard continues its layout, keep the same positions, sizes and colours, and start from the camera framing it ended on (a zoom that is held at its end continues here, or it returns before the cut). Reuse its element ids and pieces rather than redrawing them differently.

**Real photos and clips** for this scene (SCENE-API.md, "Real photos and clips"; the files are in `inputs/materials/`, open them to see what they show): `photo:nsc-certificate-paper` (and `photo:nsc-certificate-paper-cutout`, its subject cut out): A National Savings Certificate (India Post) paper certificate, the whole certificate visible and readable as an NSC, no holder's personal details legible (India 1953 50R Post Office National Savings Certificate front and back) (shown in the scene before; use it where this scene continues that frame), 1388×1446. **They were found, so use them:** the storyboard's plan for them applies, and any "no photo" alternative it describes does not. Show them in the way that suits this moment.

**Not found:** kisan-vikas-patra-certificate (A Kisan Vikas Patra (KVP) paper certificate issued by India Post, whole certificate visible, no holder's details legible). Show these another way (drawn, or with words), never with a made-up photo.

## What to change

The current file is `inputs/current/s217.html`. Change it as follows, and keep everything else that works. Fix crowding by moving or resizing things, never by deleting what the storyboard planned to show:

The director asked for these fixes:

1. Typeface (most visible): English words inside Hindi lines fall back to a Times-like serif, so the title and NSC rows change font at the cut from s216, which is sans. Set `font-family="'Noto Sans Devanagari', Inter, sans-serif"` on every mixed text: title "NSC बनाम KVP: premature closure", the three NSC rows, "+ एक और", "Deposit की तारीख से", "+ 2 साल 6 महीने बाद", "साधारण premature closure भी". Keep sizes, weights and positions the same as s216, so nothing shifts at the seam. Check that "Gazetted Officer pledgee का forfeiture" still ends inside the NSC card (x 880 or less), as it does in s216.
2. A thin grey smudge shows just under the NSC red band, above the slate cross (about x 630–860, y 495–520). It looks like a picture mostly hidden behind the band. Either put that picture fully inside the band at top right, the same size as the KVP certificate and drawn after the band, or remove it from this scene.

The scene lasts 9.22 s: every time in it is between 0 and 9.22.

**No character.** This channel has NO recurring character: never place the host rig (no data-rig, no rigs block) and plan no person on screen. Present ideas the way a great lecture deck would, but animated: exact-word document cards (highlighted phrase by phrase), points that build one at a time, timelines, side-by-side compare cards, one key term in focus, icons and small drawn objects, quick checks and recap cards, in the kit's colours and fonts, with the fixed places the channel's rules name. Every element lands on the word it belongs to, then holds long enough to read. Clarity first: big readable text and elements that use the frame (even margins, never a small card in a big empty canvas), nothing cramped or cut off at the frame edge.

Write `out/s217.html`: one `<section class="vs-scene" id="s217" …>` with the SVG and a
`<script type="text/scene">` block. Use the engine's
physical actions (hold, pour, fall, place, level) instead of building them yourself.

**Look at your own frames before you finish.** Run `node look.mjs`: it renders your scene with the real engine
and writes `out/look.jpg`, six moments across the scene, plus `out/look.json` with the engine's warnings.
Open the picture and check it like a viewer on a phone would: is every word readable, on its own background,
inside its card, inside the frame? Does each thing arrive on its word and hold? Nothing missing, nothing
doubled, nothing squashed? Fix what you see, run `node look.mjs` again, and only then run `node check.mjs`
and fix what it reports.
