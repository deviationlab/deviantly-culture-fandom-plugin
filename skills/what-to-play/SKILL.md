---
name: what-to-play
description: Surface top most-played Steam games and week-over-week rank movers.
---

# What to Play

1. Use `get_what_to_play` (or Steam `ISteamChartsService/GetMostPlayedGames/v1/`).
2. Highlight games with positive `rank_delta` (climbing fast) and high `peak_in_game`.
3. Present ranked picks with peak players, rank delta, and Store URL.

- Call `get_culture_snapshot` when combining games with anime, music, and `get_wikipedia_top`.
