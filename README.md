# Jump Reset Indicator (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Jump Reset Indicator in the game](./docs/cover.webp)

![before](./docs/before.webp)
<!-- /pictures -->

After a hit it says whether your jump was `Perfect!`, `Late: N Tick` or `Early: N Tick`. For Minecraft
`26.4.1` with [Marrow](https://marrowmc.com), written in Blood. Client only: it works on any server.

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [sootysplash/jump-reset](https://github.com/sootysplash/jump-reset) (branch `main`, commit
> `5d535ff2d1ca9d18dbc5dc3e01ae6b09bf17e7f0`, Apache-2.0). It is not made by, endorsed by, or affiliated with the upstream
> author or Mojang Studios. It was written new in Blood after the behaviour of the upstream mod.

## Settings

| Option | Default |
|---|---|
| Enabled | on |
| Background box | off |
| Maximum early or late ticks (1 to 100) | 10 |
| X and Y, percent of the screen | 50, 60 |
| Scale (0.2 to 5) | 1 |
| Text colour, `#AARRGGBB` | `#FFFFFFFF` |
| Background colour, `#AARRGGBB` | `#32000000` |

## Better than the original

- **Late jumps are counted right.** The original says `Late: 3 Tick` for a jump one tick late.
- **The box keeps its place on every window size and GUI scale**, instead of standing at pixel 300, 200.

[`PARITY.md`](./PARITY.md) has the full comparison.

## Install

In the Marrow launcher, or `marrow add jumpresetindicator`.

## Status

Its in-game test, [`tests/e2e/jumpresetindicator.json`](./tests/e2e/jumpresetindicator.json), passes in the real Minecraft 26.4.1.

Tested with the Marrow test host and a short fuzz run.

```
marrow test .
```

## License

- Port code: MIT ([`LICENSE`](./LICENSE)).
- The original mod: Apache-2.0 ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM),
  [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
