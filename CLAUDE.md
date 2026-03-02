# type-scale — Typescale.com alternative  

Build a visual typography scale generator. Pure HTML/CSS/JS, single index.html.

## What Typescale.com does
- Choose a base font size (default 16px)
- Choose a scale ratio (Major Third 1.25, Perfect Fourth 1.333, Golden Ratio 1.618, etc.)
- Shows all sizes in the scale (xs, sm, base, md, lg, xl, 2xl, 3xl, 4xl, 5xl)
- Live preview: shows "The quick brown fox" at each size
- Choose Google Font (live preview updates)
- Export as: CSS custom properties, Tailwind config, SCSS variables

## Design
- Clean minimal UI
- Left panel: controls (base size, ratio selector, font picker)
- Main area: visual preview of all scale steps
- Each step shows: label (h1, h2, etc.), px size, rem size, and sample text
- Export panel with generated CSS/SCSS/Tailwind

## Scale ratios to include
Minor Second 1.067, Major Second 1.125, Minor Third 1.2, Major Third 1.25, Perfect Fourth 1.333, Augmented Fourth 1.414, Perfect Fifth 1.5, Golden Ratio 1.618

## Stack
Pure HTML/CSS/JS, load Google Fonts via API

## Quality
The preview must look beautiful and update in real-time as settings change
