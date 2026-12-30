---
name: fandom-check
description: Measure how hot an IP, show, game, or artist is using Wikipedia pageviews and related viral videos.
---

# Fandom Check

1. Use `check_fandom` (combining daily Wikipedia pageviews with related short-form videos).
2. Compare recent daily pageviews trend alongside related video volume and top clips.
3. Deliver a concise heat check with links.

- For a single round-trip overview (anime + Steam + music + Wikipedia top), call `get_culture_snapshot` or `get_wikipedia_top`.
- Always pass full country names (e.g. `United States`, `Vietnam`, `United Kingdom`) for `check_fandom`.
