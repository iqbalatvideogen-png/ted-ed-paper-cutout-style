---
name: ted-ed-paper-cutout-style
description: >-
  Creates cut-paper storybook animation in pure Canvas2D: multiplane parallax landscapes with torn
  edges and paper grain, hinged cut-out puppets with brass-brad joints, limited or two-colour ink
  palettes, gentle camera pushes and match cuts, with a title banner that swings on strings. Works for
  explainers, fables, history and children's stories in 16:9 and 9:16. Use when the user asks for a
  "paper cutout animation", "cut paper style", "storybook animation", "TED-Ed style", "School of Life
  style collage", "papercraft explainer", "risograph look", "two-colour print style", "Lotte Reiniger-like
  silhouettes" or "picture book video".
---

# Paper Cutout Storybook

Turns a script into a moving picture book. Every element is a piece of cut paper: layered hills with a white torn edge, a puppet whose limbs swing on visible brass fasteners, a moon that becomes a lantern in one cut. The camera moves like a multiplane rostrum: slow pans where near layers slide faster than far ones. `templates/scene.html` renders "The Lantern Keeper" (16 s) and supports three themes via `?theme=dusk|riso|daylight`.

## When to use

- Gentle, warm explainers (psychology, nature, folklore, history, literature).
- Children's stories and fables; Shorts that need charm rather than speed.
- Any story where one object can transform into another (match-cut opportunities).

## When not to use

- Fast comedic history with map arrows: use `oversimplified-style`.
- Greek/Norse myth with ornate painted look: use `mythology-storybook-style`.
- Clean flat vector science: use `kurzgesagt-style`.
- Hand-drawn marker on white: use `whiteboard-sketch-style`.
- Real paper stop-motion footage or AI clips: use `ai-video-model-prompting` (stop-motion prompt) instead.

## Inputs

Ask once, batched:

| Input | Default |
|---|---|
| Story or script with beats | required (`script/script.md`) |
| Characters (who, one prop each) | one hero + one companion |
| Theme: dusk, riso two-colour, daylight, or custom palette | dusk |
| Text on screen: none, titles only, or captions | titles only |
| Aspect and length | 16:9 + 9:16, 16 s sample |

## Workflow

1. **Paper script.** For each beat, write: the picture, the paper action (what moves, hinges, unfolds), and the transition. Find at least one **match cut**: two round, glowing or same-shaped objects in consecutive scenes (moon -> lantern, coin -> sun, eye -> window).
2. **Cast sheet.** Design each puppet as 5-9 flat pieces with named pivots (shoulder, elbow, hip, knee, neck, tail). Draw a turnaround only if the character turns; paper puppets usually stay in profile. Hand to `character-design-consistency` for recurring casts.
3. **Layer plan.** For each scene list layers with depth z (sky 0, far 0.18, mid 0.42, near 0.75, foreground 1.3) and which layer the characters stand on.
4. **Sample.** Adapt `templates/scene.html` (THEMES, LAYERS, puppets, shots). Render 10-20 s in both aspects. **Gate: style + sample approval.**
5. **Animate the full piece** scene by scene; reuse puppets and layers; keep a single paper grain fixed to the frame.
6. **Sound.** Paper Foley (rustles, slides, flaps), a small instrument (music box, celesta, plucked strings), room tone; export `__scene.events` to `sound-design-mix`.
7. Render via `deterministic-canvas-engine`; QA via `video-quality-review`.

## Style bible

**Paper.** Background paper `#EFE3CB`. Grain: one seeded 512 px tile (value 200-255 noise + 900 short curved fibres at 18% alpha), multiplied over the whole frame at 30-35% and never moving with the camera. Vignette to 35% warm black at the corners.

**Layers and torn edges.** Each landscape layer: a seeded ridge (two octaves of 1D noise plus +-1.6 px tear jitter every 7 px). Draw the paper core first, 4-6 px above the coloured layer, so a white torn edge shows; then the colour. Drop shadow per layer: blur 14 px, offset (4, 7) px, `rgba(10,8,20,0.38)`. Nearer layers get larger shadow offsets.

**Puppets.** Flat shapes, no outlines; a faint light edge stroke (`rgba(255,250,235,0.35)`, 1.6 px) suggests a cut edge. Joints are visible brass brads (`#B9A27A`, radius 3 px with a highlight). Limbs rotate only around their pivots; never stretch or squash a paper piece. Walk: thigh swing +-0.42 rad, knee bend up to 0.7 rad on the back swing, body bob 4 px, about 0.8 steps per second for a calm walk. Hanging props swing as pendulums with a phase lag of 0.8 rad.

