# Parity with Jump Reset Indicator

Upstream: [sootysplash/jump-reset](https://github.com/sootysplash/jump-reset), branch `main`, commit
`5d535ff2d1ca9d18dbc5dc3e01ae6b09bf17e7f0`, Apache-2.0.

## Features and options

| Upstream | Here |
|---|---|
| `No Jump`, `Perfect!`, `Late: N Tick`, `Early: N Tick`; the result stays 2.5 s | same words and time |
| Perfect is the first player tick after the damage packet | the client tick that sees both |
| Early and late window (`ticks`) | same window |
| Enabled, background, scale, text and background colour | settings screen |

## Differences

| Upstream | Here | Why |
|---|---|---|
| Hooks `jumpFromGround` and `handleDamageEvent` | A jump is leaving the ground upwards with the jump key down; damage comes from the client's damage events | No Java hooks |
| Position in GUI pixels, default 300, 200 | Percent of the screen | Stays in place on every size |
| Drag editor | X, Y and scale are typed | No screen code |

A step up or a knockback in the very tick you press jump on the ground counts as a jump.

## Better than the original

| What | Proof |
|---|---|
| Late ticks are right. Upstream prints `jumpAge - hurtAge + 1` where perfect is `jumpAge == hurtAge + 1`, so one tick late reads 3 | test "a jump in the tick of the hit is perfect..." |
| Place relative to the screen | test "the box stands relative to the screen..." |
