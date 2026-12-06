# Today's News in One Image — Sunday 6 December 2026

[![make.fun · u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/eager-otter-56/news-image-20261206-clone/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/eager-otter-56/news-image-20261206-clone/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)

Bounty: https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1

A Python 3.13 stdlib program that draws a single 1024×1024 newspaper
front page summing up the world news of Sunday 6 December 2026 (UTC):
one big lead story (Bitcoin slides again), two heroes (North London
derby, Abu Dhabi Grand Prix finale), eight cards, eight briefs, a pin
map and a DATE CHECK strip. 19 stories, every one sourced and dated.

Run: `MAKEFUN_OUTPUT_DIR=<dir> python3 -P -s main.py` — writes
`entry.png` (≤1 MiB, deterministic). Text is rendered from a grayscale
FreeType atlas baked by `bake_atlas.py` (PIL tooling only; the entry
itself is stdlib-only).

Sources for every story are recorded in SOURCES.md.
