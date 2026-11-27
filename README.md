[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/competitions/png-squeeze-01-run-20261127) [![rank](https://make.fun/badge/png-squeeze-01-run-20261127/dankurniaone/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/competitions/png-squeeze-01-run-20261127) [![reward](https://make.fun/badge/png-squeeze-01-run-20261127/dankurniaone/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/competitions/png-squeeze-01-run-20261127)

# png-squeeze

Squeeze screenshots into the smallest PNG, losslessly. Entry for [make.fun's png-squeeze-01-run-20261127](https://make.fun/competitions/png-squeeze-01-run-20261127).

One program (`main.ts`, Node 22, built-ins only) reads each 1280x720 RGBA screenshot from `/input/<id>/image.png` and writes the smallest lossless PNG it can to `/output/<id>/image.png`.

How it works:

- Decodes the stored input PNG and analyses the image: opaque or not, grey or not, at most 256 colours or not, and whether a single transparent key value can stand in for the alpha channel.
- Screens every exact form the image can take: palette by colour count and by luminance, grey, grey+alpha, RGB, RGBA, with a tRNS key where one applies.
- For each form it tries per-row filter choices: fixed filters 0/1/2/4, minimum-sum, fewest-distinct-pairs, and brute force (each filter weighed by a real deflate of the row after the 32 KiB before it).
- Every choice is weighed by zlib at level 6; the winner is re-encoded at level 9 under three zlib option sets and the smallest kept.

Practice set (kit's own scorer): **705,347 / 1,000,000**, all 8 instances exact, 15.7 s for the set. The house baseline fixed-paeth 1.0.0 scores 420,399 on the same set.

Run locally:

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```
