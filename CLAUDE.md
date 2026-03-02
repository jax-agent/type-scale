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

## UPGRADE: Add Supabase Auth + Data Persistence

## Supabase Config (embed in each tool)
- URL: https://grxvqkaokerjrsklqubr.supabase.co
- Anon Key: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImdyeHZxa2Fva2VyanJza2xxdWJyIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzI0Mzg4OTAsImV4cCI6MjA4ODAxNDg5MH0.UYg_98cYSfxV9egaoDyuM1LIntTn_qzEvBm5xUUVw6A
- SDK: Load from CDN: https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/dist/umd/supabase.min.js

## Auth Features Required
- Sign up with email + password (auto-confirmed, no email verification)
- Sign in with email + password
- Sign out
- Show user email in top bar when logged in
- Show Sign In / Sign Up buttons when logged out
- Auth modal/form: inline in a modal, not a separate page

## Data Features Per Tool

### code-screenshot (table: snippets)
- Save snippet: title, code, language, theme, background, font_size
- My Snippets page: list user's saved snippets, click to load
- Share: public snippets get a shareable URL (/?id=uuid)
- Browse: gallery of recent public snippets

### color-palettes (table: palettes) 
- Save palette: name, colors (JSON array of hex strings)
- My Palettes: list user's saved palettes, click to load
- Community: browse recent public palettes, click to fork
- Share: /?id=uuid loads a specific palette

### writing-grader (table: documents)
- Save document: title, content, grade_level, word_count
- My Documents: list saved docs, click to load
- Auto-save after 3 seconds of no typing

### type-scale (table: scales)
- Save scale: name, base_size, ratio, font_family
- My Scales: list saved scales
- Share: /?id=uuid loads a specific scale
- Browse: recent public scales

## Implementation Notes
- Add supabase-js CDN script tag
- Initialize: const supabase = window.supabase.createClient(URL, ANON_KEY)
- Auth UI: modal with email/password sign up + sign in tabs
- Top bar: show user email when logged in, "Sign In" button when not
- All save operations require auth (check supabase.auth.getUser())
- Load from URL: check ?id= param on page load → fetch from Supabase
- Keep ALL existing functionality — just ADD auth + save/load on top
- Dark theme, red accent (#ff2d2d) for all UI elements
