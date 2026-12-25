# Steam Game Database

JSON dump of the [Game Gauntlets](https://gamegauntlets.com) game catalog: prices, scores and metadata
merged from Steam, GOG, SteamSpy, GameFAQs, Metacritic, IGDB, HowLongToBeat, Wikidata and GameRankings.

Updated nightly at 23:48 UTC.

_Generated 2026-12-25T23:52:13.994Z._

## Download

| File | Rows | Size |
|---|---|---|
| [`steamdb.json`](https://github.com/leinstay/steamdb/releases/latest/download/steamdb.json) | 210,958 | 566.6 MB |
| [`steamdb.min.json`](https://github.com/leinstay/steamdb/releases/latest/download/steamdb.min.json) | 210,958 | 384.5 MB |
| [`steamdb.min.json.gz`](https://github.com/leinstay/steamdb/releases/latest/download/steamdb.min.json.gz) | 210,958 | 58.7 MB |

Previous dump: see the [releases page](https://github.com/leinstay/steamdb/releases).

## Schema

"Coverage" is the share of exported games that currently have a value for that key. Any key may be
`null` when the value is unknown.

| Key | Type | Source | Coverage | Description |
|---|---|---|---|---|
| `id` | integer | gamegauntlets | 100.0% (210,958) | catalog id, stable across updates |
| `kind` | string | gamegauntlets | 100.0% (210,958) | 'steam' or 'gog_exclusive' |
| `name` | string | gamegauntlets | 100.0% (210,958) | game title |
| `image` | string | gamegauntlets | 100.0% (210,867) | header image URL |
| `description` | string | gamegauntlets | 99.9% (210,730) | English store description (raw HTML) |
| `steam_appid` | integer | steam | 98.8% (208,413) | Steam appid |
| `steam_url` | string | steam | 98.8% (208,413) | Steam store page URL |
| `gog_id` | integer | gog | 3.5% (7,303) | GOG catalog id |
| `gog_url` | string | gog | 3.9% (8,315) | GOG store page URL |
| `release_date` | date (`YYYY-MM-DD`) | gamegauntlets | 71.0% (149,725) | cross-source consensus release date |
| `release_precision` | string | gamegauntlets | 71.0% (149,725) | day/month/quarter/year/unknown |
| `early_access_date` | date (`YYYY-MM-DD`) | steam | 6.3% (13,387) | date the game entered Early Access, if it did |
| `store_release_date` | date (`YYYY-MM-DD`) | gamegauntlets | 68.9% (145,256) | store listing date (may be a re-listing, not the true release date) |
| `price_usd` | integer | gamegauntlets | 60.4% (127,513) | USD list price, cents |
| `price_final_usd` | integer | gamegauntlets | 60.4% (127,513) | USD price after discount, cents |
| `discount_percent` | integer | gamegauntlets | 59.5% (125,563) | discount percent, 0..100 |
| `platforms` | array of strings | gamegauntlets | 100.0% (210,942) | WIN/MAC/LNX |
| `developers` | array of strings | gamegauntlets | 99.9% (210,847) | developer names |
| `publishers` | array of strings | gamegauntlets | 99.8% (210,604) | publisher names |
| `languages` | array of strings | gamegauntlets | 99.9% (210,699) | interface language names |
| `voiceovers` | array of strings | gamegauntlets | 43.3% (91,310) | voiceover language names |
| `categories` | array of strings | gamegauntlets | 100.0% (210,886) | store category tags |
| `genres` | array of strings | gamegauntlets | 100.0% (210,868) | genre tags |
| `tags` | array of strings | gamegauntlets | 33.5% (70,575) | community tags |
| `achievements` | integer | steam | 39.6% (83,506) | achievement count |
| `steam_reviews_percent` | integer | steam | 59.2% (124,895) | all-time positive review share, 0..100 |
| `steam_reviews_count` | integer | steam | 60.0% (126,488) | all-time review count |
| `steam_reviews_label` | string | steam | 38.9% (82,046) | Steam's own label ("Very Positive", ...), null under 10 votes |
| `steam_recent_percent` | integer | steam | 55.3% (116,736) | last ~30 days positive review share, 0..100 |
| `steam_recent_count` | integer | steam | 55.3% (116,736) | last ~30 days review count |
| `steam_recent_label` | string | steam | 5.5% (11,550) | recent-reviews label, null under 10 votes |
| `steamspy_owners` | integer | steamspy | 45.5% (96,005) | owners estimate, lower bound |
| `average_playtime_hours` | number | gamegauntlets | 34.6% (72,955) | resolved average playtime, decimal hours |
| `average_playtime_source` | string | gamegauntlets | 34.6% (72,955) | which source produced average_playtime_hours |
| `hltb_url` | string | hltb | 25.3% (53,404) | HowLongToBeat page URL |
| `hltb_main_hours` | number | hltb | 14.7% (30,936) | main story hours, decimal |
| `hltb_complete_hours` | number | hltb | 100.0% (210,958) | completionist hours, decimal |
| `gamefaqs_url` | string | gamefaqs | 45.3% (95,488) | GameFAQs product page URL |
| `gamefaqs_difficulty` | string | gamefaqs | 13.2% (27,775) | GameFAQs difficulty label |
| `gamefaqs_rating` | number | gamefaqs | 14.2% (30,018) | GameFAQs rating, 0..5 |
| `metacritic_url` | string | metacritic | 85.2% (179,676) | Metacritic page URL |
| `metacritic_score` | integer | metacritic | 4.4% (9,197) | critic score, 0..100 |
| `metacritic_reviews` | integer | metacritic | 4.0% (8,536) | critic review count |
| `metacritic_user_score` | integer | metacritic | 6.0% (12,683) | user score, 0..100 |
| `igdb_url` | string | igdb | 56.3% (118,679) | IGDB page URL |
| `igdb_score` | integer | igdb | 3.7% (7,803) | IGDB critic score, 0..100 |
| `igdb_user_score` | integer | igdb | 8.9% (18,815) | IGDB user score, 0..100 |
| `gamerankings_score` | integer | gamerankings | 3.1% (6,482) | critic score, 0..100 |
| `gg_score` | integer | gamegauntlets | 100.0% (210,958) | Game Gauntlets' own composite score |
| `gg_points` | integer | gamegauntlets | 100.0% (210,958) | Game Gauntlets priority score (wheel weighting) |
| `updated_at` | datetime (ISO 8601) | gamegauntlets | 100.0% (210,958) | last time this row changed |

## Example

```json
{
  "id": 1,
  "kind": "steam",
  "name": "Counter-Strike",
  "image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/10/header.jpg?t=1745368572",
  "description": "Play the world's number 1 online action game. Engage in an incredibly realistic brand of terrorist warfare in this wildly popular team-based game. Ally with teammates to complete strategic missions. Take out enemy sites. Rescue hostages. Your role affects your team's success. Your team's success affects your role.",
  "steam_appid": 10,
  "steam_url": "https://store.steampowered.com/app/10",
  "gog_id": null,
  "gog_url": null,
  "release_date": "2000-11-01",
  "release_precision": "day",
  "early_access_date": null,
  "store_release_date": "2000-11-01",
  "price_usd": 999,
  "price_final_usd": 199,
  "discount_percent": 80,
  "platforms": [
    "WIN",
    "MAC",
    "LNX"
  ],
  "developers": [
    "Valve",
    "Valve Corporation"
  ],
  "publishers": [
    "Valve",
    "Valve Corporation",
    "Nexon",
    "Sierra Entertainment"
  ],
  "languages": [
    "English",
    "French",
    "German",
    "Italian",
    "Spanish - Spain",
    "Simplified Chinese",
    "Traditional Chinese",
    "Korean"
  ],
  "voiceovers": [
    "English",
    "French",
    "German",
    "Italian",
    "Spanish - Spain",
    "Simplified Chinese",
    "Traditional Chinese",
    "Korean"
  ],
  "categories": [
    "Multi-player",
    "PvP",
    "Online PvP",
    "Shared/Split Screen PvP",
    "Valve Anti-Cheat enabled",
    "Color Alternatives",
    "Custom Volume Controls",
    "Keyboard Only Option",
    "Stereo Sound",
    "Family Sharing"
  ],
  "genres": [
    "Action",
    "Shooter"
  ],
  "tags": [
    "Action",
    "FPS",
    "Multiplayer",
    "Shooter",
    "Classic",
    "Team-Based",
    "First-Person",
    "Competitive",
    "Tactical",
    "1990's",
    "e-sports",
    "PvP",
    "Old School",
    "Military",
    "Strategy",
    "Survival",
    "Score Attack",
    "1980s",
    "Assassin",
    "Nostalgia"
  ],
  "achievements": null,
  "steam_reviews_percent": 97,
  "steam_reviews_count": 171610,
  "steam_reviews_label": "Overwhelmingly Positive",
  "steam_recent_percent": 95,
  "steam_recent_count": 998,
  "steam_recent_label": "Overwhelmingly Positive",
  "steamspy_owners": 15000000,
  "average_playtime_hours": 3.5,
  "average_playtime_source": "steamspy",
  "hltb_url": "https://howlongtobeat.com/game/1953",
  "hltb_main_hours": 25.4,
  "hltb_complete_hours": 880,
  "gamefaqs_url": "https://gamefaqs.gamespot.com/-/429818-",
  "gamefaqs_difficulty": "Just Right-Tough",
  "gamefaqs_rating": 3.9,
  "metacritic_url": "https://www.metacritic.com/game/counter-strike/",
  "metacritic_score": 88,
  "metacritic_reviews": 11,
  "metacritic_user_score": 79,
  "igdb_url": "https://www.igdb.com/games/counter-strike",
  "igdb_score": 70,
  "igdb_user_score": 83,
  "gamerankings_score": 89,
  "gg_score": 81,
  "gg_points": 223,
  "updated_at": "2026-12-25T03:00:06Z"
}
```

## License and credits

GNU General Public License v3.0, see [LICENSE](LICENSE). Game names, images, descriptions and prices belong to their respective publishers, platforms and third-party sources.
