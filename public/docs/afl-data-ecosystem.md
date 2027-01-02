# AFL Data Ecosystem

Jack McPherson maintains this suite of TypeScript tools for Australian football
data. The suite includes fitzroy, AFL-MCP, rds-js, tipper, and footyBot. The data
covers AFL Men's, AFL Women's, VFL, and VFLW. All projects use strict
TypeScript. They use Bun, except fitzroy, which uses pnpm. Cloudflare Workers
runs the deployed services.

## Ecosystem Overview

Five projects form the AFL data stack. They share a TypeScript style guide,
tooling conventions, and a Cloudflare D1 database.

```text
AFL API / FootyWire / AFL Tables / Squiggle / Fryzigg RDS
                        |
                    fitzroy (npm library)
                        |
                   AFL-MCP (Cloudflare Worker)
                    /         \
            MCP endpoint    Cloudflare D1 (afl-stats)
          (LLM tools)            \
                                tipper (prediction Worker)

Consumers:
  tipper      -- D1 (native Worker binding)
  footyBot    -- fitzroy (live feed) + MCP endpoint (LLM tool-use)

rds-js (npm) -- used by fitzroy for parsing R data files
```

| Project  | npm package              | Type                            | GitHub                    |
| -------- | ------------------------ | ------------------------------- | ------------------------- |
| fitzroy  | `fitzroy`                | Library + CLI                   | jackemcpherson/fitzRoy-ts |
| AFL-MCP  | private                  | Cloudflare Worker               | jackemcpherson/AFL-MCP    |
| rds-js   | `@jackemcpherson/rds-js` | Library                         | jackemcpherson/rds-js     |
| tipper   | private                  | Cloudflare Worker               | jackemcpherson/tipper     |
| footyBot | private                  | Cloudflare Worker (Discord bot) | jackemcpherson/footyBot   |

