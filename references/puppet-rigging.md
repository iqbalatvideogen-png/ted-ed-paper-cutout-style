# Puppet rigging for cut paper (Canvas2D)

## Structure

A puppet is a function `puppet(pose)` drawn in local units with the feet at (0, 0), y up negative. The caller translates to the ground point and scales. Pose is a small object of numbers derived from `t` only:

```js
girl({ ph: t * 5.2, walk: 1, lift: 0 })   // ph = walk phase (rad), walk = 0..1 amount, lift = arm raise
```

## Draw order (back to front)

back leg -> back arm -> body -> front leg -> head -> front arm -> held prop. Brads are drawn last on top of the joint they pin.

## Hinge pattern

```js
ctx.save();
ctx.translate(shoulderX, shoulderY);  // pivot
ctx.rotate(upperAngle);
drawUpperArm();                         // drawn from (0,0) outward
brad(0, 0);
ctx.translate(upperLen, 0);            // elbow pivot
ctx.rotate(foreAngle);
drawForearm();
ctx.restore();
```

## Motion recipes

| Action | Formula |
|---|---|
| Calm walk | thigh = 0.42 sin(ph) * walk; knee = max(0, -sin(ph)) * 0.7 * walk; bob = -abs(sin ph) * 4 |
| Trot (animal) | legs in diagonal pairs, phase offset pi; bob 3 px |
| Pendulum prop | angle = A sin(ph + 0.8) + small slow sway; A = 0.22 when walking, 0.05 at rest |
| Head tilt (curiosity) | 0 -> 0.35 rad over 0.4 s with smoothstep, hold 1 s |
| Breathing idle | body scaleY 1 + 0.01 sin(1.6 t) is NOT allowed (paper does not stretch); use a 1 px vertical bob instead |
| Tail | rotate around rump: base -0.5 rad + 0.18 sin(0.8 ph + 1) |

## Expressions

Keep faces minimal: one dot eye, one cheek blush circle, optional brow piece. Change expression by swapping pieces on a cut, not by morphing.

## Consistency

Store piece sizes and colours in one object per character so every scene draws the same puppet. Recurring characters: hand the sheet to `character-design-consistency`.
