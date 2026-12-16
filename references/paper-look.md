# The paper look

## Grain tile
- 512x512 seeded noise, values 200-255, slightly warm (G x0.98, B x0.94).
- 900 short fibres: quadratic curves 4-18 px, `rgba(120,100,70,0.18)`.
- Multiply over the finished frame at 30-35% opacity with an identity transform.

## Torn edges
- Ridge sample every 7 px; jitter y by +-1.6 px with a seeded PRNG (stable per layer).
- Paper core drawn 4-6 px above the colour; for circles, a 4% larger torn circle behind the coloured one.
- Do not jitter per frame. Torn edges are cut once.

## Shadows between layers
- shadowBlur 14 px x depth factor, offsets (4, 7) px x depth factor, colour `rgba(10,8,20,0.38)`.
- Puppets: 0.6 x the layer shadow, so they sit just above their layer.

## Light
- Glows (moon, lantern) are radial gradients with additive blending ("lighter"); in riso theme use multiply so glows become ink tints.
- A desk-lamp vignette (radial, 35% warm black) holds the eye in the centre.

## Two-colour ink (riso) rules
- Pick two inks (e.g. blue `#2F5DA8`, fluorescent pink `#FF6F91`) and a paper.
- Tints at 20/35/60/85/100% only. Overlaps multiply to make the third colour.
- Optional misregistration: offset the pink layer by (2, -1) px for the whole film.
- Halftone gradients: dots on a 6 px grid, radius from tone.

## Depth of field
- Close shots: `ctx.filter = blur(n px)` on far layers, n = 6 x (1 - z). Never blur the plane the subject stands on.
