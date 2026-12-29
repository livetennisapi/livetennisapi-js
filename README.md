<div align="center">

<img src="https://raw.githubusercontent.com/livetennisapi/.github/main/profile/banner.jpg" alt="Live Tennis API" width="640">

# livetennisapi

**Official JavaScript / TypeScript client for the [Live Tennis API](https://livetennisapi.com).**

Real-time tennis scores, players, rankings, match-winner market prices and model
win-probability — for ATP, WTA, Challenger, ITF and juniors, over REST and WebSocket.

[![CI](https://github.com/livetennisapi/livetennisapi-js/actions/workflows/ci.yml/badge.svg)](https://github.com/livetennisapi/livetennisapi-js/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/livetennisapi.svg)](https://www.npmjs.com/package/livetennisapi)
[![types](https://img.shields.io/npm/types/livetennisapi.svg)](https://www.npmjs.com/package/livetennisapi)
[![license](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

[**Documentation**](https://docs.livetennisapi.com) · [**Get a free API key**](https://livetennisapi.com/subscribe/free)

</div>

---

## Install

```bash
npm install livetennisapi
```

**Zero runtime dependencies.** Uses the platform `fetch` and `WebSocket`, so it runs
unchanged on Node 18+, Deno, Bun, Cloudflare Workers and the browser.

**CORS is enabled** on the API (`Access-Control-Allow-Origin: *`), so browser calls
work directly. Caveat: a FREE key in browser code is acceptable; a **paid key never
is** — anyone can read it from the page. Keep paid keys server-side.

## Use

```ts
import { LiveTennisAPI } from 'livetennisapi';

const client = new LiveTennisAPI({ apiKey: 'twjp_…' });   // or $LIVETENNISAPI_KEY

const { data } = await client.listMatches({ status: 'live' });
for (const match of data) {
  console.log(match.tournament, match.players?.p1?.name, 'vs', match.players?.p2?.name);
}
```

Fully typed — every response, every option, every error.

## Command line

No install needed:

```console
$ npx livetennisapi live
live matches (3)
ID     Tournament       Rd   Players             Score
18953  ATP Wimbledon    R16  *Alcaraz / Sinner   6-4 3-6 2-1 (40-30)

$ npx livetennisapi match 18953
$ npx livetennisapi players djokovic
$ npx livetennisapi watch --match 18953
```

## Live score feed (ULTRA)

Two streamers, same score data, different transports:

- **`PushStream`** — the high-fan-out push feed, **recommended for continuous /
  production streaming**: no shared connection ceiling, built for scale. Score
  frames — plus, with `points: true`, the live point feed with built-in REST
  resume, and, with `signals: true`, the signal events (break points and
  model/market divergence).
- **`LiveScoreStream`** — the native `/ws` feed. One plain WebSocket, but it
  rides shared, capacity-capped infrastructure — keep it for short-lived
  tooling and prefer `PushStream` for anything long-running.

### Push streamer (`PushStream`) — start here

The push feed rides a high-fan-out push endpoint (Centrifugo). The tiny
protocol subset is built into this package, so **no extra dependency** and the
same ergonomics as the native streamer:

```ts
import { PushStream } from 'livetennisapi';

const stream = new PushStream({ apiKey: 'twjp_…' });          // every live match
// …or follow specific matches: new PushStream({ apiKey, matches: [18953] })

for await (const update of stream) {
  if (update.type === 'score') console.log(update.match_id, update.score?.sets);
}
```

Score frames nest their payload under `.score` — the same object the REST
score reads return: `{ type: 'score', match_id, model, score: { sets, games,
points, server, is_tiebreak, sequence, timestamp, win_probability_p1, danger } }`.
A `null` model field means the model had no output for that state, not a
missing feature. Score frames are complete-state and best-effort: a missed
frame self-corrects on the next one, so there is nothing to replay. The stream
mints a short-lived token via `getWsToken()` before every connection (a fresh
one on every reconnect), reconnects with exponential backoff, and
re-subscribes — and throws the SDK's normal errors instead of retrying a bad
key, an insufficient tier (`UpgradeRequired`, the feed is ULTRA) or a
disabled feed. An invalid connect token (the server closes the socket with
code 3500/3501, never a reply error) surfaces as `Unauthorized` — not an
endless reconnect — and a silently-dead connection is torn down and
re-established when the server's advertised ping cadence (~25s) goes quiet
for ~2 intervals.

Frames are dispatched by their `type`, so a new frame kind published on a
subscribed channel arrives without a client update. New channel *families* do
need naming: the point feed lives on its own channels (`point:match:{id}` /
`point:slate`) — pass `points: true` (the point-feed section below) — and the
signal families on theirs (`signal:match:{id}` / `signal:slate`) — pass
`signals: true` (the "Signal events" section below). Both are subscribed from the `/ws-token`
mint's **own advertised vocabulary**, never guessed; the `channels: […]`
option remains the verbatim escape hatch for families newer than this SDK.

#### Score first: two frames per state (since 2026-10-23)

The model fields on a score (`win_probability_p1`, `danger`,
`win_probability_p1_model`, `win_probability_meta`) come from a model run that
starts after we accept the state — 262 ms at the median, 790 ms at p90. The
push feed no longer waits for it. Each accepted state leaves twice, and every
`score` frame carries `model` beside `score`: `'pending'` the instant the state
is accepted (the four model keys present and `null`), then `'ready'` once the
model run finished (the values). When the model finishes first the state goes
out once, as `'ready'`. Both frames carry the same `score.sequence`, so:

- **Dedup on `(match_id, score.sequence, model)`.** For one `sequence` the
  `pending` frame always precedes the `ready` frame, and each appears at most
  once.
- **Apply a frame to the `sequence` it names.** A `ready` frame can arrive
  after the `pending` frame of a *later* `sequence` when two states were
  accepted inside one model run; take the model values from the `ready` frame
  of that sequence.
- **A frame with no `model` at all is `ready`** — an older server, the feature
  switched off on our side. `scoreModelState(frame)` applies that rule.

```ts
import { PushStream, scoreModelState } from 'livetennisapi';

const seen = new Set<string>();
for await (const frame of new PushStream({ apiKey: 'twjp_…' })) {
  if (frame.type !== 'score') continue;
  const key = `${frame.match_id}:${frame.score?.sequence}:${scoreModelState(frame)}`;
  if (seen.has(key)) continue;
  seen.add(key);
  if (scoreModelState(frame) === 'ready') console.log(frame.score?.win_probability_p1);
}
```

**If you do not use the model fields**, pass `modelFields: false`. The token is
minted with `?model_fields=off`, the mint names the score-only channels
(`match:{match_id}:score_only` / `slate:score_only`) and the stream subscribes
those: each state is one frame, `model: 'off'`, with the four model keys left
out — nothing waits on the model and there is no second frame.

```ts
const stream = new PushStream({ apiKey: 'twjp_…', modelFields: false });
```

Bringing your own Centrifugo-protocol client instead? Mint the raw token
yourself:

```ts
const { token, ws_url, channels } = await client.getWsToken();
// channels.slate === 'slate:all', channels.match === 'match:{match_id}'
// Mint a fresh token on every reconnect — never reuse one.

// Score-only: the mint names the score-only pair and echoes model_fields: 'off'.
const scoreOnly = await client.getWsToken({ model_fields: 'off' });
// scoreOnly.channels.slate === 'slate:score_only'
```

### Native streamer (`LiveScoreStream`)

The native `/ws` feed carries the same score frames over one plain WebSocket —
but it is shared, capacity-capped infrastructure (a concurrent-connection
ceiling per key and per server), so keep it for short-lived tooling:

```ts
import { LiveScoreStream } from 'livetennisapi';

const stream = new LiveScoreStream({ apiKey: 'twjp_…' });

for await (const update of stream) {
  if (update.type === 'score') console.log(update.match_id, update.score?.sets);
}
```

Reconnects with exponential backoff and re-subscribes automatically. Heartbeats are
consumed internally, so you only see real score changes. It deliberately does **not**
reconnect on a bad key or insufficient tier — those throw immediately instead of
retrying forever.

Since 2026-10-23 its `score` frames carry the push feed's `model` field too.
This socket sends a state once, with the model fields on it, so the value is
`'ready'`. Pass `modelFields: false` to add `"model_fields": false` to the
subscribe message: every frame then leaves the four model keys out and says
`model: 'off'`.

> On Node 22+ the global `WebSocket` is used. On Node 18–20, `npm install ws`.

### Signal events: break points and divergence

Signals are derived events, delivered the moment they occur. On the native
feed, opt in with `signals: ['break_point']`: the stream yields a `BreakPoint`
the moment a break point arises and a `BreakPointResult` when it resolves,
alongside the usual `ScoreUpdate` — narrow on `frame.type`:

```ts
import { LiveScoreStream } from 'livetennisapi';

const stream = new LiveScoreStream({ apiKey: 'twjp_…', signals: ['break_point'] });

for await (const frame of stream) {
  if (frame.type === 'break_point') {
    console.log(`BREAK POINT on ${frame.match_id}: p${frame.returner} has ${frame.break_points}`);
  } else if (frame.type === 'break_point_result') {
    console.log(`  -> ${frame.outcome} (p1 win prob now ${frame.win_probability_p1_after})`);
  } else if (frame.type === 'score') {
    console.log(frame.match_id, frame.score?.sets);
  }
}
```

On the push feed, pass `signals: true`: the stream subscribes the signal
channels (`signal:match:{id}` per requested match, or the signal slate) from
the mint's own advertised vocabulary — an unadvertised vocabulary means the
server's signal feed is off and throws `ServiceUnavailable`, never a silent
empty feed. The frames are the same events, verbatim: `break_point`,
`break_point_result`, and — where the server's divergence flag is on —
`divergence` (a `Divergence`: the model and the match-winner market
disagreeing beyond the server's threshold, `direction` naming the side the
model rates above the market).

```ts
const stream = new PushStream({ apiKey: 'twjp_…', signals: true });

for await (const frame of stream) {
  if (frame.type === 'break_point') console.log('break point on', frame.match_id);
  else if (frame.type === 'divergence') console.log(frame.match_id, frame.gap, frame.direction);
}
```

Signals are events with no replay and no `seq`: a subscriber that joins
mid-break-point does not receive the onset (a fresh **native** connection
does re-announce in-progress break points; the push channels do not), and
there is no resume machinery for them — unlike points, a missed signal is
not recoverable over REST.

With no `signals` either stream behaves exactly as before — score frames only.
Both the feeds and their fields are ULTRA-only. A runnable example lives in
[`livetennisapi-starter-node`](https://github.com/livetennisapi/livetennisapi-starter-node).

### The live point feed (ULTRA, server-gated)

One frame per committed point: `{ type: 'point', match_id, point, pbp_coverage,
quality }` — the point nested under `.point`, exactly as score frames nest
theirs under `.score`. Its spine is `point.seq`: per-match, monotonic and
**gapless** (`1..N`), which makes it the dedup key and the resume cursor in one
field. Unlike score frames, point frames are **not** complete-state — each one
is a distinct event, so a missed frame is a missed point. The gapless `seq` is
what lets you detect that, and what the SDK's resume machinery repairs.

The feed is **server-gated on top of ULTRA**: points are served only where the
server's point gate is on and the plan includes points. The REST endpoint
answers `400 points_disabled` and the `/ws-token` mint simply does not
advertise the point channels — both are the server's honest refusal, and this
SDK surfaces them as such (`BadRequest` with `errorCode: 'points_disabled'`,
`ServiceUnavailable` from `PushStream`) instead of retrying a closed door.

Over REST — one page of committed points (at most 500), or the iterator that
follows the server's own cursor across pages:

```ts
const page = await client.getMatchPoints(18953);               // PointsPage
// resume exactly after a point you already hold:
const delta = await client.getMatchPoints(18953, { after_seq: 120 });

for await (const point of client.iterateMatchPoints(18953)) {  // LivePoint
  console.log(point.seq, point.winner, point.score);
}
```

On the native feed, opt in with `signals: ['points']` and narrow on
`frame.type === 'point'`, alongside score (and break-point) frames.

On the push feed, pass `points: true`: the stream subscribes the point
channels from the mint's **own advertised vocabulary** (`point:match:{id}` per
requested match, or the point slate), and adds what an event feed needs —
`pointsResume` (default on) keeps a per-match `seq` cursor that survives
reconnects, catches up over REST on every (re)connect (replayed points arrive
before any live frame), drops duplicates, and repairs a mid-stream gap over
REST *before* yielding the frame that revealed it (`onGap(matchId,
expectedSeq, gotSeq)` observes the repair). Set `pointsResume: false` to take
the raw frames with no REST traffic.

```ts
const stream = new PushStream({
  apiKey: 'twjp_…',
  matches: [18953],
  points: true,
  onGap: (id, expected, got) => console.warn(`gap on ${id}: ${expected}…${got - 1}`),
});
for await (const frame of stream) {
  if (frame.type === 'point') console.log(frame.point?.seq, frame.point?.winner);
}
```

**Slate caveat:** cursors exist per match, so on the point slate a reconnect
catches up only matches the stream had already seen before the drop; a match
that went live entirely inside the outage back-fills (from `seq` 1) when its
first live frame arrives. Follow specific `matches` when that matters.

Read the page honestly: `pbp_coverage: 'game'` rows are game-grain commits —
the feed's floor where per-point data never existed upstream — and an absent
`covers_from_start` means "not stated" (an older server), never "no".

## Tiers

| | FREE | BASIC | PRO | ULTRA |
|---|:--:|:--:|:--:|:--:|
| `listMatches` `getMatch` `getMatchScore` | ✅ | ✅ | ✅ | ✅ |
| `searchPlayers` `getPlayer` `listFixtures` | ✅ | ✅ | ✅ | ✅ |
| `listTournaments` `getTournament` | ✅ | ✅ | ✅ | ✅ |
| `listCompletedMatches` `getMatchTape` (history) `getHistoryCoverage` | — | ✅¹ | ✅ | ✅ |
| `listArchiveMatches` `getArchiveMatch` `listArchivePlayers` `getArchiveCareer` `getH2H` (results archive · head-to-head) | — | ✅¹ | ✅ | ✅ |
| `listMatchEvents` `listMarkets` `getMarketPrices` | — | — | —⁴ | ✅ |
| `listRankings` (rank-ordered listing) | — | — | —⁴ | ✅ |
| `getPlayerStats` (W/L and set-based record; `serve_return` needs ULTRA) | — | — | —⁴ | ✅ |
| `listHistoryPackages` `getHistoryPackage` (bulk downloads)² | — | — | —⁴ | ✅ |
| `listRankings` (per-player as-of records) | — | — | — | ✅ |
| `getMatchStatistics` (in-play statistics) | — | — | — | ✅ |
| `listRallyMatches` `getRallyMatch` `getMatchRally` `getChartingPlayer` `getChartingMatch` (shot-by-shot) | — | — | — | ✅ |
| `getMatchAnalysis`, `win_probability_p1` / `danger`, `LiveScoreStream` `PushStream` `getWsToken` (streaming) | — | — | — | ✅ |
| `getMatchPoints` `iterateMatchPoints`, the `points` signal / option (live point feed) | — | — | — | ✅³ |

¹ Also unlocked by any History plan, which works on top of a FREE key.
² A package subscription also includes these. Even then, `kind: 'rally' | 'rankings'`
packages and the `year` archive listing need ULTRA.
³ Server-gated on top of ULTRA: served only where the point gate is on and the
plan includes points — the refusal is `points_disabled` / an unadvertised
point-channel vocabulary, and this SDK never retries it.
⁴ ULTRA since 30 December 2026. A Pro subscription that was active when the change took effect keeps these while it runs.

PRO is the BASIC data with 10,000 calls a day and 300 a minute.

## Quotas

| Tier | Requests/min | Requests/day | Price |
|---|--:|--:|--:|
| FREE | 30 | 100 | $0 |
| BASIC | 60 | 1,000 | $9.99/mo |
| PRO | 300 | 10,000 | $29.99/mo |
| ULTRA | 600 | 500,000 | $99.99/mo |

At 100/day, a free key polling faster than every ~15 minutes will spend its
allowance before the day ends. Live scores pushed to a site or app belong on
ULTRA, which carries the streaming feeds. Every response carries
`X-RateLimit-Limit` / `-Remaining` / `-Reset` headers; a 429
carries `Retry-After`, and the client retries those for you (per-minute 429s
only — see below).

Calling above your tier throws `UpgradeRequired`. Its `requiredTier` is the plan
the API's answer names in `upgrade_tier`. When the answer names none, the message
says "a higher plan". `requiredTier` is then this client's guess from the path,
and `requiredTierGuessed` is true:

```ts
import { UpgradeRequired } from 'livetennisapi';

try {
  await client.getMatchAnalysis(18953);
} catch (err) {
  if (err instanceof UpgradeRequired) console.log(err.requiredTier); // 'ULTRA'
}
```

## Errors

| Class | When |
|---|---|
| `Unauthorized` | 401 — key missing, unknown, or disabled |
| `UpgradeRequired` | 403 — valid key, tier too low (has `.requiredTier`) |
| `NotFound` | 404 — no such resource, or no data yet |
| `RateLimited` | 429 — has `.retryAfter` (seconds); a **daily** 429 also has `.resetsAt`, the absolute ISO instant the allowance returns |
| `AbuseThrottled` | 429 `abuse_throttled` — a ~24h block for chronic over-cap use; has `.retryAtEpoch`. Fix the retry loop |
| `ServerError` / `ServiceUnavailable` | 5xx |
| `APIConnectionError` / `APITimeoutError` | never reached the API, or the reply broke off or did not finish within `timeout` |

All extend `LiveTennisAPIError` (`AbuseThrottled` extends `RateLimited`, so an
existing `catch` keeps working).

Requests retry on **per-minute 429, 5xx, connection errors and timeouts**, up
to `maxRetries` times. A 429 or 5xx waits for its `Retry-After` when it has one.
Otherwise the wait grows exponentially, with jitter. Other 4xx are never
retried. A bad key or an unentitled tier cannot start working, and retrying
only burns rate limit. Nor are the two 429s retrying cannot fix: a daily 429
(nothing lifts before `.resetsAt`) and `abuse_throttled` (the block that
counting retries earned).

## The results archive (1968–2022) and head-to-head

Two halves, one product: the **results archive** — a licensed corpus of
completed-match results, ATP and WTA, main draws, qualifying and the
ITF/futures tiers, 1968 through 2022 — and the **point-by-point tape
(2023→now)** behind `listCompletedMatches`. The archive ends exactly where the
tape begins, so no match is ever served from two datasets.

```ts
// Winner/loser-shaped results with ranks and seeds AT THE TIME of the match.
const { data } = await client.listArchiveMatches({ tour: 'atp', name: 'borg', round: 'F' });

// Cross-era head-to-head — archive + our own completed matches, in one call.
const h2h = await client.getH2H('federer', 'nadal');
console.log(h2h.totals, h2h.by_surface);

// Career aggregates: W-L by surface/level/year, titles, summed serve stats.
const career = await client.getArchiveCareer('borg');
```

Three things worth knowing before you lean on it:

- **`event_date` is the tournament START date** — per-match dates do not exist
  in this era's records, and none are invented.
- **Names are the keys** for `getH2H` and `getArchiveCareer` (archive people
  have no roster ids). A fragment matching more than one player is refused
  with a `400 ambiguous_name` carrying the candidate list in
  `err.body.candidates` — disambiguate and retry.
- **`meetings[].winner` in an H2H is 1|2 of your request** (`p1`/`p2` as you
  passed them), not of the underlying match row.

## The tape, statistics, rankings and shot-by-shot data

Everything the 1.4.0 surface adds, in one place:

```ts
// The point-by-point tape for one match — works on a LIVE match too. BASIC.
// sequence: 'clean' collapses corrections to one row per score state and is
// the only sequence that carries point_winner. Check meta.coverage before
// backtesting; tiebreaks holds per-set tiebreak final scores.
const tape = await client.getMatchTape(18953, { sequence: 'clean' });

// In-play statistics — aces, serve split, hold/break %, break points. ULTRA.
// Two families: derived (from the tape) and measured (counted upstream).
// Absent measured fields are omitted, never zero-filled.
const stats = await client.getMatchStatistics(18953);

// Point-in-time rankings. ULTRA. Listing mode: the full published table for
// one system. Per-player mode: the record in force at as_of.
// Rows carry previous_rank (ATP/WTA) for week-on-week movement.
const table = await client.listRankings({ system: 'atp', limit: 100 });
const asOf = await client.listRankings({ player: 925, as_of: '2026-07-01' });

// Our surface-aware Elo rating rides the same endpoint as system: 'elo'.
// It is NEVER implied — omitting `system` returns published rankings only —
// and its leaderboard requires `tour` (ratings are computed per tour).
// surface / archive_player / min_matches / activity_weeks shape the board.
const elo = await client.listRankings({ system: 'elo', tour: 'atp', surface: 'clay' });

// Shot-by-shot rally construction (charting corpus). ULTRA.
// Its own id space, reaching back decades; getMatchRally() resolves OUR
// match ids and 404s with errorCode 'not_charted' when nobody charted it.
const charted = await client.listRallyMatches({ player: 'sampras' });
const rally = await client.getRallyMatch(charted.data[0]!.rally_match_id!);

// Career serve/return/clutch aggregate for one charted player. ULTRA.
const profile = await client.getChartingPlayer('graf', { gender: 'women' });

// Bulk packages, whole months of tape as JSONL/CSV. ULTRA, or a package
// subscription. With a package subscription, kind: 'rally' | 'rankings' and
// the ?year= listing still need ULTRA.
const packages = await client.listHistoryPackages();
const manifest = await client.getHistoryPackage('2026-07');
```

## Singles vs doubles, and the coverage table

Every match carries `draw`: `'singles'`, `'doubles'`, or null — and the null
is an answer, not a gap. Team ties and team exhibitions never state which
discipline a rubber was, so those matches carry a null draw rather than a
guess (`is_doubles` remains, but cannot say "unknown"). The same word filters
`listMatches()`, `listCompletedMatches()`, `listTournaments()` and
`listFixtures()`; a null-draw row matches NEITHER filter value, so filtering
by `singles` and then by `doubles` is not everything.

```ts
const page = await client.listCompletedMatches({ tour: 'itf', draw: 'singles' });

const cov = await client.getHistoryCoverage();   // BASIC, or any History plan
console.log(cov.as_of, cov.totals);
for (const [name, bucket] of Object.entries(cov.buckets ?? {})) {
  console.log(name, bucket.point_complete, 'of', bucket.completed);
}
```

`getHistoryCoverage()` states, per `tour_draw` bucket (`atp_singles`,
`itf_doubles`, …), how many completed matches we hold, how many carry any
tape, how many have a complete point-by-point tape available, and how many a
default read serves complete. As of 2026-08-18 the totals were: 174,393
completed matches; 171,808 (98.5%) with a tape; 91,318 (52.4%) with a
complete tape available — of which 81,196 (46.6% of completed) were served
complete on a default read. The buckets are why the draw split exists: on the
same date ITF **singles** was 51.1% point-complete while ITF **doubles** was
3.5% — a single `itf` number would have hidden both. The table is a built
artifact (`as_of` stamps the build): a 503 `coverage_unavailable` means it is
not built yet, not that coverage is zero.

## Pagination

`limit` defaults to 50; the API rejects anything above 200. To walk everything —
`paginate()` clamps the page size for you:

```ts
for await (const player of client.paginate((p) => client.searchPlayers('nadal', p))) {
  console.log(player.name);
}
```

## Forward compatibility

The API ships **additive changes within `v1`**, so every response type carries an
index signature. A field added server-side is readable immediately, without
upgrading this package and without a type error:

```ts
const match = await client.getMatch(18953);
match.some_new_field;   // readable — typed as `unknown`
```

## The score shape (read this one)

`games` is **player-major**, not set-major:

```ts
score.games   // [[6, 3, 2], [4, 6, 1]]  ->  6-4, 3-6, 2-1
              //  ^p1 per set  ^p2 per set
score.sets    // [1, 1]
score.server  // 1 | 2
```

Indexing it the other way is the most common mistake made against this API, so
there are helpers:

```ts
import { gamesForSet, formatScore } from 'livetennisapi';

gamesForSet(score, 0);   // [6, 4]
formatScore(score);      // '6-4 3-6 2-1 (40-30)'
```

## Authentication

Keys are `twjp_…` strings. The client sends `Authorization: Bearer <key>` by
default — the preferred form — or `X-API-Key` with `authHeader: 'x-api-key'`.
The native WebSocket feed authenticates with `?token=<key>` on the handshake,
because the browser WebSocket API cannot set headers; over TLS it is encrypted
in transit. The push feed (`PushStream`) never puts the key on the socket at
all — it authenticates with a short-lived token minted over REST. Only
`health()` needs no key.

## Configuration

```ts
new LiveTennisAPI({
  apiKey: 'twjp_…',       // or $LIVETENNISAPI_KEY
  baseUrl: undefined,      // or $LIVETENNISAPI_BASE_URL
  timeout: 30_000,        // ms per attempt, headers and body
  maxRetries: 2,
  authHeader: 'bearer',   // or 'x-api-key'
  fetch: undefined,       // inject a custom fetch
});
```

## Contributing

Issues and pull requests welcome at
[livetennisapi/livetennisapi-js](https://github.com/livetennisapi/livetennisapi-js).

```bash
npm install
npm run test:unit                     # unit tests, offline
LIVETENNISAPI_KEY=twjp_… npm run test:contract   # verify against the live API
```

The contract tests assert the live API's real responses match these types. If the
API and the [spec](https://github.com/livetennisapi/openapi) disagree, that's a bug
worth reporting.

## Related

Everything in the Live Tennis API developer surface:

| | Install | Source | Package |
|---|---|---|---|
| Python client | `pip install livetennisapi` | [repo](https://github.com/livetennisapi/livetennisapi-python) | [package](https://pypi.org/project/livetennisapi/) |
| JavaScript / TypeScript client **(this repo)** | `npm install livetennisapi` | — | [package](https://www.npmjs.com/package/livetennisapi) |
| MCP server for LLM agents | `npx livetennisapi-mcp` | [repo](https://github.com/livetennisapi/livetennisapi-mcp) | [package](https://www.npmjs.com/package/livetennisapi-mcp) |
| Vercel AI SDK tools | `npm install livetennisapi-ai` | [repo](https://github.com/livetennisapi/livetennisapi-ai) | — |
| Break-point starter — Python | — | [repo](https://github.com/livetennisapi/livetennisapi-starter-python) | — |
| Break-point starter — Node | — | [repo](https://github.com/livetennisapi/livetennisapi-starter-node) | — |
| Break-point starter — Go | — | [repo](https://github.com/livetennisapi/livetennisapi-starter-go) | — |
| Live scores web page starter | — | [repo](https://github.com/livetennisapi/livetennisapi-starter-web) | — |

- **API reference** — <https://docs.livetennisapi.com> ([plain-HTML version](https://docs.livetennisapi.com/reference.html), no JavaScript required)
- **OpenAPI 3.1 specification** — [livetennisapi/openapi](https://github.com/livetennisapi/openapi)
- **Get a free API key** — <https://livetennisapi.com/subscribe/free>
- **Products** — <https://livetennisapi.com/products>
- **Website and plans** — <https://livetennisapi.com>
- **Discord** — <https://discord.gg/f8WUZHgDm6>
- **GitHub org** — <https://github.com/livetennisapi>

## Affiliate program

Know developers who need tennis data? The [affiliate program](https://affiliates.livetennisapi.com/program) pays 51% recurring commission for the life of every referred subscription — 30-day cookie, and the people you refer get 10% off.

## Licence

MIT — see [LICENSE](LICENSE). Use of the API service is governed by the
[Terms of Service](https://livetennisapi.com/terms).
