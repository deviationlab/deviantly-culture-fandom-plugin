---
name: what-to-watch
description: Recommend trending anime (AniList) and optionally movies/TV (TMDB) with buzz context.
---

# What to Watch

1. Use `get_what_to_watch` for trending anime (AniList) and movies/TV (when TMDB is configured).
2. Include trending movies/TV if TMDB data is available; otherwise clearly note only anime is included.
3. Present ranked picks with score, format, episodes, and link.

- Call `get_culture_snapshot` when you also want Steam, music charts, and `get_wikipedia_top` in one call.
