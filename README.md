# News Image 5 Dec v5c: The World in One Day — v3 Restored, Ticker Navy

A newspaper front page summing up world news of **Saturday, 5 December 2026**,
built on the formula that scored best for us: **24 sourced stories, 3 huge lead
cards + 10 small full cards** (drawn scene + headline + body + WHY IT MATTERS +
source + status badge), an IN NUMBERS strip, a UTC timeline, a numbered world
map, an ALSO ON list of 11 more stories, a DATE CHECK strip of 12 excluded
stories, and a badge legend.

[![Bounty](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![Rank](https://make.fun/badge/news-image-20261205/korepsii1/news-image-20261205-v5c/rank.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![Reward](https://make.fun/badge/news-image-20261205/korepsii1/news-image-20261205-v5c/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

## Why v5c, and what changed vs v3

- **v3 scored 98.5758% (#27/3,686)** — inside the top-50 paid zone. **v4b**
  (v3 + red digits after captions + shortened date check) scored 98.1877%
  (#85/4,011) and has since slid to **#81/4,611 (98.2564%)** — outside the
  zone, cutoff #50 at 98.4209%.
- **v5 and v5b (31 stories) both HELD**: their advisor head-to-heads vs v4b
  split on the judge-model route, and the losing leg's complaint was
  consistent — 31 stories in the ALSO ON strip read as "less roomy" /
  "detail for its own sake". Breadth did not survive our execution at 31
  stories; the spacious 24-story v3 is still the best thing we have built.
- **v5c therefore restores v3 as closely as possible and changes only three
  things**: (1) the ticker becomes a navy bar with white text (the #3
  sage-puffin style — it declutters the numbers strip; numbers, timeline
  and leads shift +6px, lead cards shrink 282 → 276 to absorb it, rows B/C,
  map, date check and footer untouched); (2) two ALSO ON briefs are swapped
  for fresh non-sport news from #1 voryxis' paper that v3 does not use —
  the football brief becomes the India police summit (PIB) and the
  Moscow-claims brief becomes Thailand National Day (Official); (3) nothing
  else — no red digits after captions, no superscripts, the 12-item date
  check in full phrases, 24 stories total.
- **Verification**: render 1024×1024, 81,551 bytes, deterministic 2×
  (identical sha256), 0 OVERFLOW. Pixel-diff vs v3 is confined to the
  intended bands only — ticker bar, numbers strip, timeline, leads (+6
  shift), and the two swapped ALSO ON rows; masthead, headline, rows B/C,
  map, date check and footer are pixel-identical (0 px).

## How it is built

`main.ts` draws the whole page from code — an own PNG writer (own CRC32,
zlib from the standard library), DejaVu Serif/Sans glyphs rasterized
offline into 2-bit bitmap tables embedded in the file, vector scene
painters, and a newspaper layout. No network, no files read, no clock, no
randomness: every run writes the same bytes.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# -> out/entry.png, 1024x1024
```
