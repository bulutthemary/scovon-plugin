# Scovon App Research

Ask Claude about any public app or game and get an answer from current App Store and Google Play data, in 30 countries.

## What you can ask

- "What do players complain about in Clash Royale's Google Play reviews in the US?"
- "Where does Headspace rank in the US App Store for meditation, sleep sounds and mindfulness?"
- "Compare Duolingo with Babbel and Busuu on Google Play."
- "Is a fridge recipe app worth building?"

## What is inside

| Skill | Use it to |
|---|---|
| App review analysis | Find complaints, praise, feature requests, reasons for leaving and the effect of an update |
| ASO audit | Check a store page and an app's keyword ranks |
| Competitor analysis | Compare an app with up to five rivals |
| App idea check | Test an idea and a name against existing apps |

The plugin also connects the Scovon MCP server at `https://scovon.com/mcp`, which provides 20 read-only tools. The plugin runs no code on your computer.

## Set up

1. Add the plugin.
2. Connect Scovon under **Connectors** and sign in. In Claude Code, run `/mcp` and choose Scovon.
3. Ask a question about an app.

You need a Scovon account. A new account can start a 7-day trial with 30 credits and no card. Most reports use 1 to 6 credits. An idea check uses 10, and a publisher portfolio uses 25 and needs a Pro or Studio plan. A Steam report uses 1 credit for the last 100 reviews or 3 for the last 500. Cached and empty results are free.

## What the reports do not show

Scovon does not estimate downloads, revenue or search volume. Reports state the country, sample size and date, and mark missing data as unknown. Steam review reports are for personal use. Scovon is independent of Apple, Google and Valve.

## Data

- **Sent to Scovon:** the app names, store IDs, keywords, country and report language needed for each lookup. The skills do not send your conversation or files.
- **Passed on by Scovon:** the same public search details go to a mobile store data provider, or to Steam for Steam reports.
- **Kept by Scovon:** store results are cached for up to six hours, review summaries for one hour and publisher lists for 24 hours. Public rank, rating, version and price measurements are kept for 365 days. Call metadata is kept for 90 days.

See the [privacy policy](https://scovon.com/privacy/) and [terms](https://scovon.com/terms/). You can disconnect Claude at any time in your [Scovon account](https://scovon.com/account).

## Support

[scovon.com/contact](https://scovon.com/contact/) or info@scovon.com

## License

The files in this repository are available under the [MIT License](LICENSE). The Scovon service has its own [terms](https://scovon.com/terms/).
