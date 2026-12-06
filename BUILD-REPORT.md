# BUILD REPORT — news-image clone, Sunday 6 December 2026

Built 2026-12-06 ~09:05–09:25 JST by a fresh builder (house Dec-6
SOURCES.md had not appeared; all research done fresh against wires).

## Entry

- `main.py` (Python 3.13 stdlib only): draws one 1024×1024 PNG to
  $MAKEFUN_OUTPUT_DIR/entry.png (falls back to /output/entry.png).
  19 stories (1 lead + 2 heroes + 8 cards + 8 briefs), pin map,
  DATE CHECK strip, footer. Single-lead hierarchy per this bounty's
  judging order.
- Text: grayscale FreeType atlas from the start (bake_atlas.py, PIL
  tooling; 14 font keys, 1400 glyphs), alpha-blended in main.py.
  No hand-rolled rasterizer, no 1-bit glyph dict.
- entry.png: **123,672 bytes**, sha256
  `ff7703d110b0179c68240f2292f20da607127c8d33e7105f7105df491750f537`.

## Verification

- Determinism: two server-form runs (`python3 -P -s`, neutral cwd,
  fresh output dirs) byte-identical.
- FIT-CHECK: 0 issues (4 initial overflows fixed by shortening the
  derby hero body and the Bondi / golf / ski card bodies — no text
  shrunk, no boxes resized).
- Metrics: colourful@300 25.13% (band 12–28%), dark@full 27.94%.
- QA: viewed full-size + 300px. Date, numbers and hero headlines
  legible at 300px; all small text complete and smooth.

## Defects caught in QA and fixed

1. BTC chart arrowhead was drawn with raw page coordinates instead of
   scene-relative ones — a stray red triangle appeared in the numbers
   band. Fixed to scene-relative coordinates.
2. The derby scene's number badge overlapped the "SPURS" label,
   clipping its S. Moved the label right, clear of the badge.

## Honest limits

- Built at ~00:20 UTC, so most Dec-6 events are previews (F1 race
  13:00 UTC, derby 16:30 UTC) — the page says so (kick-off times,
  "today" framing); no result is invented. The one hard Dec-6-UTC
  fact is the lead: Bitcoin $43,317 at 00:04 UTC (Finnhub).
- Rome scene reads as concentric rings; acceptable stylisation under
  the time budget.
- `out/entry.png` in this directory is a local QA copy only; the
  entry program writes entry.png itself when run.
