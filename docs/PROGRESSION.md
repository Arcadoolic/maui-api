# Progression: MAUI-API

Current state of the delivery plan. For the plan itself, see `docs/PLAN.md`.
For why things are done this way, see `docs/DECISIONS.md`.

**Repository:** `git@github.com:Arcadoolic/maui-api.git` (public), git-flow: `develop` (default) and `main`.
**Last updated:** 2026-10-02, Lot 2.4 leaderboards in progress (D52); 2.3 scores merged (D50); 2.2 players merged (D48, D49); 2.1 catalog merged (D47).

## Status: Lot 0 done (staging deployed, production pending), Lot 1 done, Lot 2 in progress.

| Lot | What | Status |
|-----|------|--------|
| 0 | Foundation: Docker Compose, Laravel 13 skeleton, CI | **Done**; staging deployed (D40, `docs/DEPLOYMENT.md`), production hosting undecided |
| 1 | MAUI authentication, machine binding, telemetry, Filament BO | **Done**: API (PR #1 to #4, follow-ups #9, #11), MAUI slices 1 to 5 (`Arcadoolic/maui` PRs #88, #92, #93, #96, #97), end-to-end checked, see `docs/MAUI-INTEGRATION.md` |
| 2 | Hiscores: catalog, players, scores, leaderboards | **In progress**: 2.1 catalog and 2.2 players merged (not on staging yet), 2.3 scores in progress |
| 3 | Hiscores front end (`afronob/maui-hifront`) | **In progress**: 3.1 accounts done (D64 to D66, PR #55), 3.2 reading in progress (D67) |
| 4 | Game popularity from the cabinets' votes and plays | **In progress**: 4.1 report from the cabinets in production (D75), 4.2 popularity index written (D76) |
| 5 | Messages on the cabinets (idle curtain, system messages) | **In progress**: 5.2 score events read by the cabinets (D82) |
| Last | Anti-cheat | Not started, after Lot 3 |

## Done

- Delivery plan (`docs/PLAN.md`), decisions D1 to D63 (`docs/DECISIONS.md`).
- Lot 1 OpenAPI 3.1 contract (`docs/openapi.yaml`).
- Lot 0 skeleton:
  - Docker: FrankenPHP + PHP 8.4 image (`Dockerfile`, `docker/`), Compose
    stack app + PostgreSQL 16 (`compose.yaml`), `justfile` recipes;
  - Laravel 13.33, Sanctum (`install:api`, stateful disabled), Filament 5.8
    with Livewire 4 (admin panel at `/admin`, no resource yet);
  - `/api/v1` prefix, RFC 9457 problem rendering (`ApiProblemRenderer`);
  - Pint, PHPStan level 8 (Larastan), Pest 4 on a PostgreSQL testing
    database;
  - GitHub Actions workflow (`.github/workflows/ci.yml`), green on the first
    push.
- Releases by semantic-release on every push to `main` (D44): 0.1.0
  published on 2026-09-25.

## Targets, threats and games not ranked yet on the TV (D103)

- `GET /tv/players/{player}/unranked` (`tv:players`): the games with scores
  a linked player is not ranked on, the most popular first, with their
  leader and the total.

## The hiscores app of a TV (D102)

- Client type `tv` (service account, abilities `tv:read`, `tv:players`) and
  table `tv_players`; `Api\TvController`.
- `GET /tv/ranking` and `GET /tv/events` (the cabinets' and the bots'
  answers), `GET /tv/players/{player}/avatar` (public players and the TV's
  own), `GET /tv/players`, `POST /tv/players/link` (initials and PIN, same
  lock as a cabinet), `GET /tv/players/{player}` (the front's page),
  `DELETE /tv/players/{player}/link`.
- Back office: the players of a TV account, read-only, on its page.

## The champions on idle cabinets (D101)

- `GET /champions` (`scores:read`, `Api\ChampionsController`): the champions
  of the day (D96's draw) with the avatar hash and the hashes of the game's
  marquee, flyer and logo, 10 by default, 30 at most, for MAUI's champions
  idle screen.

## The global podium on the cabinets (D100)

- `GET /ranking` (`scores:read`, `Api\RankingController`): the first players
  of the global podium with their avatar hash, 25 by default, 50 at most,
  for the cabinets' hiscores board (MAUI).

## Pictures chosen once for every place (D99)

- Media donor and priority region of a game (`game_details.media_donor_id`,
  `media_region`, `game_media.donor`), set from the game's page in the back
  office (actions "Media donor" and "Priority region", which ask
  ScreenScraper again; a "Pictures" section shows the first marquee, flyer
  and logo and where each comes from). `GameScraper` takes the types the
  game's sheet lacks from the donor (`ScreenScraperClient::gameById()`).
- Read by the cabinets and the pack manager, ability `media:read` (granted
  to existing tokens by a migration): `GET /media`, `GET /catalog/media`,
  `GET /games/{romname}/media/{type}`, `GET /catalog/games/{romname}/media/{type}`
  (`GameMediaFiles`, shared with the front's `GET /front/games/.../media/...`),
  and `POST /catalog/games/{romname}/scrape` for a pack being made.
- Read by the pack manager (maui-repository #37, #38) and the cabinets
  (MAUI 2.20.0); released in 0.26.0.

## Champions alone at the head of the home page (D98)

- The front's home page shows the champions without the global podium:
  `Crowns` no longer lowers the global podium's players (`crowns.
  podium_weight` removed).

## Ranking history (D97, D104)

- `GET /front/ranking/history`: the global podium's first ten players of
  today, each with its place on each day it changed, and its points on
  each day they changed (`points_history`, D104) (`Europe/Paris` days,
  `config/hiscores.php` `ranking.history_timezone`), played again from the
  scores with today's rules and moderation (`RankingHistory`;
  `Rankings::rows()` and `GlobalRanking::standings()` take a `before`).

## Champions (D96)

- `GET /front/crowns`: six first places where others are ranked, with the
  player, the game and its pictures, drawn for the day (players beaten x
  days held, a quarter for the global podium's players, one per player
  first; `Crowns`, `DailyDraw` shared with D95).

## Waiting for challengers (D95)

- `GET /front/games/highlights`: `challengers`, the games a single player
  is ranked on (not the member's), with the score to beat; a weighted
  draw seeded by the day (cabinets that have the game x freshness of the
  score, halved every 14 days), two games per player first
  (`Challenges`, `config/hiscores.php` `challengers`).

## Popularity labels by rank (D94)

- `Popularity`: a game is `liked` from 3 votes and 75% of thumbs up; the
  liked games ranked by activity, the top third `hit`, the bottom third
  `hidden_gem`, the middle no label; `addictive` the top tenth of the games
  played that are not liked, from ten games played. `active_from` replaced
  by `hit_share`, `hidden_gem_share`, `addictive_share`, also options of
  `hiscores:popularity`.
- `GET /front/games/highlights`: `discover` hidden gems first, then the
  liked games without a label, then the hits.
- To deploy: remove `HISCORES_POPULARITY_MIN_VOTES=2` from production's
  `.env`.

## Back office: cabinet filters

- Cabinets list: filters online or not (the Online column's 3 minutes),
  last seen (24 hours, 7 days, not for 30 days, never), and MAUI version,
  MAME version and OS of the latest startup (the values the cabinets
  announced last, versions newest first), next to the status. The list
  opens on the cabinets online and active.

## Scores recovered on request (D93)

- Back office: Score recoveries (request a score for a cabinet's player,
  from the list or from a diagnostic; status and the table the cabinet read).
- `GET /score-recoveries`, `POST /score-recoveries/{id}/result`
  (`not_found`), `recovery_id` and `attribution: recovered` in
  `POST /scores` (`recovery_mismatch` otherwise). Recovered scores dated by
  the request, their event never announced.
- `score-recoveries:expire` every night: 30 days open.
- Next: MAUI reads the requests and answers them (Lot B of
  `SCORES-DIAGNOSTIC-PLAN.md`).

## Diagnostics sent by the cabinets (D92)

- `POST /diagnostics` (ability `diagnostics:write`, granted to the
  existing cabinet tokens by a migration): the `.hi` and nvram files of a
  game, filtered logs, session reports and the cabinet's report, 16 files
  and 1 MB at most, 6 per hour.
- Back office: Diagnostics list, details, zip download laid out for mhiex
  (audit log `diagnostic.downloaded`), deletion.
- `diagnostics:purge` every night: 90 days kept. Deleted with the client.
- Next: MAUI's button on the page of a game in its back office (Lot A of
  `SCORES-DIAGNOSTIC-PLAN.md`).

## Base images pinned by digest (D90)

- `dunglas/frankenphp:1-php8.4` (PHP 8.4.27, FrankenPHP 1.13.2),
  `composer:2` and `postgres:16-alpine` pinned by digest, so a deployment
  pulls the patched PHP.
- Dependabot `docker` and `docker-compose` updates use the `fix` prefix.
- Next: release and deploy, then check `php -v` in production.
- Later, to decide: Dependabot `docker` updates `daily` instead of
  `weekly`, so a PHP security fix waits a day at most instead of a week;
  the cost is more PRs and patch releases (every PHP, FrankenPHP or Debian
  rebuild). Meanwhile, Insights > Dependency graph > Dependabot > "Check
  for updates" triggers a check by hand.

## Progress of a player against the others (D91)

- `rivals` in `GET /front/players/{id}/games/{romname}`: the first nine
  other players of the leaderboard, with their personal bests.
- `GET /front/games/{romname}/progress?table=`: the first ten players of a
  leaderboard of the game, with their personal bests.
- Front side in `afronob/maui-hifront`: the other players' lines on the
  progress chart, and the period (week to year).

## Global podium for the Discord bot (D89)

- `GET /bot/ranking?limit=` (10 by default, 25 at most): the first players
  of the global podium, same rule as the front (D70), ability
  `leaderboards:read`.
- Next: `/podium` in maui-discord-bot.

## Back office: cabinets and service accounts apart (in progress, D79)

- Two lists on the same `clients` table: "Cabinets" (`/admin/clients`) and
  "Service accounts" (`/admin/service-accounts`, bots included).

## Game pages: every flyer (in progress, D73)

- `game_media.position`; the scraper keeps every flyer of a game, eight at
  most; `flyers` on a game's page, `GET .../media/flyer?n=<index>`.
- The games already asked get their other flyers when asked again:
  `catalog:scrape --force`, or after the 30 days of D68.
- Front side in `afronob/maui-hifront`: a carousel on the game page.

## Game pages: Europe's pictures first, every logo (in progress, D88)

- Regions in the order `eu`, `wor`, `us`, `jp`, `ss` for every picture.
- The scraper keeps every logo of a game, eight at most; `logos` on a game's
  page, `GET .../media/logo?n=<index>`.
- Front side in `afronob/maui-hifront`: arrows under the logo of the game page.

## Lot 4.4: "Missed Date" (in progress, D78)

- `GET /front/games/missed-dates`: `missed` and `saved`, among every game.
- Back office: "Turned down by every cabinet" filter on the games.
- Front side in `afronob/maui-hifront`.
- Next: Lot 4.5, back to the cabinet (MAUI).

## Player avatars changed by an administrator (D83)

- Back office: the player's page shows the avatar and has "Change avatar",
  which takes any PNG, JPEG or WebP and makes it a square PNG that fits
  (D84; the image gains `gd` and `exif`).
- `players.avatar_by_admin`, given to the cabinets with each player;
  `POST /players/{id}/avatar` takes `replaces` and answers
  `409 avatar_changed_by_admin` to a cabinet that has not seen the change.
- MAUI side: the origin cabinet downloads an administrator's avatar.

## Game integrity (in progress, D87)

- `scores.integrity` (the cabinet's report, raw), `integrity_verdict`
  (clean, to check, suspect) and `integrity_reasons`, judged at intake by
  `IntegrityVerdict`; `POST /scores` takes the optional `integrity`.
- Back office: "Integrity" badge with its reasons, filter, the report in
  full.
- MAUI side: forced fair MAME options, the Lua report joined to each score.
- `movelist` (maui-movelist's move list plugin) counted among the harmless
  plugins (D105).
- `podium` (maui-podium-overlay's podium in a corner) too (D106).

## Players' votes on the front (D86)

- `player_opinions`: a member's player votes on the games with readable
  hiscores; `GET /front/me/votes`, `PUT /front/me/votes/{romname}`,
  `my_vote` on a game's page.
- Popularity: a player's vote counts as a cabinet's one in the opinion and
  the labels; activity unchanged.
- Back office: "Player votes" column, players' votes on a game's page,
  "turned down by every voter" filter counts them; `hiscores:popularity`
  shows them.
- Front side in `maui-hifront`: vote buttons on a game's page, "My votes".

## Player avatars changed by the member (D85)

- `POST /front/me/player/avatar`: the member's own player, any PNG, JPEG or
  WebP made to fit as in the back office (D84), stored with
  `avatar_by_admin` so the origin cabinet takes it.
- Back office: "Set by" tells an administrator from the member.
- Front side in `afronob/maui-hifront`: a crop tool on "My player".

## Lot 5.2: score events for the cabinets (D82)

- `GET /events`: the latest score events of the fleet for a cabinet, which
  shows their sentences while nobody plays (MAUI's idle curtain). Events of
  the last `HISCORES_EVENTS_CABINET_DAYS` days (14).
- Next: Lot 5.3, system messages written in the back office.

## Lot 4.3: popularity on the front (in progress, D77)

- `GET /front/games`: `popularity` per game, `sort=popularity`, `label`
  filter; labels in the filters; popularity block on a game's page.
- `GET /front/games/highlights`: `discover` and `trending`.
- Front side in `afronob/maui-hifront`.
- Next: Lot 4.4, the "missed date" category.

## Lot 4.2: popularity index (in progress, D76)

- `Popularity` service: opinion (Bayesian average of the votes), activity
  (plays per cabinet, recent cabinets, ranked players), index 0 to 100 and
  one label (`hit`, `hidden_gem`, `addictive`, `divisive`, `missed_date`).
- Settings in `config/hiscores.php` (`popularity`), first values made on a
  simulated fleet.
- `dev:simulate-fleet` (local, testing) and `hiscores:popularity` (tuning).
- Nothing exposed yet. Next: Lot 4.3, the front.

## Lot 4.1: votes and plays reported by the cabinets (merged, in production with 0.9.0, D75)

- `PUT /opinions`: a cabinet's vote and play count per game, into
  `game_opinions` (one row per cabinet and game, replaced by each report).
- Back office: thumbs up, thumbs down and plays on the games list, the
  detail per cabinet on a game's page.
- MAUI side (`Arcadoolic/maui`): report on change and at startup.
- Next: Lot 4.2, the popularity index.

## Catalog: games whose hiscores can be read (merged, D74)

- `games.hiscores`, sent by maui-repository's `push-catalog` (mhiex);
  `GET /front/games` and its filters list those games, plus the ones with
  a visible score.

## Lot 3.6: deployment (in progress, D72)

- `scheduler` container in both Compose files, `catalog:scrape` every night
  (`routes/console.php`).
- The front's container, Caddy configuration, CI, release and deploy
  workflows are in `afronob/maui-hifront`.
- To do on jumpman, by hand: DNS of `hiscores.maui.afronob.com`, nginx route,
  the `hifront` project for `maui-deploy`, the settings above in `.env`.

## Lot 3.5: global podium (in progress, D70)

- `GlobalRanking`: points by rank times a competition factor, the 15 best
  results of each player, one per game; values in `config/hiscores.php`.
- `GET /front/ranking` (podium and its rule); `points`, `global_rank` and,
  per best, `points` and `counted` on `GET /front/players/{id}`.
- `hiscores:ranking [--best=] [--full=]`: the podium next to the former
  500/300/50 rule, to tune the values on real data.
- Not done: the daily snapshot (points and rank over time), with Lot 3.6.

## Lot 3.4: player stats (in progress, D69)

- `Rankings` rows say who is just above and just below.
- `GET /front/players/{id}`: `above` and `below` on each best, `activity`
  (days with a personal best).
- `GET /front/players/{id}/games/{romname}`: the bests of the player on the
  game over time, with the leader's score and the rank above.
- Next: Lot 3.5 (global podium).

## Lot 3.3: complete game pages (in progress, D68)

- `game_details` and `game_media`; `ScreenScraperClient`, `GameScraper`,
  `catalog:scrape [romname...] [--limit=50] [--force]`.
- `GET /front/games/{romname}` gains `details` and `media`;
  `GET /front/games/{romname}/media/{type}` serves a picture.
- Written against faked answers: to check with real ones once
  `SCREENSCRAPER_DEV_ID`, `SCREENSCRAPER_DEV_PASSWORD`, `SCREENSCRAPER_USER`
  and `SCREENSCRAPER_PASSWORD` are set.
- Nothing runs the command yet (no scheduler): by hand until Lot 3.6.

## Lot 3.2: front reading (in progress, D67)

- `Rankings`: every shared leaderboard in one query, rank and number of
  ranked players on each row.
- `GET /front/games` (filters, sorts, pages), `GET /front/games/filters`,
  `GET /front/games/{romname}` (whole leaderboards, stats, latest events).
- `GET /front/players`, `GET /front/players/{id}` (bests with their rank; a
  member's own private player without ranks), `GET /front/players/{id}/avatar`.
- `GET /front/events` (history, latest first, `before` cursor).
- Next: Lot 3.3 (ScreenScraper, MAME fields).

## Lot 3.1: front members (in progress, D64, D65, D66)

- Lot 3 is detailed in `docs/PLAN.md` (3.1 to 3.6).
- `members` (Discord accounts), `member_invitations`, `member_player`;
  session guard `member`, routes under `/api/v1/front` (group `front`:
  cookies, session, `Origin` check).
- Discord login without a package (`DiscordOAuth`): `GET /front/auth/discord`
  and its callback, which always redirect to the front; `MemberAccess`
  decides who enters (a member comes back freely, a new account needs a
  usable invitation).
- `GET /front/invitations/{token}`, `GET /front/me`, `POST /front/logout`,
  `POST /front/me/player` (initials + PIN, same lock as on a cabinet, one
  player per member, D71), `DELETE /front/me/player`.
- Back office: "Front invitations" (create, link shown once, revoke) and
  "Front members" (players, invitation, disable, enable), audited.
- To set on a server: `FRONT_URL`, `FRONT_DISCORD_CLIENT_ID`,
  `FRONT_DISCORD_CLIENT_SECRET`, and the redirect URI
  `<FRONT_URL>/api/v1/front/auth/discord/callback` in the Discord
  application.
- Next: the front's skeleton (`maui-hifront`), then Lot 3.2 (reading).

## Follow-up of Lot 2.2: PIN issued by the origin cabinet only (D54)

- `players.origin_client_id` (creation; oldest link for existing players),
  `is_origin` in the player answers, `403 not_origin_cabinet` on
  `POST /players/{id}/pin` from another cabinet. Filament shows the origin
  cabinet; admins still issue and read PINs, and can move the origin to
  another cabinet of the player, or to none ("Origin cabinet").

## Follow-up of Lot 2.4: avatar sent by the origin cabinet only (D56)

- `403 not_origin_cabinet` on `POST /players/{id}/avatar` from a cabinet the
  player was only linked to; `GET /players/{id}/avatar` also serves a
  private player to the cabinets it is linked to.

## Scores declared on the cabinet (D61)

- `POST /scores` takes an optional `attribution` (`initials`, `declared`),
  stored in `scores.attribution`; column and filter in the back office.
- For the games that write no name next to their scores: MAUI asks who made
  the score when the game is quit.

## Client deletion in the back office (D63)

- "Delete" on the client page: the client, its tokens, invitations,
  startups, player links and scores (events cascade), in one transaction;
  players kept, only unlinked. Confirmation by typing the client name, after
  a summary of what goes. Recorded as `client.deleted` in the kept audit
  trail. Supersedes D31.

## Score events for the Discord bot (D60)

- `score_events`: one event for each stored score of a public player, with
  a movement, flavors, the facts and an English sentence
  (`ScoreEventRecorder`, `ScoreSituation`, `ScoreEventMessage`, thresholds
  in `config/hiscores.php`).
- `GET /bot/events?after=<id>` for bot accounts, new `events:read` ability
  (existing bot tokens get it by migration).
- Not done: events of the scores stored before D60 (no backfill), a
  Filament view of the events, deleting the Discord message of a hidden
  score.

## Follow-up of Lot 2.4: leaderboards for the Discord bot (D57)

- `bot` client type with `leaderboards:read` only, created and given its
  token in the back office like a service account.
- `GET /bot/leaderboards` (games and tables with a visible score) and
  `GET /bot/leaderboards/{romname}` (same leaderboard as the cabinets), no
  machine header, `service` limiter.
- Next: `/ranking` in maui-discord-bot; create the bot account on staging.

## Lot 2.4: leaderboards (in progress, D52)

- `GET /leaderboards/{romname}`, `GET /leaderboards?romnames=...` (100 at
  most), `GET /players/{id}/bests` (`scores:read`): best visible score of
  each player, top 9; hidden scores, private or disabled players and
  disabled cabinets left out. ETag and `304` on these answers.
- Filament: leaderboard on the game page, "with scores" filter on the
  games, latest scores on the dashboard.
- Player avatars (D53): `POST /players/{id}/avatar` (PNG checked, 256 KB,
  1024 px), `GET /players/{id}/avatar` with the PNG's hash as ETag, the
  same hash in leaderboard entries.
- Next: the MAUI side (leaderboards shown in ONLINE mode, cache, avatars).

## Lot 2.3: scores (in progress, D50)

- `scores` table (cabinet-generated `uuid`, player, game, cabinet, nullable
  startup, table, score, rank on the cabinet, hidden), `Score` model.
- `POST /api/v1/scores` (batches of 100, personal bests only, one outcome
  per score, idempotent by `id`), in `docs/openapi.yaml`.
- Filament: Scores resource (filters by game, player, cabinet, hidden;
  hide and show again, in the audit log).
- Development data: `php artisan dev:reset-scores` (local and testing
  only) empties `scores` and the games known from scores only; MAUI's BO
  (development builds, MAUI > Online) sends the cabinet's existing
  hiscores of public players through `POST /scores`.
- MAUI side next: score capture during the game (`PlaySession`), outbox
  flushed with the heartbeats.

## Lot 2.2: players (merged, D48, D49)

- `players` (public `uuid`, `pseudo_3`, `is_public`, status, PIN hash and
  lock) and `client_player` tables; ability `players` for cabinets, data
  migration for the tokens already issued.
- Endpoints `GET /players`, `GET /players/availability`, `POST /players`,
  `POST /players/link` (own `player-link` limiter), `PATCH /players/{id}`,
  `POST /players/{id}/pin`, `DELETE /players/{id}/link`, in
  `docs/openapi.yaml`.
- Filament: Players resource (status, PIN lock, public, cabinets, audit;
  disable, enable, unlock, show PIN, new PIN). PINs encrypted, not hashed,
  so admins can read them (D49).
- MAUI side done locally (`Arcadoolic/maui` branch `feat/online-players`):
  player sync, registration with the PIN on the cabinet and in the BO, BO
  MAUI-API column (visibility, new PIN, Go ONLINE), ONLINE refused while an
  active player is not in the API, scores only for players allowed to
  receive them.
- Checked on Bazzite against the local API: player sync, registration
  from the cabinet (after the renderer `fetch` fix) and from the BO, Go
  ONLINE for players created locally, the reconciliation refusal and
  Filament "Show PIN" (2026-10-02). Left: score attribution by hand, and
  the cases that need two cabinets (taken initials, wrong PIN, lock), on
  staging.
- Merged on 2026-10-02: API PR #29, MAUI PR #122. Not on staging yet.

## Lot 2.1: catalog (merged, D47)

- `categories` and `games` tables, `Game` and `Category` models.
- `PUT /api/v1/catalog/games` (batches of 500, idempotent upsert by
  `romname`, never deletes), in `docs/openapi.yaml`.
- `service:<ability>` middleware for service accounts: no machine binding,
  service type required, token `last_used_at` recorded (D43) and shown on
  the service account page; own `service` limiter.
- Filament: read-only Games resource (filters by genre, catver genre or
  subgenre, players, catalogued or not).
- maui-repository: `just push-catalog` (`scripts/push-catalog.ts`) sends
  the games of the packs' manifests with their genre.ini and catver.ini
  categories, batches of 500, no MAME needed.
- Checked end to end on 2026-10-01 against the local API: 366 games of the
  local packs folder created, a second push all unchanged, 401 and
  unreachable API reported clearly.
- Merged: API PR #28, maui-repository PR #14. Pending: deploy on staging,
  then a service account push there.

## Starting-pack repository access (done, staging, D46)

- Ability `repository:read` for cabinets and service accounts, data
  migration granting it to the tokens already issued.
- `ClientAuthenticator` extracted from `AuthenticateCabinet` (key + token,
  expiry, active, ability, machine binding), shared with the new
  `repository` middleware (`AuthorizeRepositoryAccess`): cabinets bound as
  on the other routes, service accounts without machine header.
- `GET /api/v1/repository/authorize` (204, `forward_auth` target, own
  `repository` limiter) and `GET /api/v1/repository` (`{url}` from
  `MAUI_REPOSITORY_URL`, `null` when unset), in `docs/openapi.yaml`.
- `MAUI_REPOSITORY_URL` set in `compose.yaml` (local repository on
  `http://localhost:8081`) and `compose.staging.yaml`
  (`https://repo.maui.staging.afronob.com`).
- API: PR #22. MAUI: `Arcadoolic/maui` PR #104 (repository URL and
  headers from the API, repository features in ONLINE mode only, starter
  pack in MAME > Import, no manual pack upload anymore). Repository
  container: `Arcadoolic/maui-repository` PRs #1 and #7 (FrankenPHP,
  `forward_auth`, smoke test in CI).
- Deployed on staging on 2026-09-27: API `759b217` (migration applied, the
  3 enrolled cabinets got `repository:read`), service account
  `repository_admin`, repository on `https://repo.maui.staging.afronob.com`
  (22 packs, Let's Encrypt certificate by Caddy, SNI map entry), checked
  end to end on the Raspberry Pi cabinet with the MAUI dev build
  `2.5.0+dev.2036311`. The old `repo.maui.afronob.com` (nginx Basic Auth)
  is removed on the server; its DNS record is kept for the future
  production repository.
- Before production: the `repository` limiter must count per real cabinet
  IP, after measuring a big import (`docs/PLAN.md`, "Before production").

## Lot 1, part 1: cabinet API (merged, PR #1)

- Migrations `clients` and `client_startups`, `Client` model (`HasApiTokens`,
  enums `ClientType` / `ClientStatus`, online status), factory.
- `ClientTokenIssuer`: one valid token per client, abilities per type.
- `AuthenticateCabinet` middleware (D20) with `MachineBinding` (atomic first
  binding), `ApiProblemException` for business errors.
- `GET /ping`, `POST /startups`, `POST /heartbeat`, rate limiter (D22).
- 56 Pest tests; end-to-end check with curl on the local stack; security
  review (one MEDIUM finding fixed: post-authentication rejections are now
  logged).

## Lot 1, part 2: invitations (merged, PR #2)

- `invitations` table and model (token stored as SHA-256 only), purposes
  initial / renewal.
- `InvitationIssuer`: 48-char link token, 72 h expiry (`config/maui.php`),
  previous pending link expired (D24), no invitation for service accounts.
- `InvitationClaimer`: row-locked transaction issuing the token, resetting
  the binding, recording `claimed_at` / `claimed_ip`.
- `ConfigurationString`: `MAUI1.` encode / decode.
- Pages `GET /invite/{token}` (button only) and `POST /invite/{token}/claim`
  (configuration shown once, copy button), 404 / 410 pages, 30/min per IP,
  `SecureInvitationPages` headers (no-store, no-referrer, noindex, CSP nonce).
- `ClientNameGenerator` and automatic naming (D28), arcade word lists;
  owner draws the cabinet name on the invitation page (D30).
- Caddyfile: default security headers overridable by Laravel (D27).
- 94 Pest tests; end-to-end check with curl (real CSRF, 419 without token,
  claim, ping with the claimed credentials, 410 on reuse, headers through
  Caddy); security review (one MEDIUM finding fixed: privacy headers missing
  on 419 / 429 responses, D29).

## Lot 1, part 3: back office (merged, PR #4; test database fix PR #3)

- Admins: `User` implements `FilamentUser`, TOTP MFA required with recovery
  codes, no registration (D35).
- `ClientResource`: list (type, status, online, last seen, versions),
  create (generated name), edit (type locked), view with actions: invite,
  renew, issue / replace service token, reset machine binding, disable,
  enable. No delete (D31, superseded by D63). Secrets shown once in a chained modal (D34).
- Relation managers: startup history, audit log (D33).
- `ClientAdministration` service with audit entries; `LogsActivity` on
  `Client`.
- Dashboard widget: cabinets, online now, disabled.
- `clients.latest_startup_id` (D32).
- 129 Pest tests; MFA setup QR code workaround (D37); several cabinets per
  owner, `owner_name` (D38); descriptive names for service accounts (D39).
- Optional readable OS name on startups, `os_name` (D42).
- Dates shown in each admin's timezone, Paris by default, chosen on the
  profile page (D41).

## Lot 0: staging deployment (done)

- Staging on miyamoto, `https://api.maui.staging.afronob.com`, Docker Compose;
  FrankenPHP terminates TLS and manages its certificate, the host nginx
  routes port 443 by SNI without decrypting, with the PROXY protocol (D40).
- `Dockerfile` target `release`, the image deployed in every environment
  (no dev dependencies, code baked in, opcache without timestamp checks,
  www-data allowed to bind 80/443),
  `compose.staging.yaml` (loopback ports, PROXY protocol on 443, HSTS, no
  HTTP/3, PostgreSQL 16 volume), runbook `docs/DEPLOYMENT.md`.
- Checked locally: release image with a throwaway database (`/up` and
  `/admin/login` 200, migrations, API errors as problem+json with debug
  off); behind an nginx `stream` with `ssl_preread`: TLS served by
  FrankenPHP, HTTP/2, HSTS, `REMOTE_ADDR` = real client, HTTPS asset URLs,
  port 80 redirects to HTTPS.
- Deployed on 2026-09-25 from `develop` (`/opt/maui-api`): Docker 29.8,
  Let's Encrypt certificate obtained by FrankenPHP (HTTP-01 through the
  nginx port 80 vhost), nginx upgraded to 1.26.3-3+deb13u9 for
  `libnginx-mod-stream`, the 15 existing HTTPS vhosts moved to
  `127.0.0.1:4443` with the PROXY protocol (backup
  `/etc/nginx.bak-2026-09-25-1617`), every site answering as before, real
  client IPs in their logs. Runbook fixed on the way (symlinked vhosts,
  `listen` with two spaces).
- Not done yet: client IP check behind the PROXY protocol (see "Pending
  outside the code"), automated deploy job.

## Production deployment from the CI (D58)

- `deploy.yml`: run by hand with a tag on `main`, sends `git archive` to
  jumpman over SSH (`deploy` user, forced command, one sudo rule). Same file
  in maui-repository and maui-discord-bot. Server side tested with the bot.
- First run: 0.5.0 deployed on 2026-10-08 (migration `allow_bot_clients`).
- `compose.production.yaml` (D59) with `name: maui-api`: no more `-p` by
  hand. Next: switch the deploy script on jumpman to it.

## Next

1. Lot 2.2: the hand checks left (reconciliation refusal, score
   attribution, Show PIN).
2. Lot 2.3: score capture (per-play diff, outbox) and `POST /scores`.
3. Deploy develop on staging (2.1 and 2.2), push the staging catalog.

## Pending outside the code

- `ubuntu-latest` moves to Ubuntu 26 from 2026-10-19 (GitHub annotation):
  check the first CI run after that date.
- Staging is up (2026-09-25) with a real MAUI cabinet (Bazzite) connected.
  To check on the server: the client IP recorded behind the PROXY protocol
  must be the real public one (e.g. the `ip` of `maui.auth_failed` log
  lines), not a `172.x` or `127.0.0.1` address, since every per-IP limit
  (invitations, API, admin login) depends on it.
- Production hosting (Docker Compose or native), to decide with the team.
- Security headers still missing: `Content-Security-Policy` on the back
  office (to define with what Filament, Livewire and Alpine accept). HSTS is
  set on staging by `compose.staging.yaml`.
- Admin management, postponed while there are two admins: accounts are
  created with `make:filament-user`; no admin list in the back office, no
  forced password change at first login, no password reset by email (no
  mail set up).

## Open questions

Tracked in `docs/PLAN.md`, section "Open questions".

## Current baseline

| Check | Expected |
|-------|----------|
| `just up` then `/up` | 200 |
| `just ci` | Pint pass, PHPStan no errors, Pest 898 passed |
| `curl -sD - -o /dev/null http://localhost:8080/invite/<48 chars>` | `Referrer-Policy: no-referrer`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff` |
| `docker run --rm -v "$PWD/docs:/spec" redocly/cli lint /spec/openapi.yaml` | valid, 7 known warnings (no license, localhost server, unused `MauiConfiguration`, no 2xx on the 303-only `/invite/{t}/name`) |
| `docker run --rm -v "$PWD":/repo -w /repo rhysd/actionlint:latest .github/workflows/ci.yml` | no output |