**Palettes.**

| Theme | Sky | Far / mid / near / fg | Accent | Light |
|---|---|---|---|---|
| Dusk (default) | `#1E2747` -> `#6A5E86` | `#3A4570` / `#2C365A` / `#1F2742` / `#141A2E` | dress `#C8553D`, fox `#D9733B` | moon `#F4E2B0`, lantern `#FFC861` |
| Riso two-colour | paper `#F4EEDF` | blue `#2F5DA8` tints 35/60/85/100% | pink `#FF6F91` | overprint via multiply |
| Daylight | `#9CC7D9` -> `#E7EFE6` | `#9BB89A` / `#6F9A6B` / `#4E7A4E` / `#355C3A` | `#C8553D` | sun `#FFF4D6` |

Two-colour rule: every colour is a tint of ink A, ink B, or their overprint. No third hue.

**Camera.** Multiplane: a layer at depth z pans `pan * z` and scales `zoom^(0.35 + 0.65 z)`. Pans 150-300 px over 5-6 s with easeInOutCubic. Pushes up to 3x into a subject at the end of a scene to set up a match cut. Far layers blur 3-6 px in close shots (depth of field).

**Match cut.** Record the outgoing object's screen centre and radius; start the next scene with the incoming object at the same centre and radius, then ease (2.5 s) to its rest framing. Add a chime on the cut.

**Type.** Georgia / Palatino italic for titles, 84-96 px, ink `#1A1A24` on a torn paper banner that drops on two strings and settles with a damped swing (amplitude 0.12 rad, decay 2.2/s, 7 rad/s). Chapter labels 46 px italic in `#F7EFDD`. Captions, if needed, 40-46 px on the paper colour.

**Timing.** Scenes 4-6 s. Holds of 1 s after every reveal. Nothing moves faster than a hand could move paper.

## Variations

1. **Riso Print** - `?theme=riso`: two inks with multiply overprint, slight 2 px misregistration between ink layers, halftone dots on gradients.
2. **Silhouette Theatre** - black cut-outs only against a backlit `#F2C27B` -> `#C9573A` gradient; detail through negative space; for myths and fairy tales.
3. **Vintage Collage** - mustard `#CE9E54`, peach `#F8D5B5`, oxblood `#8C4845` with cut-out photo-like portraits (original or public-domain only) and hand-lettered names; for essays about people and feelings.
4. **Daylight Meadow** - `?theme=daylight`: bright greens, sun instead of moon; for nature and children's topics.
5. **Pop-up Book** - layers hinge up from a page fold (rotate around the bottom edge with perspective scaleY) at scene starts.

## Quality checklist

- [ ] Every layer shows a torn white edge and a soft shadow; layers separate by depth.
- [ ] Paper grain fixed to frame, not to layers; identical on re-seek.
- [ ] Puppet pieces only rotate at pivots; brads visible at main joints.
- [ ] At least one match cut lands on the same position and size (check the frames either side).
- [ ] Palette within the chosen theme (two-colour rule for riso).
- [ ] Titles inside safe areas in both aspects; banner never covers a face.
- [ ] Both aspects composed separately (characters re-placed, horizon re-set).

## Common mistakes

- Smooth vector look: no torn edges, no grain, no shadows. It must look like paper.
- Puppets that bend like rubber. Paper does not stretch.
- Too many layers moving at once with too much speed: motion sickness, not storybook.
- Text-heavy frames. Let pictures carry the story; titles only.
- Copying a known illustrator's or channel's characters. Design your own cast.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Layers look flat | Increase core lift to 6 px for near layers, raise shadow offset with depth. |
| Grain swims during pans | Draw grain last with an identity transform. |
| Match cut jumps | Compute the outgoing object's screen position from the same transform function used to draw it. |
| Puppet limbs detach | Rotate around the pivot: translate to pivot, rotate, then draw the piece from (0, 0). |
| Riso colours look muddy | Use fewer tints (3-4) and lighter paper; overprint only where shapes overlap. |

## Works with

- Receives from: `story-architecture`, `retention-scriptwriting`, `character-design-consistency`, `storyboard-shot-planning`.
- Hands to: `deterministic-canvas-engine`, `sound-design-mix`, `voiceover-direction` (warm storyteller read), `video-assembly-render`, `video-quality-review`.
- Siblings: `mythology-storybook-style`, `kurzgesagt-style`, `silent-slice-of-life-style`, `walk-cycle-character-motion`.

References: `references/puppet-rigging.md`, `references/paper-look.md`. Example: `examples/why-we-procrastinate.md`.
