# DSA Sorting Algorithms Visualizer

Interactive, single-file visualizer for the five core sorting algorithms — built for a deep-dive through Striver's A2Z DSA sheet.

**Live:** https://dsa-sort-visualizer-flame.vercel.app

## What it shows

Animated bars with color-coded states (comparing · swap/write · pivot · sorted), live comparison & swap counters, an algorithm picker, speed/size sliders, and a pseudocode + complexity panel.

- **Bubble** — adjacent swaps, early-exit flag, best `O(n)` / worst `O(n²)`, stable
- **Selection** — pick-min-and-swap, always `O(n²)`, not stable
- **Insertion** — insert into sorted prefix, best `O(n)` on nearly-sorted, stable
- **Merge** — divide & conquer, `O(n log n)` guaranteed, `O(n)` space, stable
- **Quick** — partition around a pivot, avg `O(n log n)` / worst `O(n²)`, in-place, not stable

## How it works

Each algorithm runs on a copy first and records a list of operations (`compare` / `swap` / `overwrite` / `pivot` / `sorted`); a single player then replays those operations with a delay. This decouples algorithm logic from rendering, so one player animates all five sorts.

Pure HTML/CSS/JS, no build step — open `index.html` or embed the repo in StackBlitz/CodeSandbox.
