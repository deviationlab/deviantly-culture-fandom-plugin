# Deviantly – Culture & Fandom for Claude

**See what people are watching, playing, listening to, and obsessing over right now.**

Deviantly Culture & Fandom brings live anime trends (AniList), movies and TV (TMDB), most-played Steam games, global and country music charts (Apple Music & Deezer), Wikipedia daily tops, and fandom heat across short-form video into Claude.

[Website](https://deviantly.ai) · [Open the app](https://app.deviantly.ai) · [Plans](https://deviantly.ai/pricing) · [Docs](https://mcp.deviantly.ai/docs) · [Support](https://deviantly.ai/claude/support) · [Privacy](https://deviantly.ai/privacy)

## What you can do

| Skill | Use it to | Try asking |
| --- | --- | --- |
| `what-to-watch` | Discover trending anime on AniList (plus movies and TV when available) | *"What anime are trending right now and worth watching?"* |
| `what-to-play` | Track top most-played Steam games and week-over-week rank movers | *"What are the most-played Steam games and biggest rank risers this week?"* |
| `music-chart` | Check country Apple Music charts or global Deezer rising tracks | *"Show today's top rising songs on the Vietnam music chart."* |
| `fandom-check` | Measure a fandom's heat via daily Wikipedia pageviews and related short-form videos | *"Check how hot the 'Solo Leveling' fandom is over the last 30 days."* |

### Example prompts

- Give me a quick pop culture snapshot across anime, Steam games, music, and Wikipedia today.
- What anime are trending right now and why are fans talking about them?
- Show the top most-played Steam games and biggest rank climbers this week.
- Check today's Apple Music chart in Vietnam (or global Deezer chart).
- Measure fandom heat for "Solo Leveling" over the last 30 days with Wikipedia views and community videos.

## Who it is for

Anime, movie, gaming, and music fans, pop-culture writers, community managers, creators, and entertainment researchers.

## How to use

1. Enable **Deviantly – Culture & Fandom** in Claude's Plugins or Connectors view (or install in Claude Code with `/plugin install deviantly-culture-fandom --marketplace deviationlab/deviantly-culture-fandom-plugin`) and sign in with your Deviantly account via OAuth.
2. Free accounts include 5 data lookups per day, resetting at 00:00 UTC; see [Plans](https://deviantly.ai/pricing) for higher limits.
3. Ask about anime, games, music charts, Wikipedia spikes, or any fandom in plain language.

## Good to know

- Pass ISO-2 country codes (such as `US` or `VN`) for Apple Music country charts, and full English country names (such as `United States` or `Vietnam`) for short-form video filters.
- AniList anime data is always available; movie and TV listings are included when enabled on the hosted server.
- Many trending entertainment titles are trademarked or copyrighted properties—verify licensing before commercial use.

## Data and privacy

- **Zero local code execution**: This plugin contains only Markdown skills and JSON configuration—no binaries, scripts, or hardcoded API keys.
- **Hosted service**: The plugin connects to `https://mcp.deviantly.ai/mcp/culture-fandom` via OAuth. It reads public entertainment, chart, Wikipedia, and short-form video data available to your Deviantly account and sends your queries to that service.
- **Read-only research**: All research tools are read-only; the only write action is an optional user-initiated feedback report. The plugin stores nothing locally and does not access your local files, email, or other accounts.
- [Privacy Policy](https://deviantly.ai/privacy) · [Support](https://deviantly.ai/claude/support)

## License

MIT License — see [LICENSE](LICENSE).
