# When does California turn green?

**Live site:** https://bvanli.github.io/california-greenup-prototype/

An interactive data story built on 26 years (2000–2025) of NASA MODIS satellite vegetation data. Most people assume plants are greenest in spring, but in California that only holds for part of the state: the coastal hills peak in March, while the Sierra Nevada doesn't green up until July, after the snow melts.

The page opens with a short scrolling story, then hands over a full explorer where you can pick a region, click any spot or draw your own area, and play through every year.

Winner of a Best Project Award in DSC 106 (Data Visualization), UC San Diego, Fall 2026.

## How it works

**Data pipeline (Python, NumPy)**

1. `scripts/fetch_tiles.py` downloads MODIS NDVI tiles for California from NASA GIBS (Terra and Aqua satellites, one image about every 8 days).
2. `scripts/ndvi.py` decodes the color-coded tiles back into NDVI values using NASA's published color key, then stitches, crops and masks them to California.
3. `scripts/build_cube.py` stacks the frames into one time × latitude × longitude cube.
4. `scripts/climatology.py` computes each spot's "usual" greenness: the median across 2001–2025 for each 16-day window of the year.
5. `scripts/export_site.py` merges both satellites onto a 2 km grid (about 1,100 frames × 135,000 cells) and compresses it into small files the browser can stream.

An automated check flags broken satellite composites. It caught two, which are left out and blended across on the map.

**Front end (JavaScript, D3.js)**

A scroll-driven story with linked maps and seasonal charts, followed by an explorer with a timeline, playback, region tiles and a lasso tool for drawing custom areas.

## Run locally

It's a static site. From the repo root:

```
python -m http.server
```

Then open http://localhost:8000.

## Data

NASA MODIS vegetation index (NDVI) via NASA GIBS; state boundary from US Census (via us-atlas). Values are decoded from color-coded tiles, so they are approximate. See "About this data" on the site for details.

## Team

Alpaslan Ozbas, Bora Vanli and Nuraiym Mirbekova. Forked from [aozbas/california-greenup-prototype](https://github.com/aozbas/california-greenup-prototype).
