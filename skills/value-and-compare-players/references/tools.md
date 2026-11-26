# Golviva MCP tools — reference

Generated from the server's own tool registrations (server v2.3.0). Endpoint:
`https://api.golviva.com/mcp` (Streamable HTTP, OAuth sign-in).

Every tool is read-only: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`.
`openWorldHint: true` marks the tools that read live match data from API-Football at call time;
the rest read Golviva's own database. Every result has a one-line text summary, the same data as
`structuredContent`, and an interactive card in clients that support MCP Apps.

## `search_football` — Search Golviva

Finds football (soccer) players, clubs, leagues and national teams by name or part of one, with or without accents, club nicknames included ("Besiktas", "Spurs", "Man Utd", "BVB"), and returns their ids for the other tools, with Golviva's value for each player, club squad and national team. Use this when a name is partial or could mean more than one player or team. Not for a full name or a club nickname: get_player, get_club, get_league and get_national_team accept those directly.

Open-world: **no**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `query` | string (≤ 80 chars) | **required** | A name, club nickname or part of a name, 2–80 characters (required), with or without accents, e.g. "Güler", "Galatasaray", "Spurs", "Serie A", "Brazil" |

## `find_players` — Find players

Searches players by attributes (league, club, national team, position, age range, preferred foot, value range) and returns them sorted by Golviva value, market value, mispricing (undervalued or overvalued), youth, performance percentile or recent rise, with Golviva's value beside the market value. With similar_to it finds players like a given one: same position code, within 3 years of his age, highest performance percentile first (not a playing-style match). Use this when the user is scouting or building a shortlist, e.g. "left-backs under 23 in the Bundesliga", "undervalued Serie A strikers under €20M", "players similar to Pedri", "a cheaper replacement for Salah under €40M". Not for a ready-made top list (most valuable, undervalued, risers, wonderkids), even within one league, club or nation: use get_rankings.

Open-world: **no**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `league` | string (≤ 60 chars) | — | League code or name, e.g. "GB1", "TR1", "Premier League", "Süper Lig" (optional, default every league) |
| `club` | string (≤ 80 chars) | — | Club id or name, nicknames welcome, e.g. "Galatasaray", "Spurs", "Barça" (optional, default every club) |
| `nation` | string (≤ 60 chars) | — | National team: ISO-3 code (TUR, ESP, BRA, ENG…) or English name (optional, default every nation) |
| `position` | `GK` · `DF` · `MF` · `FW` · `CB` · `LB` · `RB` · `DM` · `CM` · `AM` · `LM` · `RM` · `LW` · `RW` · `SS` · `ST` | — | A group (GK/DF/MF/FW) or a specific position code; default any position, or the similar_to player's own code |
| `min_age` | integer (15–45) | — | Youngest age to include, in years (15–45), e.g. 18; default no minimum, or 3 years under the similar_to player |
| `max_age` | integer (15–45) | — | Oldest age to include, in years (15–45), e.g. 23; default no maximum, or 3 years over the similar_to player |
| `foot` | `left` · `right` · `both` | — | Preferred foot: "left", "right" or "both" (optional, default any) |
| `min_value` | number (≥ 0) | — | Minimum Golviva value in EUR, 0 or more (optional, default no minimum) |
| `max_value` | number (≥ 0) | — | Maximum Golviva value in EUR, 0 or more, e.g. 40000000 for a replacement under €40M (optional, default no maximum) |
| `similar_to` | string (≤ 80 chars) | — | Player id or name to find players like, e.g. "Pedri", "Mohamed Salah" (optional, no default): his position code, aged within 3 years of him, him excluded, highest performance percentile first. position, min_age and max_age replace those parts when set; every other filter narrows the list |
| `sort` | `value` · `market_value` · `undervalued` · `overvalued` · `youngest` · `performance` · `rising` | — | Order (default "value", or "performance" with similar_to): value = Golviva value, market_value, undervalued / overvalued = biggest gap to the market value, youngest, performance = performance percentile, rising = biggest recent value rise |
| `limit` | integer (1–25) | `10` | How many players to return, 1–25 (default 10) |

## `get_player` — Player valuation profile

Returns one player's full Golviva profile: Golviva's estimated transfer value next to the market value and the gap between them, the factors that explain it (performance against what his price predicts, age and potential, time left on his contract, injury record), Golviva's value over recent months, recent season stats, transfer history, contract and similar players. Given fee_eur, it also rates that fee against Golviva's current value for the player: a bargain, fair (less than 12% either way) or steep, with no verdict under €1M or when the two are more than 150% apart. Use this when the user asks what a footballer is worth, whether he is overpriced or a bargain, why his value moved, or whether a fee they quote is fair. Accepts a player id or a name. Not for two or more players side by side: use compare_players.

Open-world: **no**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `player` | string (≤ 80 chars) | **required** | Player id (from search) or name, up to 80 characters (required), e.g. "Arda Güler", "Lamine Yamal" |
| `fee_eur` | number (0–1000000000) | — | A transfer fee to judge, in euros, 0 to 1,000,000,000 (optional, no default), e.g. 80000000 for €80M; convert other currencies to euros first. Rated against the player's current Golviva value: a bargain, fair (less than 12% either way) or steep; no verdict under €1M or when the two are more than 150% apart |

## `compare_players` — Compare players

Compares 2–4 players side by side: Golviva value vs market value, age, position, performance percentile, the factors behind each value (performance against what his price predicts, age and potential, time left on his contract, injury record) and last-season output. Use this when the user weighs players against each other, e.g. "Yamal or Musiala?", "who is worth more", "which is the better signing". Accepts ids or names. Not for a single player: use get_player.

Open-world: **no**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `players` | list of string (≤ 80 chars) (2–4 items) | **required** | 2–4 player ids or names (required), e.g. ["Lamine Yamal", "Jamal Musiala"] |

## `get_rankings` — Player rankings

Lists ranked players from Golviva's valuations: top_value (most valuable), undervalued / overvalued (biggest gap between our value and the market value, players worth €10M+), risers / fallers (largest recent value moves) and wonderkids (the most valuable players aged 21 and under: real-life values, not video-game ratings), optionally within a league, club, national team, position group or maximum age. Use this when the user asks for a top list, e.g. "most valuable players in the world", "most overrated players in the Premier League", "top wonderkids", "Chelsea's most undervalued players", "whose value jumped this month". Not for a search by foot, exact position, value range or likeness to a player: use find_players.

Open-world: **no**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `type` | `top_value` · `undervalued` · `overvalued` · `risers` · `fallers` · `wonderkids` | `"top_value"` | Which list (default "top_value"): top_value, undervalued, overvalued, risers, fallers or wonderkids (21 and under, by real-life values, not video-game ratings) |
| `league` | string (≤ 60 chars) | — | League code or name, e.g. "GB1", "Süper Lig" (optional, default every league) |
| `club` | string (≤ 80 chars) | — | Only this club's players: a club id or name, nicknames welcome, e.g. "Galatasaray", "Spurs", "Barça" (optional, default every club) |
| `nation` | string (≤ 60 chars) | — | National team ISO-3 code or English name (optional, default every nation) |
| `position` | `GK` · `DF` · `MF` · `FW` | — | Position group: GK, DF, MF or FW (optional, default every position) |
| `max_age` | integer (15–45) | — | Oldest age to include, in years (15–45), e.g. 21 (optional, default no limit) |
| `limit` | integer (1–25) | `10` | How many players to return, 1–25 (default 10) |

## `list_leagues` — List leagues

Lists every league Golviva values (the European first divisions and England's Championship, plus MLS, the Saudi Pro League, Brazil's Série A and Egypt's Premier League) with its strength tier, clubs, players and total squad value by Golviva and by the market. Use this when the user asks which leagues Golviva covers or how leagues compare in strength or value, or when you need a league code for get_league, get_standings, find_players or get_rankings. Not for one league's clubs: use get_league.

Open-world: **no**

No arguments.

## `get_league` — League overview

Returns one league's clubs ranked by Golviva squad value (with the market's figure and the gap), plus its most valuable players. Use this when the user asks which club has the most valuable squad in a league or how its clubs compare on value. Not for the live points table (use get_standings) or the projected final table (use get_season_projection).

Open-world: **no**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `league` | string (≤ 60 chars) | **required** | League code or name, e.g. "GB1", "Premier League", "TR1", "Süper Lig" |

## `get_club` — Club squad & value

Returns a club's squad with every player's Golviva value, market value and the gap between them, plus the squad totals (value, market value, average age). Use this when the user asks what a club's squad is worth, who its most valuable players are or how the squad is built by position and age. Accepts a club id, name or nickname. Not for a ranked list such as the club's most undervalued players or risers (use get_rankings with club) or its results and next games: use get_team_fixtures.

Open-world: **no**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `club` | string (≤ 80 chars) | **required** | Club id (from search), name or nickname, up to 80 characters (required), e.g. "Galatasaray", "Real Madrid", "Spurs" |

## `get_national_team` — National team squad

Returns the strongest squad Golviva can assemble for a national team (3 GK, 8 DF, 8 MF, 7 FW — top players by value among those who represent the nation), with squad value and average age. Use this when the user asks for a country's strongest or most valuable squad or what it is worth. Accepts an ISO-3 code or an English country name. Not for a ranked list of a nation's players, such as its most valuable or undervalued (use get_rankings with nation), or its matches: use get_team_fixtures with national=true.

Open-world: **no**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `nation` | string (≤ 60 chars) | **required** | ISO-3 code (TUR, ESP, BRA, ENG, GER…) or English name ("Turkey", "Brazil") |

## `get_matches` — Scores & fixtures

Lists live scores, results and fixtures across the competitions Golviva follows (top European leagues, MLS, Saudi Pro League, European club cups, domestic cups, national-team tournaments). Choose live, today, yesterday, tomorrow or a date, and optionally filter by competition or team. Use this when the user asks what is on today, for a live score or for recent results. Returns match ids for get_match. Not for one team's schedule: use get_team_fixtures.

Open-world: **yes (API-Football)**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `when` | string (≤ 20 chars) | `"today"` | "live", "today", "yesterday", "tomorrow" or a date as YYYY-MM-DD (UTC) |
| `competition` | string (≤ 60 chars) | — | Competition code or name, e.g. "GB1", "UCL", "Süper Lig" |
| `team` | string (≤ 60 chars) | — | Only matches involving this team: part of its name or a club nickname, e.g. "Arsenal", "Spurs" (default: every team) |

## `get_match` — Match centre

Returns one match in detail: score and status, the event timeline (goals, cards, substitutions, VAR), team statistics (possession, shots, xG when available…), line-ups with player ratings, the TV channels showing it in the user's country and, once it is over, links to its official highlight videos on YouTube; for the leagues Golviva values, also its model's prediction (win/draw/loss chances, likeliest score, the chances of three or more goals and of both teams scoring) with the predicted line-ups until the official ones are out. Use this when the user asks who scored, the line-ups or the stats of a specific match, where to watch it or for its highlights. Take match ids from get_matches or get_team_fixtures. Not for the full pre-match forecast: use get_match_prediction.

Open-world: **yes (API-Football)**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `match_id` | integer | **required** | Match id from get_matches / get_team_fixtures |
| `country` | string (≤ 56 chars) | — | The user's country, an ISO 3166-1 alpha-2 code or an English name, e.g. "GB", "TR", "US", "Germany" (optional, no default): the TV channels showing the match there and the highlight videos that play there. Without it: every country's channels and only the videos that play everywhere |

## `get_team_fixtures` — Team fixtures

Lists a club's or national team's next or most recent matches in any competition, with kick-off times, scores and match ids. Use this when the user asks when a team plays next, for its recent results or for its schedule. Set national=true to prefer the national team when a club shares the name. Not for every match on a given day: use get_matches.

Open-world: **yes (API-Football)**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `team` | string (≤ 60 chars) | **required** | Team name or club nickname, 3–60 characters (required), e.g. "Galatasaray", "Real Madrid", "Spurs", "Turkey" |
| `direction` | `next` · `last` | `"next"` | "next" = upcoming matches (default), "last" = most recent results |
| `count` | integer (1–10) | `5` | How many matches to return, 1–10 (default 5) |
| `national` | boolean | — | true = national team, false = club |

## `get_standings` — League table

Returns the live points table of a league or competition (played, won, drawn, lost, goals, goal difference, points, recent form and qualification/relegation zones), current season by default, or its home-only or away-only table. Besides the leagues Golviva values, it covers Liga Profesional Argentina, Liga MX, J1 League, K League 1 and the second divisions of Spain, Germany, Italy, France, Türkiye, Brazil and Belgium. Use this when the user asks for the league table, who is top, "where do Spurs stand?" or which side has the most points at home or away. Not for who is projected to win the league or go down: use get_season_projection.

Open-world: **yes (API-Football)**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `league` | string (≤ 60 chars) | **required** | League code or name, e.g. "GB1", "Premier League", "TR1", "UCL", "Brasileirão", "Championship" |
| `season` | integer (2010–2100) | — | Season start year, 2010–2100, e.g. 2025 for 2025/26 (default: current) |
| `split` | `total` · `home` · `away` | `"total"` | "total" = the full table (default), "home" = home games only, "away" = away games only; a home or away table is ranked by points, then goal difference, then goals scored |

## `get_predictions` — Match predictions

Returns Golviva's daily calls on football (soccer) matches: each morning before the first kick-off, its statistical model makes the day's most confident calls (up to 10) across the leagues it values, the Champions League, Europa League and Conference League and national-team matches — the match result, a side to win or draw, how many goals or whether both teams score — and grades each after the final whistle. Each call carries the model's probability, likeliest score and scorers and the live or final score; the record gives the hit rate for the last 7 and 30 days beside the rate the model expected. On a day without calls (an international break, a day not out yet) it says so and shows the latest day with results, naming the next day with calls when known. Use this when the user asks "what are today's predictions?", "how did Golviva do yesterday?" or how accurate the model is. Not for one match: use get_match_prediction. Model probabilities, not odds.

Open-world: **yes (API-Football)**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `day` | string (≤ 20 chars) | `"today"` | Which prediction day: "today" (the default), "yesterday", "tomorrow" or a date as YYYY-MM-DD (UTC), up to 20 characters. A prediction day runs 09:00 → 09:00 UTC; a day without calls returns the latest day with results instead, with the reason. |
| `team` | string (≤ 60 chars) | — | Optional team name or club nickname, up to 60 characters (part of the name is enough, e.g. "Arsenal", "Spurs"): only the day's calls on that team's matches. Default: every call of the day. |

## `get_match_prediction` — Match prediction

Returns Golviva's prediction for a football (soccer) match: home win, draw and away win chances, the likeliest scores, expected goals, the chances of both teams scoring and of three or more goals, the likeliest scorers, the predicted line-ups and who is missing. Covers the leagues Golviva values, the Champions League, Europa League and Conference League and national-team matches from about 36 hours before kick-off; earlier, it names the next fixture and when its prediction comes out. Pass a match id, a team (its next match) or a league; with none, the next predicted matches. Use this when the user asks "who wins Arsenal v Spurs?", "what will the score be?" or how a team's next game will go. Not for when a team plays next: use get_team_fixtures; for the day's most confident calls, use get_predictions. Model probabilities, not odds.

Open-world: **yes (API-Football)**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `match_id` | integer | — | Optional match id, a positive whole number from get_matches, get_team_fixtures or get_predictions. When given, team and league are ignored. |
| `team` | string (≤ 60 chars) | — | Optional team name or club nickname, 3–60 characters, e.g. "Arsenal", "Spurs", "Galatasaray": the prediction for its next match, or that match and when its prediction comes out. Used when no match_id is given (default: no team). |
| `league` | string (≤ 60 chars) | — | Optional league or UEFA club cup, 2–60 characters, as a code or a name, e.g. "GB1", "Premier League", "Süper Lig", "Champions League": its predicted matches, soonest first (up to 20). Used when neither match_id nor team is given; with no argument at all, the next predicted matches in every competition. |

## `get_season_projection` — Season projection

Returns Golviva's projected final table for a league: its match model plays the rest of the season out thousands of times, giving every club its chance of winning the title, finishing in the top four and the Champions League places, reaching Europe and going down, plus its expected points. Use this when the user asks who will win the league, about the title, top-four or relegation race, or for a club's chances of staying up. Covers the round-robin leagues Golviva values (Premier League, LaLiga, Serie A, Bundesliga, Ligue 1, Eredivisie, Primeira Liga, Süper Lig and others); refreshed every 6 hours. Not for the current table: use get_standings. Model probabilities, not odds.

Open-world: **no**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `league` | string (≤ 60 chars) | **required** | League code or name, e.g. "GB1", "Premier League", "Süper Lig" |

## `get_stat_leaders` — Statistics leaders

Returns season leaderboards — top scorers, assist leaders, goals + assists, minutes or appearances — for one competition (a league, the Champions League, a domestic cup), all national-team competitions ("NT"), or every competition combined ("all"). Use this when the user asks who the top scorer is, who has the most assists or how a Golden Boot race stands. Includes players outside Golviva's tracked leagues. Not for player values: use get_rankings.

Open-world: **no**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `metric` | `goals` · `assists` · `contributions` · `minutes` · `appearances` | `"goals"` | What to rank by (default "goals"): goals, assists, contributions (goals + assists), minutes or appearances |
| `competition` | string (≤ 60 chars) | `"all"` | "all" (every competition combined), "NT" (national teams), or a competition code/name: GB1, ES1, IT1, L1, FR1, TR1, UCL, UEL, FAC… |
| `season` | integer (2010–2100) | — | Season start year (2025 = 2025/26). Default: the latest season with data |
| `position` | `GK` · `DF` · `MF` · `FW` | — | Only players of this position group: GK, DF, MF or FW |
| `limit` | integer (1–25) | `10` | How many players to return, 1–25 (default 10) |

## `get_transfer_news` — Transfer news

Returns transfer news and rumours from Golviva's news desk: completed deals and reported moves with the fee, the clubs involved, whether the story is official, reported by the press or a rumour, and when it broke. A story that reports a transfer fee also carries Golviva's verdict on that fee against the player's current Golviva value: bargain, fair or steep. The verdict is given when both figures are known (€1M or more each) and close enough to compare. Filter by player or club, league, completed deals or rumours, minimum fee or start date, sort by the biggest fee, and read the stories in eight languages. Use this when the user asks about transfer rumours, done deals or where a player might move, whether a club overpaid, or for "the biggest January signings". Covers the moves Golviva's desk reports, not every transfer. Not for what a player is worth: use get_player.

Open-world: **no**

| Argument | Type | Default | Notes |
|---|---|---|---|
| `query` | string (≤ 60 chars) | — | Player or club name, or part of one, to filter by (default: every player and club) |
| `type` | `all` · `confirmed` · `rumors` | `"all"` | "all" (default), "confirmed" = completed deals only, "rumors" = reported moves only |
| `league` | string (≤ 60 chars) | — | Only news naming a club that plays in this league, one of the leagues Golviva values, by code or name, e.g. "GB1", "Premier League", "Süper Lig" (default: every league) |
| `min_fee` | number (0–1000000000) | — | Only stories that report a fee of at least this many euros, 0–1000000000, e.g. 20000000 for €20M (default: no minimum) |
| `since` | string | — | Only news published on or after this day (UTC), as YYYY-MM-DD, e.g. "2027-01-01" for the January window (default: no start date) |
| `sort` | `latest` · `fee` | `"latest"` | "latest" = newest first (default), "fee" = biggest reported fee first, keeping only stories that report a fee (with type "confirmed" and since: the biggest signings of a window) |
| `language` | `en` · `tr` · `de` · `fr` · `es` · `it` · `pt` · `ar` | `"en"` | Language of the headlines and summaries: "en" (default), "tr", "de", "es", "fr", "it", "pt" or "ar"; a story not written in it yet comes in English |
| `limit` | integer (1–20) | `8` | How many items to return, 1–20 (default 8) |