Each Worker repository deploys itself. Its `alchemy.run.ts` file defines the
stack with [Alchemy](https://alchemy.run), and a workflow applies that stack on
every merge to `main`. AFL-MCP applies its D1 migrations first.

The `cloudflare-infra` repository also uses Alchemy. It keeps what the Workers
share: the `afl-stats` database, the `STATE` store, and the DNS records. Git is
the source of truth. A nightly job in that repository detects drift.

The separate `afl-watchdog` Worker polls the AFL-MCP and footyBot health
markers each hour. It alerts a Discord webhook when either marker becomes
stale. Its source is in the footyBot repository under `workers/watchdog`.

## Data Access: Start Here

For a new AFL data project, choose one of three approaches:

### 1. Fitzroy Library (Recommended Default)

Use fitzroy for scripts, CLIs, one-time analyses, and supported JavaScript
runtimes. Supported runtimes include Node.js, Bun, Deno, browsers, and
Cloudflare Workers.

```bash
bun add fitzroy effect
```

From fitzroy 7.0.0, every `fetch*` function returns an
[Effect](https://effect.website) instead of a `Promise`. Effect 4 is a peer
dependency. Compose the calls in one program, then provide `FitzroyLive` once
where you run it:

```typescript
import { Effect } from "effect";
import { FitzroyLive, fetchMatches, fetchPlayerStats } from "fitzroy";

const program = Effect.gen(function* () {
  // Completed matches for one season from the AFL API
  const matches = yield* fetchMatches({
    source: "afl-api",
    season: 2026,
    status: "Complete",
  });

  // Player stats for one round. Check failedMatchIds: a failed match does not
  // fail the whole request.
  const { stats, failedMatchIds } = yield* fetchPlayerStats({
    source: "afl-api",
    season: 2026,
    round: 10,
  });

  return { matches, stats, failedMatchIds };
});

const { matches, stats, failedMatchIds } = await Effect.runPromise(
  program.pipe(Effect.provide(FitzroyLive)),
);
console.log(matches.length, "matches,", stats.length, "player rows");
console.log(failedMatchIds.length, "matches without stats");
```

Each call retrieves current data from an upstream source. The client requires no
database or credentials. It supports AFL API, FootyWire, AFL Tables, Squiggle,
and Fryzigg.
Pass `competition: "AFLM" | "AFLW" | "VFL" | "VFLW"` to scope to a specific
competition (defaults to AFLM for sources that support multiple).

### 2. D1 Database (Pre-Computed Historical Data)

Use D1 for Cloudflare Workers projects that need low-latency historical queries.
The database includes PAV ratings and team lineups.

AFL-MCP's cron sync populates the `afl-stats` D1 database. The database contains
match results, player statistics (~70 columns), PAV ratings, and lineups for
four competitions: AFLM (1990+), AFLW (2017+), VFL (2021+), and VFLW (2021+).
Tipper reads from this database. Its scheduled Worker uses a native D1 binding.

To query D1 from a Cloudflare Worker, bind to the database in wrangler.toml:

```toml
[[d1_databases]]
binding = "DB"
database_name = "afl-stats"
database_id = "fe1c1a89-805f-481d-9ba0-b9f8dee04a36"
```

### 3. MCP Endpoint (LLM-Powered Tools)

Use the MCP endpoint for AI agents and LLM-powered applications that query AFL
data.

The AFL-MCP server exposes two Model Context Protocol tools. Use the
`https://afl.jackemcpherson.com/mcp` endpoint. Release 3.7.0 removed the
`tools` tool: its sandbox constraints now travel in the `code` tool's
description, the only surface every MCP client reads.

| Tool     | Title           | Purpose                                                                                        |
| -------- | --------------- | ---------------------------------------------------------------------------------------------- |
| `schema` | Database schema | Database structure and typed coverage. Optional bounded observation for one competition-season |
| `code`   | Run query code  | Execute JavaScript against D1 in an isolated sandbox                                           |

The `code` tool runs user-submitted JavaScript in a Dynamic Worker isolate
with read-only database access through `db`. From AFL-MCP 5.0.0 the tool asks
for JavaScript instead of TypeScript, because the sandbox does not compile
TypeScript. Its description declares the `db` API in TypeScript for
reference: `db.prepare(sql)` returns a statement with `bind(...values)`,
`all()` and `first()`. Code that uses TypeScript syntax fails to parse, and
the error adds a JavaScript hint. A syntax error names its line and column
only when the runtime reports a position, which production currently does
not.

The tool accepts the body of an async
function or a single `async () => { ... }` function, optionally inside a
Markdown fence. Code that returns nothing gets a clear error.

Sandbox constraints: no network, no npm, a 30-second timeout, no write or
DDL statements, and 60 requests per minute per IP. Bind values with `?`. From
AFL-MCP 6.1.2, the sandbox rejects named variables such as `:year`.

From AFL-MCP 5.0.0, output from `console.log`, `info`, `warn`, `error` and
`debug` comes back after the result or error in a separate
`Console output:` text block. The block keeps at most 100 lines and 10,000
characters. A run that times out still returns the console lines written
before the timeout.

Results over 100,000 characters come back shortened but still
valid JSON. A long array keeps its first items and ends with a
`--- TRUNCATED ---` notice that gives the full count. A long string keeps
its start and states its full length. Earlier releases cut the result text
at 1,000,000 characters.

Queries must filter by competition explicitly. The optional `competition`
argument never changes the submitted SQL. From AFL-MCP 5.0.0 it must be
`AFLM`, `AFLW`, `VFL` or `VFLW`. Omitting it or passing `null` has the same
effect. Any other value returns an `isError` result that lists the valid
codes, and the code does not run. Earlier releases ignored an unknown value.

The tool also rejects any argument other than `code` and `competition` with
an `isError` result that names the key and lists the valid arguments.

AFL-MCP 5.0.0 changes the protocol surface:

- `initialize` negotiates MCP revisions 2025-11-25, 2025-06-18 and
  2025-03-26. It echoes a supported requested revision and otherwise
  answers 2025-11-25.
- The `initialize` result carries server `instructions` to call `schema`
  before the first `code` call. The competition-filter rule lives in the
  `code` tool description.
- Both tools carry a `title`, repeated in `annotations.title`, and
  annotations that mark them read-only, non-destructive, idempotent and
  closed-world.
- `schema` results and object `code` results, including shortened ones,
  add `structuredContent` next to the unchanged text block. Array and
  scalar `code` results stay text only.
- `tools/call` naming an unknown tool returns JSON-RPC error `-32602`
  instead of an `isError` result. A non-string tool `name` returns `-32602`
  with `Missing tool name`.
- A request without an `id` is a JSON-RPC notification. `/mcp` answers it
  with HTTP 202 and no body and does not run it. Earlier releases ran it and
  replied with `id: 0`.
- `/mcp` accepts JSON-RPC batches only from 2025-03-26 clients, which send
  no `MCP-Protocol-Version` header or send 2025-03-26. A batch holds at most
  20 messages, and each message after the first takes one more rate-limit
  token. `initialize` inside a batch gets error `-32600`. Under 2025-06-18
  and 2025-11-25 an array returns HTTP 400.
- A request other than `initialize` that carries an unsupported
  `MCP-Protocol-Version` header, or 2026-07-28 request metadata, gets HTTP
  400 with error `-32600`. Clients that speak both eras fall back to the
  `initialize` handshake.
- Request bodies over 4 MiB get HTTP 413. A 405 response carries an
  `Allow` header. Errors for a request whose id is unknown carry
  `id: null`.

The `schema` tool accepts three parameter shapes. A no-argument call returns
static expectations for all four competitions in
`database.coverage_contract` version 4, without reading D1.

Each table declares a default (`range`, `expected`, `source`)
that applies to every column, and `columns` lists only exceptions that
deviate from it. A `how_to_read` key in the response explains the encoding.

The `competition` parameter filters `database.competitions`,
`coverage_contract.by_competition` and
`coverage_contract.coaching_contract.by_competition`. It does not change
tables, notes, or join examples. This call also does not read D1.

From AFL-MCP 5.0.0 the `schema` output is about 17% smaller. It opens with
`query_api`, then `database` with `engine`, `competitions`, `notes`,
`tables`, `common_joins` and `coverage_contract` in that order. Each table's
caveats sit in its `tables` entry. The output no longer documents the
internal coach import tables.

The `{"includeObserved":true,"competition":"AFLM","season":2026}` request measures
exactly one competition-season and attaches the result as a sibling
`observed` block beside the static contract. Measurements never mutate
expectations. Row fields use the `rows` unit, PAV uses `table_rows`, and
lineup coverage uses `match_presence`. The server caches successful
measurements for 15 minutes. The server rejects any other combination and
returns a contract error. For example, `includeObserved` requires both
`competition` and `season`.

From AFL-MCP 5.0.0, an argument error names the failing key, for example
`Expected boolean at "includeObserved"` or
`Expected no excess property at "table"`. Contract errors keep their own
text. Every argument error, including contract errors, ends with the usage
hint listing the valid calls.

`GET /mcp/health` reports sync freshness. It returns 503 when no sync occurred
for more than three hours or a recent critical sync error remains unresolved.
A later successful sync clears errors for that competition. Unrelated syncs
and sub-tasks cannot clear them. Fatal errors retain a three-hour window, and
all error records remain available.

Bearer-token admin routes trigger manual syncs and
PAV rebuilds. These routes are `/mcp/admin/sync`, `/mcp/admin/backfill`,
and `/mcp/admin/recalculate-pav`.
Release 3.4.0 added two authenticated operations.

`POST /mcp/admin/backfill-brownlow` is a dry-run-first annual AFLM Brownlow vote
backfill for one or two seasons. It returns bounded aggregate resolution and
six-vote diagnostics before an operator enables writes.
`GET /mcp/admin/status` returns bounded aggregate sync freshness, lease,
integrity, and 24-hour degradation
diagnostics without exposing raw errors or identifiers. Brownlow ingestion,
cron, and manual sync share the same ten-minute operation lease, so they cannot
overlap.
The `/mcp`, `/mcp/health` and `/health` endpoints share a limit of 60 requests
per minute per IP. Admin routes need the bearer token and have no rate limit.

## Explicit Seasons and Reviewed Remediation

Fitzroy 6.0.0 introduces canonical season keys. Production now runs AFL-MCP 4
or later, Tipper 4 or later, and
footyBot 0.12 or later, with compatible readers. Ordinary seasons use keys
such as `2026`. AFLW
season six uses `2022-S6` and season seven uses `2022-S7`. Competition remains a
separate selector.

A bare AFLW `2022` request is ambiguous and fails with the two valid selectors.
Numeric years remain accepted for unambiguous seasons.

Fitzroy's `fetchSeasons(competition)` returns each canonical key, calendar year,
display name and provider season ID. Its CLI exposes the same discovery through
`seasons`. Returned match and statistics records retain numeric calendar years
and include `seasonKey`. Match-ID requests verify membership in the selected
competition and season. Coverage contract v4 uses these explicit selectors.
If provider chronology is unavailable, callers must select a season explicitly.

The database expansion preserves existing season IDs and adds `season_key`,
`display_name` and `season_provider_ids`. The existing AFLW 2022 row represents
season six. The separate schema transition removes competition/year uniqueness
before ingestion can add season seven. Exact-season queries join through
`season_id`. Calendar-year reports must deliberately aggregate both seasons.
Tipper's previous-season PAV for AFLW 2023 comes from season seven.

Authenticated `POST /mcp/admin/refresh-statistics` previews an exact match or
season scope, then accepts its manifest digest and operation ID for bounded
batches that can resume after interruption. Each pass fetches at most 20 due
matches. Recent completed matches refresh hourly through 48 hours, daily through
day 14, and once at day 30. Failed fetches delay retries by up to 24 hours.
Partial responses preserve known values and do not remove participants without
completeness evidence.

Authenticated `POST /mcp/admin/repair-player-identity` requires a verified
identity group and recorded source evidence. Exact-match appearance reassignment
keeps separate people and their historical records distinct. Its preview lists
conflicting appearance values. Unresolved conflicts block application. An
approved digest
binds the repair to the reviewed rows. Changed inputs invalidate it.

Provider crosswalks and retired-ID redirects retain identity history. The
operation rebuilds affected PAV without changing issued prediction archives.
Interrupted repairs retain their public write marker and require explicit
resume.

Authenticated `POST /mcp/admin/recalculate-pav` requires one competition and
canonical season plus a reviewed preview digest. Replacement is atomic and
interrupted operations require explicit resume. The former unbounded
`recalculate-all-pav` route returns HTTP 410. Missing required inputs leave
derived season values null. Cancelled and live matches do not contribute.

Each pass rebuilds at most 20 queued seasons. Remaining derived work retains
the public write marker until explicit recovery finishes it.

`POST /mcp/admin/reconcile-bears` previews the Bears repair with exact match IDs
and a digest. Apply requires that digest, and interrupted repairs resume with
their matching operation marker. Coaching imports use
`POST /mcp/admin/backfill-coaches` and follow the Bears repair.

Native readers check `public_input_revision` before and after reading inputs,
and reject active or stale write markers. Transactional repairs verify lease
ownership before committing. Admin status includes pending identity repairs, PAV
rebuilds, overdue statistics, unresolved weather and active input writes.
It also identifies the operation to resume. An hourly read-only audit rotates
through competition seasons and records up to 100 specific findings per pass.
The GitOps `SYNC_PAUSED` setting suspends scheduled writes during deployment.

Weather observations with missing metrics retry daily even when their source
label is final. After an initial failure and three unsuccessful daily retries,
the stored nulls retain an unavailable diagnostic. Unverified UTC kickoff times
remain unknown. Legacy weather windows may retain a local clock. That alone does
not prove their model window was wrong.

Weather windows measure elapsed hours across daylight-saving changes.
Provider requests use UTC epoch timestamps to distinguish repeated hours.
Legacy local captures keep ambiguous repeated hours unknown. Missing samples
leave the affected metric null. Existing daily retry deadlines remain unchanged.

The legacy weather script only generates review artefacts.
`POST /mcp/admin/retry-weather` previews and queues a targeted retry.

Authenticated `POST /mcp/admin/refresh-weather` previews one reviewed fixture's
context and existing weather. Apply its digest to recompute that exact window.
Interrupted writes require explicit recovery. Fixture and canonical venue
context changes invalidate cached model weather. Provider failures retain
unknown metrics, diagnostics and daily retry deadlines.

Lineups distinguish interchange (`INT`) from substitute (`SUB`) positions.
Migration `0041` corrects legacy interchange flags and preserves genuine
substitute flags.
AFLW season-seven rosters require exact agreement with all 42 recorded
player-team appearances. Other pre-2023 announced-team safeguards remain.

Player `is_retired` remains null without verified source evidence. The
`legacy_is_retired` column preserves imported or defaulted bits but cannot
establish current availability.

Source-backed coaching assignments cover every completed AFLM match from 1990
through 2026.
Issued predictions retain their original inputs and recorded kickoff deadlines.

The January 2022 Fryzigg AFLW snapshot cannot supply season seven, so that source
rejects `2022-S7`.

## Fitzroy Library Reference

The following sections describe the supported fitzroy interface and data sources.

### Available Functions

| Function             | Returns               | Description                                                                                                                                                                   |
| -------------------- | --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `fetchMatches`       | `Match[]`             | Match data with optional `status` filter (Upcoming, Live, Complete, Postponed, Cancelled). Replaces v1's separate `fetchMatchResults` + `fetchFixture`.                       |
| `fetchMatchCoaches`  | `MatchCoachesResult`  | Credited AFLM coaches from 1990, with page completeness                                                                                                                       |
| `fetchPlayerStats`   | `SeasonPlayerStats`   | ~70 per-match statistics per player, wrapped in a `{ stats, failedMatchIds }` envelope: season-wide scrapes surface per-match failures instead of silently dropping them (v3) |
| `fetchLadder`        | `Ladder`              | Standings with wins, losses, percentage                                                                                                                                       |
| `fetchLineup`        | `Lineup[]`            | Named squads for a round                                                                                                                                                      |
| `fetchSquad`         | `Squad`               | Team roster with `season` or `all-time` scope                                                                                                                                 |
| `fetchTeams`         | `Team[]`              | All teams in a competition                                                                                                                                                    |
| `fetchTeamStats`     | `TeamStatsEntry[]`    | Aggregated team-level statistics                                                                                                                                              |
| `fetchPlayerDetails` | `PlayerDetailsResult` | Player rows with failed team names and squad scope                                                                                                                            |
| `fetchAwards`        | `AwardResult`         | Award rows with failed coaches rounds                                                                                                                                         |
| `fetchSeasons`       | `CompetitionSeason[]` | Canonical season keys for a competition code                                                                                                                                  |

Each function returns an `Effect`. The table shows the value that it succeeds
with. The package root also exports the error classes, the source services, and
an Effect schema for each domain model, such as `MatchSchema`.

Raw AFL API and Squiggle wire schemas live in the `fitzroy/schemas` subpath
export, so upstream drift does not force a major release. From fitzroy 7.0.0,
these are Effect schemas instead of Zod schemas.

The package also exports `resolveDefaultSeasonForCompetition(competition)`
in v3.2 and later. It returns an `Effect` that selects the current or most
recent season from the AFL round schedule. Version 3.4 adds the pure
`roundLabel()`, `roundAbbreviation()`, and `roundTypeLabel()` helpers. They
derive R-fitzRoy-style round labels from `Match` fields.

Version 4 makes incomplete results machine-readable. Player details return
`{ players, failedTeams, scope }`, while awards return
`{ awards, failedRounds }`. Season coaches requests retain successful rounds.
Team statistics accept `competition` and use `gamesPlayed: number | null`.

### Common Parameters

Most fetch functions accept a query object with these common parameters:

| Parameter     | Type              | Values or Purpose                                                        |
| ------------- | ----------------- | ------------------------------------------------------------------------ |
| `source`      | `DataSource`      | `"afl-api"`, `"footywire"`, `"afl-tables"`, `"squiggle"`, or `"fryzigg"` |
| `season`      | `SeasonSelector`  | Season year such as `2026`, or a key such as `"2022-S7"`                 |
| `round`       | `number`          | Optional round number                                                    |
| `competition` | `CompetitionCode` | Optional `"AFLM"`, `"AFLW"`, `"VFL"`, or `"VFLW"`                        |
| `team`        | `string`          | Optional team name with fuzzy matching                                   |

### Data Sources

| Source        | Coverage                                    | Best for                                        |
| ------------- | ------------------------------------------- | ----------------------------------------------- |
| `afl-api`     | AFLM 2012+, AFLW 2017+, VFL/VFLW 2021+      | Live scores, official data, multi-competition   |
| `footywire`   | AFLM 2010-present                           | SuperCoach scores, advanced stats               |
| `afl-tables`  | AFLM 1897-present (player/team stats 1965+) | Historical records                              |
| `squiggle`    | AFLM 2012-present                           | Prediction data, third-party analysis           |
| `fryzigg`     | AFLM 2012-2025, AFLW 2017-2022              | Advanced player statistics (RDS format)         |
| `afl-coaches` | AFLM 2006+, AFLW 2018+                      | AFLCA Champion Player votes (via `fetchAwards`) |

Only `afl-api` covers VFL and VFLW. The fryzigg RDS dumps are snapshots. The
AFLM dump has no updates after September 2025. The AFLW dump has no updates
after January 2022. Fitzroy deliberately caps coverage at those seasons.

### Key Types

```typescript
interface Match {
  matchId: string;
  season: number;
  seasonKey?: string;           // "2026", or "2022-S7" for AFLW season seven
  competition: CompetitionCode; // "AFLM" | "AFLW" | "VFL" | "VFLW"
  roundNumber: number;
  roundType: "HomeAndAway" | "Finals";
  roundName: string | null;     // "Round 1", "Opening Round", "Grand Final"
  roundCode: string | null;     // fitzroy's normalised short code
  date: Date;
  venue: string;
  homeTeam: string;
  awayTeam: string;
  homePoints: number | null;    // null for upcoming fixtures
  awayPoints: number | null;
  margin: number | null;
  attendance: number | null;
  weatherTempCelsius: number | null;
  q1Home: QuarterScore | null;
  // ... quarter scores for all 4 quarters, both teams
  // Pre-game upstream statuses (UNCONFIRMED_TEAMS, CONFIRMED_TEAMS,
  // PLACEHOLDER) normalise to "Upcoming"; unknown raw statuses also
  // default to "Upcoming" rather than "Complete" (fitzroy >= 3.0.1).
  status: "Upcoming" | "Live" | "Complete" | "Postponed" | "Cancelled";
  livePeriodStatus: string | null; // afl-api score-level status: LIVE, QTR_TIME, HALF_TIME, 3QTR_TIME, FULL_TIME (raw upstream string)
  // v3.1.0 live-match fields: prefer completedQuarter over livePeriodStatus
  // for break/siren detection (the upstream status strings regressed in 2026)
  matchClockPeriods: ReadonlyArray<MatchClockPeriod> | null;
  completedQuarter: 0 | 1 | 2 | 3 | 4 | null;
  venueLocalDate: string | null; // wall-clock start in the venue's timezone
  venueTimezone: string | null;  // IANA timezone name for the venue
  source: DataSource;
}

interface PlayerStats {
  matchId: string;
  season: number;
  competition: CompetitionCode;
  playerId: string;
  givenName: string;
  surname: string;
  displayName: string;
  team: string;
  kicks: number | null;
  handballs: number | null;
  disposals: number | null;
  marks: number | null;
  goals: number | null;
  tackles: number | null;
  contestedPossessions: number | null;
  totalClearances: number | null;
  // ... ~70 statistical fields
}
```

VFL returns `null` for `goalAssists`, `marksInside50`, and `onePercenters`.
VFLW coverage is best-effort and sparse rather than universally absent: measured
AFL-MCP rows contain values for all three fields.

### Error Handling

From fitzroy 7.0.0, an expected failure is a tagged error in the Effect error
channel. The `Result<T, E>` return type is gone. Handle one kind of failure with
`Effect.catchTag`:

```typescript
import { Effect } from "effect";
import { FitzroyLive, fetchMatches } from "fitzroy";

const program = fetchMatches({ source: "afl-api", season: 2026 }).pipe(
  Effect.catchTag("AflApiError", (error) => {
    console.error("AFL API failed:", error.message);
    return Effect.succeed([]);
  }),
);

const matches = await Effect.runPromise(program.pipe(Effect.provide(FitzroyLive)));
```

An unhandled failure rejects the promise. Effect Schema validates all external
data. An invalid response fails with a `ValidationError`, whose `issues` list
gives the path and message of each problem. An `OutOfRangeError` can carry a
`suggestion` that names a source with coverage.

Successful results can still be incomplete. Check `failedMatchIds`,
`failedTeams`, or `failedRounds` before publishing derived data. Check squad
`scope` before treating a scraped player list as season-specific.

### Cloudflare Workers Compatibility

As of fitzroy 2.3.0, HTML scrapers use `parse5` + `cheerio/slim`, so the
library entry no longer pulls in `node:stream`. A Worker can import fitzroy
without the `nodejs_compat` compatibility flag.

## D1 Database Schema

The `afl-stats` database stores match facts, derived values, provider identities
and operation checkpoints. It covers AFL Men's, AFL Women's, VFL, and VFLW.
Always filter queries by competition.
Join `seasons` to `competitions`, then use `WHERE c.code = ?`. Without
the filter, results silently mix competitions. Teams with the same name in
different competitions have distinct `team_id` values.

### Core Tables

The following tables contain match, weather, prediction, player, and lineup data.

#### `matches`

Each row contains one match. Identity columns include `season_id`,
`round_number`, `round_type`, `date`, `local_time`, and the venue and team IDs.

The nullable `kickoff_at` column records the canonical UTC source instant.
Unknown kickoff times remain null. Prediction deadlines use this column.
Never combine `date` and Melbourne `local_time` to reconstruct a deadline.
The nullable `lineups_observed_at` column records when AFL-MCP first observed
the current validated lineup snapshot.

The `round` column contains a long label such as `Round 1` or `Grand Final`.
The `round_abbreviation` column contains AFL short codes from `OR` through
`GF`. AFLM data before 2015 also uses `EF` and `QF`. Finals round names
without a mapped short form fall back to `F<round_number>`, such as `F25` for
the AFLM 2026 `Wildcard Finals`.

The score columns include
points, margins, attendance, and each quarter's goals and behinds. The `status`
column records the match lifecycle and release 3.7.0 backfilled it for every
historical row. The 38 score-less VFL/VFLW 2021 COVID-era matches read
`Cancelled`. The `live_period_status` column stores the
raw AFL API status for siren detection without inference from null scores.

Release 3.4.0 added nullable `completed_quarter`. The value from 0 through 4 is
the highest completed quarter. Use it together with `status`. AFL-MCP's
five-minute sync does not provide real-time match data. `local_time` is Melbourne
time for every competition, including interstate matches.

Venue-native time is not stored. Release 3.7.0 dropped the legacy
`weather_temp_c` and `weather_type` columns (a frozen fryzigg record, AFLM
2010 through 2025, daily maxima). Use `match_weather` for all weather data.

#### `match_weather`

Each row contains one match and one `kind` (`observed` or `forecast`).
The primary key is `(match_id, kind)`. Metrics cover the three-hour window from
the scheduled start. They include mean temperature, total precipitation, prior
24-hour precipitation, maximum wind speed and gusts, and mean humidity. The
record also includes `source`
(`era5_land+era5` for finalised observations, `historical_forecast` for
the fast post-match write, `best_match` for forecasts) and `fetched_at`.

Forecast rows appear from 7 days out, refresh in place, and are kept
after the observed row lands. Coverage: completed matches 1990+ across
all four competitions (cancelled matches and unplaceable placeholder
venues excluded). Weather data by
[Open-Meteo](https://open-meteo.com/) (CC-BY 4.0).

#### `match_predictions`

Each row contains one current match prediction from Tipper. The primary key
is `match_id`. The Worker replaces eligible rows through a native D1 binding.
The `home_win_prob` and one-decimal `predicted_margin` columns use the home
team's perspective. `model_version` records the complete model identity, and
`generated_at` records publication time. FootyBot and AFL-MCP retain these
existing field meanings.

The nullable `tipper_run_id` links new predictions to their retained capture.
Older rows can have no capture link. A new deployment does not hide predictions
issued by earlier model revisions.

Each match can refresh strictly before its recorded kickoff while it remains
upcoming. A changed schedule cannot reopen a match after its previous deadline.
Fixture identity, venue, or kickoff corrections invalidate current rows while
preserving historical captures. Use `LEFT JOIN` and treat absence as unpublished.

#### Tipper Publication Records

AFL-MCP owns migrations for the shared schema, including these Tipper tables.

| Table                | Purpose                                                 |
| -------------------- | ------------------------------------------------------- |
| `tipper_runs`        | Ordered publication attempts and committed coverage.    |
| `tipper_predictions` | Append-only prediction captures for each run and match. |
| `tipper_game_ids`    | Validated local-to-Squiggle match identities.           |
| `tipper_reports`     | Weekly scoring attempts, observations, and results.     |
| `tipper_status`      | Activation timestamp and scheduler/reporting heartbeat. |

Captures retain fixture identity, UTC kickoff, consumed lineups, and rating
inputs. They also retain full-precision and issued predictions, provisional
status, model revision, and observation/publication timestamps. A capture records
the evidence consumed for an issued prediction, not a complete database snapshot.
The existing Task 41 archive remains separate. Historical or reconstructed rows
are not prospective captures.

#### Historical Prediction Backfills

`match_predictions` contains the 2026 historical backfill alongside real-time
tips. The backfill covers 213 completed AFLM and 31 completed AFLW matches,
using Elo and PAV rebuilt from eligible earlier matches and source matchday
lineups. FootyBot and AFL-MCP read both through the same table.

The `tipping_performance` schema recipe reports completed-match coverage,
correct winners, draws, accuracy excluding draws, and margin MAE.
Backfilled rows retain their actual generation timestamp and have no publication
run link. Migration `0023` removes the temporary reconstruction tables after
consolidating their predictions. Detailed replay evidence remains archived
locally.

#### `player_match_stats`

Each row contains one player and one match. Approximately 70 columns contain
disposals, marks, goals, tackles, contested possessions, clearances, pressure
acts, metres gained, hitouts, fantasy scores, Brownlow votes, and efficiency
metrics. VFL has NULL for `goal_assists`, `marks_inside_fifty`, and
`one_percenters`. VFLW values are best-effort and sparse, with measured
populated rows for all three columns.

#### `player_season_pav`

This table contains Player Approximate Value per season. Columns include
`off_pav`, `mid_pav`, `def_pav`, `total_pav`. One row per player per season
per team. PAV is a composite metric weighting offensive, midfield, and
defensive contributions using the HPN formula. Data is available only for AFLM
(1998+) and AFLW (2017+). VFL and VFLW lack the upstream inputs that the formula
needs.

#### `match_lineups`

This table contains announced team selections. The `is_emergency` and
`is_substitute` columns are flags. Coverage starts with AFLM 2015 and AFLW
`2022-S7`. Earlier AFLW announced teams remain excluded, because season-seven
rosters must agree exactly with recorded player-team appearances. VFL and VFLW
coverage is best-effort from 2023.

AFL-MCP replaces each validated current snapshot atomically and removes omitted
players. Invalid or incomplete source responses preserve the last valid snapshot.
The match's `lineups_observed_at` records when the current snapshot was first
observed. An identical refresh writes nothing. Lineup refreshes
continue for unlocked matches after their round starts, including the final
90 minutes before kickoff.

### Coverage Contract

Release 3.4.0 extended the existing `schema` tool with a typed
`database.coverage_contract`, now at version 4. Static expectations identify source,
review date, range, and expected availability without reading D1. An optional
`includeObserved: true` request must name exactly one `competition` and `season`.
It overlays bounded measurements for stats and weather (`rows`), PAV
(`table_rows`), and lineup match coverage (`match_presence`). Expectations and
observations remain distinct, and zero measured rows do not prove absence.

The server caches successful observations for 15 minutes. Release 3.4.0
still exposed three MCP tools. Release 3.7.0 removed `tools`, leaving two.

### Reference Tables

- The `competitions` table contains `AFLM`, `AFLW`, `VFL`, and `VFLW`.
- The `teams` table has a unique `(name, competition_id)` key. The same name across
  competitions yields distinct rows. Ingestion code normalises legacy names
  and nicknames to canonical names. No alias table exists.
- The `venues` table contains normalised venue names shared across competitions.
  It contains `latitude`, `longitude`, `timezone` (IANA), `roof`
  (`retractable` | `none`: Marvel Stadium is the only retractable roof),
  and `canonical_venue_id` (self-reference resolving sponsor/rename
  aliases, for example Domain Stadium to Subiaco. Join weather through the
  canonical venue).
- The `players` table contains master data and external identifiers.
- The `seasons` table has a unique `(competition_id, season_key)` key. AFLW 2022
  has two rows with the same `year`.
  From AFL-MCP 5.1.0, `is_complete` is 1 when a season has matches and every
  match is `Complete` or `Cancelled`. Scores no longer decide it. AFLM 2015,
  VFL 2021 and VFLW 2021 each contain a cancelled match and now read as
  complete.
- The `sync_log` table contains append-only cron history (`timestamp`, `type`,
  `rows_affected`, `error`) used for freshness checks and backfill audits.
  Successful no-op ticks are not logged, except one recovery row after a
  competition error. The `error` text keeps its first line, without URL query
  strings, up to 500 characters. Hourly ticks remove rows after 90 days.
- The `sync_lease` table contains a single-row mutual-exclusion lock. The lock
  ensures that cron and admin syncs
  cannot overlap (10-minute stale timeout).
- From AFL-MCP 5.0.0, the scheduled sync resumes a public write marker left by
  its own interrupted run on the next tick and logs `sync:recovered`. Other
  interrupted operations still require explicit recovery.
  From AFL-MCP 5.1.0, that recovery also works after a competition's current
  season changes between ticks.

### Common Query Patterns

All queries should join through `competitions` and filter by `c.code`:

```sql
-- AFLW season results with team names
SELECT m.date, ht.name AS home_team, m.home_points,
       at.name AS away_team, m.away_points, m.margin
FROM matches m
JOIN seasons s ON m.season_id = s.id
JOIN competitions c ON s.competition_id = c.id
JOIN teams ht ON m.home_team_id = ht.id
JOIN teams at ON m.away_team_id = at.id
WHERE c.code = 'AFLW' AND s.year = 2025
ORDER BY m.date;

-- Top disposals for an AFLM round
SELECT p.first_name || ' ' || p.surname AS player, t.name AS team,
       pms.disposals, pms.kicks, pms.handballs
FROM player_match_stats pms
JOIN matches m ON pms.match_id = m.id
JOIN seasons s ON m.season_id = s.id
JOIN competitions c ON s.competition_id = c.id
JOIN players p ON pms.player_id = p.id
JOIN teams t ON pms.team_id = t.id
WHERE c.code = 'AFLM' AND s.year = 2026 AND m.round_number = 10
ORDER BY pms.disposals DESC
LIMIT 20;

-- Cross-competition Grand Finals (the round_abbreviation use case)
SELECT c.code, s.year, ht.name AS home, m.home_points,
       at.name AS away, m.away_points
FROM matches m
JOIN seasons s ON m.season_id = s.id
JOIN competitions c ON s.competition_id = c.id
JOIN teams ht ON m.home_team_id = ht.id
JOIN teams at ON m.away_team_id = at.id
WHERE m.round_abbreviation = 'GF'
ORDER BY s.year DESC, c.code;

-- AFLW season PAV leaders
SELECT p.first_name || ' ' || p.surname AS player, t.name AS team,
       pav.total_pav, pav.off_pav, pav.mid_pav, pav.def_pav
FROM player_season_pav pav
JOIN players p ON pav.player_id = p.id
JOIN teams t ON pav.team_id = t.id
JOIN seasons s ON pav.season_id = s.id
JOIN competitions c ON s.competition_id = c.id
WHERE c.code = 'AFLW' AND s.year = 2025
ORDER BY pav.total_pav DESC
LIMIT 20;
```

### Data Freshness

AFL-MCP runs one `*/5 * * * *` cron for all four competitions. The
`shouldRunNow` predicate always permits the top-of-hour run. Other runs require
a match in the previous day or next three days. The same pipeline recalculates
PAV when new AFLM or AFLW player statistics arrive.

From AFL-MCP 5.1.0, each competition syncs its current season and every later
season. The AFL API treats a season as current only after its first match
starts. The later seasons load a new fixture, its lineups and its forecasts
before that match. The `matches` table therefore holds `Upcoming` rows for a
season that has not started. Do not select the latest season with `MAX(year)`
when a query needs results. Filter on `status = 'Complete'` instead.

The cron uses its scheduled time to choose the stages of a pass. A pass that
starts late still runs the hourly statistics, coaching and weather work.

The top-of-hour pipeline also runs a weather stage. It refreshes seven-day
forecasts daily and match-day forecasts hourly. It writes a fast observation
after each match and upgrades the provenance to ERA5 after six days. Each of
those three queries permits 25 fetches in a pass, so a pass can make up to 75.
Failures go to `sync_log`. A local script performed the initial historical
weather backfill.

From AFL-MCP 5.1.0, a failed forecast fetch retries after one hour, then after
2, 4, 8, 16 and 24 hours. A failed observation still retries daily and
becomes unavailable after three retries.

`POST /mcp/admin/backfill` exposes the backfill operation. It accepts either
`competitions`, `fromYear` and `toYear`, or one exact `competition` and
`season`, plus `skipShouldRunNow`. Requests containing the retired `skipPav`
fail validation. A range can cover no more than 30 years.

From AFL-MCP 6.1.0, both forms accept next year's season. Both also accept
`fixturesOnly`, which refreshes fixtures without statistics, lineups or weather.

`GET /mcp/health` reports staleness for monitoring. Release 3.4.0 also added the
annual, dry-run-first `POST /mcp/admin/backfill-brownlow` operation and
aggregate-only `GET /mcp/admin/status`. Both require the existing admin bearer
token.

From AFL-MCP 5.1.0, the status response reports `statisticsDue` for scheduled
matches and `statisticsAwaitingOperator` for operator requests. A backfill
result reports `statsPending`, the matches still queued for statistics.

From AFL-MCP 6.0.0:

- A provider failure in one competition no longer stops the other
  competitions in the same pass.
- A wrong media type on `/mcp` returns HTTP 415 with error `-32600`, not
  `-32700`. Paths under `/mcp/` other than `/mcp`, `/mcp/health` and
  `/mcp/admin/*` return 404.
- An observed `schema` call can name a season the database does not hold, or
  hit a data update in progress. Both now return an `isError` tool result
  instead of a JSON-RPC internal error.
- The `code` tool rejects a sandbox reply over 4 MiB with a "Result too large"
  error.
- Every admin route reports a held lease as HTTP 409
  `{ "error": "operation lease held", "code": "OPERATION_BUSY", "busy": true }`.
  Request validation failures return HTTP 400 with the first problem, and
  every admin body rejects unknown keys.
- An upstream failure during `backfill-coaches` returns HTTP 502 with code
  `SOURCE_UNAVAILABLE` and clears the public write marker.
- A completed match whose statistics keep failing stops retrying at day 37.
  An approved statistics refresh queues it again.
- Live score updates no longer queue a PAV rebuild. A rebuild whose results
  match the stored rows writes nothing.
- The local `backfill-brownlow`, `backfill-lineups` and `refetch-lineups`
  scripts are gone. The authenticated admin routes replace them.

## Tipper: Production Prediction Worker

Tipper forecasts AFLM and AFLW results with one Elo/PAV model. The Worker uses
native D1 through three modules. Prediction rebuilds ratings and calculates tips.
Publication owns input capture, scheduling, deadlines, and atomic writes.
Competition evidence serves and scores recorded predictions.

The production identity is `elo-pav-normal-v1@<full-source-revision>`.
The build embeds the complete source revision. This identity distinguishes the
corrected normal probability calculation from earlier predictions. Model work
happens on branches and lands through reviewed pull requests. The preserved
research revision supports reproduction of the retired CLI and experiments.

Elo starts at 1500, uses K 25 and update home advantage 160, and regresses by
0.1 between seasons. The model retains the incumbent margin-of-victory multiplier.

PAV retains the HPN formulas, zone pool 100, previous-season prior weight 15,
and missing-player default 5. Elo has weight 0.6. PAV uses calibration slope 6.986.
Prediction home advantage is 80, margin multiplier is 0.07, and sigma is 36.

The model clamps standard-normal probabilities to 0.01 through 0.99.
The full-precision margin selects the winner. An exact zero selects home.

For each competition, Elo rebuilds completed matches chronologically, starting
in the 2020 season. PAV preserves cumulative league totals from completed seasons
since 2021.
The rebuild processes player statistics only for the target season and loads
only the immediately previous season's final player PAV as its prior.
Only `Complete` matches with valid final scores update ratings. Live scores,
target-match statistics, and future results cannot enter predictions.
An earlier completed match can inform later unlocked matches in its round.

Both teams need valid announced lineups before PAV contributes. Validation checks
unique players, team ownership, and non-emergency team size. The initial sizes
are 23 for AFLM and 21 for AFLW. Review published 2027 rules before launch.
Otherwise, both lineup contributions are zero and the capture is `provisional`.
Elo retains its 0.6 weight and prediction home advantage.

### Publication and Locks

The existing Worker runs every five minutes. Matches first become eligible
within seven days of kickoff. Predictions refresh daily outside 24 hours,
hourly inside 24 hours, and every five minutes inside 90 minutes.

Each match freezes at its own recorded kickoff. A reschedule can change that
deadline while the previous deadline remains future. Later schedule corrections
cannot reopen it. Missing locked predictions remain missed.

A publication allocates an ordered run before reading a consistent input batch.
It computes the complete currently eligible set for one round. One D1 transaction
appends captures, replaces current predictions, and checks finalisation.
Changed fixtures, elapsed deadlines, incomplete output, and stale overlapping
runs reject the entire batch. Previous committed tips survive rejection.
After an ambiguous response, the publisher reads the original run before retrying.

The guarantee is database admission before the recorded deadline. It cannot
ensure Squiggle has fetched a tip or detect changes not yet synced into D1.
Activation starts prospective coverage and health checks. Old research-era gaps
do not become operational failures.

### HTTP Operations

| Operation                 | Behaviour                                                           |
| ------------------------- | ------------------------------------------------------------------- |
| `GET /tips`               | Stored AFLM tips in the existing Squiggle payload format.           |
| `GET /health`             | Publication, input, and reporting diagnostics.                      |
| `GET /performance?year=Y` | Latest retained AFLM weekly report, coverage, and observation time. |
| `POST /admin/refresh`     | Authenticated publication for one competition, season, and round.   |

`/tips` accepts optional `year` and `round` parameters. Unknown rounds return 404.
Known rounds without a complete valid feed return 503. Responses retain CORS,
issued precision, and the recorded model identity. Download `/tips` to export
the published predictions.

Scheduled work resolves and stores canonical Squiggle identities. Feed requests
make no external fetches. Existing mappings survive upstream outages. Missing
or ambiguous mappings make the feed unavailable while prediction storage for
FootyBot continues. Squiggle delivery remains AFLM-only.

Manual refresh requires the `ADMIN_TOKEN` Worker secret as a bearer token.
The Worker uses the platform's timing-safe comparison. Its request accepts only
competition, season, and round. Manual refresh follows the same publication
locks and cannot change model parameters or historical observation times.

Health checks individual expected matches, capture links, fixture consistency,
freshness, and scheduler heartbeat. Reporting diagnostics expose stale reports
separately. Performance alerts do not fail the deployment health check.

### Retained Weekly Reports

After Monday 22:00 UTC, the Worker scores captures selected at each match's lock.
It preserves the issued winner, precision, and model identity. Reports retain
the result and field observations used for scoring. Failed collection retries
hourly, and the previous successful report remains available with staleness. A
retry that finds nothing new updates the observation time of the previous report
and stores no copy.

Reports include winner accuracy, draws, MAE, log loss, and Brier score.
They retain field ranking, the close-band diagnostic, and paired comparison
against Punters. Field comparisons identify their common match sets and report
missing predictions and field data. The absolute three-tip market-gap threshold
raises an alert after the Worker retains the evidence.

The weekly GitHub workflow checks the stored report and attaches an artefact.
It has no D1 credentials, runs no model, and makes no commits to main.

### Deployment and Recovery

Merging to `main` deploys Tipper, then reads `/health`. AFL-MCP owns the shared
schema, so deploy its migration before a Tipper change that reads it. The
`ADMIN_TOKEN` secret lives on the Worker, and a deploy never needs its value.

Keep the schema additive. To roll back, revert the merge. Recovery must use a
version that understands the recorded locks and captures. Do not restore the
legacy direct writer. Squiggle ingestion agreement and end-to-end acceptance
remain open before the competition launch. Contact and submission require
separate authorization.

## footyBot: Discord Consumer

footyBot is a Discord bot that runs entirely on Cloudflare Workers and
consumes the rest of the ecosystem two ways:

- The `/ask <question>` command uses a manual MCP tool-use loop against
  `https://afl.jackemcpherson.com/mcp`. It routes the question through the
  configured LLM. Production runs `LLM_PROVIDER="gemini"`, which selects
  Gemini 4 Hydrogen (`google/gemini-4-hydrogen`). The same model writes the round
  editorials. `LLM_PROVIDER="anthropic"` selects `claude-sonnet-5-5`, and
  `LLM_PROVIDER="openai"` selects GPT-6 Luna (`openai/gpt-6-luna`), as explicit
  rollback options. An unset `LLM_PROVIDER` selects Anthropic.
  All LLM traffic goes through Cloudflare AI Gateway with Authenticated Gateway
  enabled. Gemini and OpenAI also use the Workers AI binding, and Unified Billing
  covers them. A stored key bills Anthropic usage to Claude Console credits. A
  `/help` command posts usage examples.
- One per-minute cron starts durable Cloudflare Workflows.
  - One Live Match-Day Workflow polls the competitions in the day's fixture
    with round-scoped fetches. It posts QT, HT, 3QT, and FT scoreboards in
    channel order. Five consecutive failed polls raise an ops alert. The
    workflow then errors so the cron restarts it with a fresh engine context.
  - One Round Publication Workflow class runs separate Preview and Review
    instances. Each retries within its Melbourne-time publication window.

Each Round Publication contains exactly two messages. An authoritative factual
post comes first, followed by an AI-written editorial post.

FootyBot prepares and validates both before delivery. It records success only
after Discord confirms both.

Editorial rules:

- Model output cites supplied facts and may omit insignificant matches.
- Optional evidence never blocks a Review.
- Lineups never block a Preview.

All proactive posts use stable Discord delivery identifiers. A Workflow checks
recent channel history before and after sending, so a lost HTTP response does
not create a duplicate. Workflow state owns in-progress delivery. KV retains
the shared fixture cache, `/ask` quotas, cron heartbeat, and final Round
Publication markers.

State lives in a single `STATE` KV namespace. Hono handles the Discord
interaction webhook.

A queue consumer runs the tool-use loop. This lets Discord acknowledge the
interaction within three seconds.

Cron runs update the daily liveness marker. It distinguishes a stopped cron
from a run with no post.

An offline evaluation suite (`bun run eval`) tests `/ask` answer quality for
regressions.

## AFL Domain Essentials

The following sections describe the four supported competitions.

### AFLM Season

AFL Men's (AFLM) has 18 teams. Its season runs from March to September.

Since 2023, each team plays 23 home-and-away matches before the finals series.

### AFLM Opening Round

The Opening Round preceded Round 1 in 2024, 2025 and 2026 only. The AFL
removed it for 2027.

For those three seasons, AFL-MCP stores zero in its round number field. From
2027, the AFLM season starts at Round 1 again. Never assume that a round zero
exists.

AFL Tables numbers the Opening Round as Round 1. From fitzroy 7.0.1, the
library shifts AFL Tables round numbers down by one for 2024 to 2026 only.
Earlier versions shifted any season from 2024 whose first round had fewer
than nine games.

### AFLM Finals Labels

In AFL-MCP, AFLM seasons before 2015 open their finals with `Qualifying Final`
and `Elimination Final`. Seasons from 2015 to 2025 use `Finals Week 1`.

From 2026, the finals open with `Wildcard Finals`, then
`Qualifying & Elimination Finals`. AFLW also uses
`Qualifying & Elimination Finals` from 2026, without a wildcard round.

### AFL Women's

AFL Women's (AFLW) has 18 teams. Its season runs from August to November.

### VFL

VFL is a second-tier men's competition with AFLM-affiliated reserves and
standalone clubs. Examples include Carlton, Collingwood, Box Hill Hawks, Casey
Demons, and Werribee Tigers.

From 2023 to 2025, AFL-MCP stores a `Wildcard` round before the finals. From
2026, that round is part of the finals as `Wildcard Finals`.

### VFLW

VFLW is a Victorian women's second-tier competition with AFLW affiliates and
standalone clubs such as Darebin.

Goals score 6 points, behinds score 1. Total = goals × 6 + behinds.

AFL-MCP stores `matches.local_time` in Melbourne local time for every
competition: AEST (UTC+10) during winter and AEDT (UTC+11) during daylight
saving (October to April). It intentionally discards venue-native time and adds
no venue-time columns. Fitzroy's public `Match` type still exposes
the upstream `venueLocalDate`. AFL-MCP does not persist that field.

Use nullable `matches.kickoff_at` for the canonical UTC instant. Unknown source
times remain unavailable. Local display fields cannot establish deadlines.

Round labels mirror the AFL API and the R fitzRoy package: no
cross-competition normalisation. The `round` column contains the long form,
such as `Round 1`, `Wildcard`, or `Grand Final`. The `round_abbreviation` column
contains consistent AFL short codes. Use it for cross-competition queries.

Some teams have historical aliases. AFL-MCP normalises legacy AFLM names
during ingest (for example `Brisbane Bears` to `Brisbane Lions`, `Footscray` to
`Western Bulldogs`).

## TypeScript Conventions

All AFL data projects follow a shared style guide. Key rules:

### Tooling

Use Bun for package management and script execution. Use Biome for linting and
formatting. Use Vitest for tests and tsc for type checking. Run all scripts with
`bun run <name>`.

### TypeScript Configuration

Use `strict: true`, `noUncheckedIndexedAccess: true`,
`exactOptionalPropertyTypes: true`, `noUnusedLocals: true`,
`noUnusedParameters: true`. Target ES2022 with bundler module resolution.

### Biome Rules

Use `noExplicitAny: error`. Use `unknown` and narrow with Zod. Set
`noDefaultExport: error`, except for Worker entry points and `*.config.ts`. Set
`useConst: error`. Use two-space indentation, a 100-character line width, and
organised imports.

### Patterns

Validate external data with Zod at boundaries. Trust types
internally. Use `Result<T, E>` for expected failures. Prefer functional
transforms (`.filter().map().sort()`) over mutation. Use `Promise.all` for
concurrent fetches. Types first: define domain types before implementation.

Do not use `enum`. Use union types, such as
`type RoundType = "HomeAndAway" | "Finals"`. Do not use `any`. Use `unknown` and
narrow the value. Use only Web Standard APIs in library code, such as `fetch`,
`Request`, `Response`, `URL`, and `crypto`. Do not use Bun-specific or
Node.js-specific APIs.

### Naming

Use camelCase for variables and functions, PascalCase for types and interfaces,
SCREAMING_SNAKE for true constants, kebab-case for file names. Abbreviations as
words: `AflApi` not `AFLApi`.

For the complete conventions, read
<https://jackemcpherson.com/docs/typescript-style-guide.md>.

## Starting a New Project

```bash
# Scaffold
mkdir my-afl-project && cd my-afl-project
bun init -y
bun add fitzroy zod
bun add -d @biomejs/biome typescript vitest

# Initialise tooling
bunx @biomejs/biome init
```

Set up `tsconfig.json`:

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "target": "ES2022",
    "module": "ES2022",
    "moduleResolution": "bundler",
    "noUncheckedIndexedAccess": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "exactOptionalPropertyTypes": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true
  }
}
```

Add scripts to `package.json`:

```json
{
  "scripts": {
    "dev": "bun run src/index.ts",
    "test": "vitest",
    "check": "biome check .",
    "format": "biome format --write .",
    "typecheck": "tsc --noEmit"
  }
}
```

Recommended project structure:

```text
src/
  types.ts        # Domain types: define first
  index.ts        # Entry point
  lib/            # Shared utilities
  transforms/     # Pure data transformations
test/
  fixtures/       # Snapshot data for tests
biome.json
tsconfig.json
package.json
```

For Cloudflare Workers projects, add `hono` (web framework), `drizzle-orm`
(database ORM), and `wrangler` (dev server + deploy CLI). See the full style
guide for Hono routing, Drizzle schema, and Workers deployment patterns.

## Match Coaching Release

fitzroy 5.0.0 adds opt-in `fetchMatchCoaches` for AFLM from 1990, with
AFL Tables as the default source. Ordinary match requests remain unchanged.
Assignments retain the credited club, provider coach and match keys, scores,
date and evidence URLs. Unknown credit remains absent.

Requests may fetch up to five profile pages using `batch.limit` and an opaque `batch.cursor`.
Completeness metadata distinguishes a finished page batch from a season.
FootyWire season-wide coaching remains unsupported.

Version 5 separates Brisbane Bears from Brisbane Lions. Existing consumers
must review historical joins and stored mappings before ingesting these rows.
Fitzroy remains separate. Downstream consumers own any rating continuity.

AFL-MCP 3.8.0 adds canonical `match_coaches`, retained source observations,
verified coach mappings, authenticated coaching operations with checkpoints,
and `public_input_revision` for consistent native snapshots. Historical repair
and backfill remain separate operator actions after deployment.

The migration cleanup follows two reviewed GitOps stages. Version 3.8.1 adds
guarded adoption. Version 3.8.2 installs the verified `0027_baseline.sql`.
Fresh databases receive
schema and reference seeds, including venue coordinates and canonical aliases.
Existing databases retain their rows and IDs and skip the adopted baseline.
CI checks schema parity and both real D1 migration paths.

Each fitzroy release has npm provenance and verified package contents. It
includes Linux x64, Linux ARM64 and macOS ARM64 binaries. AFL-MCP deployment
verification covers the pinned Worker, required bindings, cron, health,
production schema parity, integrity counts and native coaching reads.

Read the [fitzroy 5 migration guide](https://github.com/jackemcpherson/fitzRoy-ts/blob/v5.0.0/docs/migration-v5.md)
and [AFL-MCP operator guide](https://github.com/jackemcpherson/AFL-MCP/blob/main/docs/coaching-release-operations.md)
before historical writes. The
[pre-baseline tag](https://github.com/jackemcpherson/AFL-MCP/tree/migrations-pre-baseline/src/db/migrations)
retains incident repairs and old migration references. AFL ELO deployment
remains a separate task.
