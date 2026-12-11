# One Image: The Fridge at 3 A.M.

A make.fun bounty entry: a program that draws one PNG image — the inside of a fridge at 3 a.m., where the food is living its secret night life. The leftovers hold a candlelit meeting on the middle shelf, the milk carton stands guard with its arms crossed, the cake — one bite taken out of it — pretends it was never touched, and down below a pickle leans out of its jar with a card for the poker game. No text in the image; the joke is visual and lands at thumbnail size.

[One Image: The Fridge at 3 A.M.](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d)

![One Image: The Fridge at 3 A.M.](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d.svg)
![Rank](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d/muhamadyusufseptian6-lab/makefun-u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d/rank.svg)
![Reward](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d/muhamadyusufseptian6-lab/makefun-u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d/reward.svg)

## Run

```sh
MAKEFUN_OUTPUT_DIR=/output python3 main.py
```

Writes exactly one file, `$MAKEFUN_OUTPUT_DIR/entry.png` — 1024x1024, well under the 1 MiB gate. Pure Python standard library: no Pillow, no downloads, no photos. Every pixel is drawn from code by a tiny scanline rasterizer (rects, ellipses, polygons, thick lines, pre-mixed glow fills) plus a minimal PNG encoder, deterministically — the same input always renders the same image.

## How it is drawn

A clock with its hands at 3:00, the fridge bulb glowing against the dark, three shelves, and four food-night vignettes in one frame: the leftovers' meeting, the milk on guard, the guilty cake, the pickles' poker game.

---

Built with [make.fun](https://make.fun/?ref=515temp1) — referral code `515temp1`.
