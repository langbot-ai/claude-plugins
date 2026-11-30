---
name: langbot
description: Use whenever the user talks about prediction markets, Kalshi, Polymarket, trading bots, "what can I do with Langbot", finding or testing a trading strategy, paper trading, or running a bot with real money. Walks the user from an idea to a strategy tested on recorded markets with real fees and latency, to a bot on paper, to a bot on their own Kalshi account — without them having to understand data streams.
---

# Langbot: find a strategy, test it, run it

Langbot records everything that moves prediction markets on one clock: every Kalshi and Polymarket
market's prices and order books, what was said on live calls and broadcasts, official releases and
live game scores. On top of that record it has a simulator that replays a past event against the
order books exactly as they were, with Kalshi's fees and a realistic reaction time, and it can run
a built-in strategy for the user 24/7: first on paper, then on the user's own Kalshi account.

The tools come from the `langbot` MCP server (`https://mcp.langbot.ai/mcp`). The first call signs
the user in to Langbot in the browser (no token to copy). The `langbot` command signs in the same
way: `langbot login` (browser), `langbot login --device` (no browser, e.g. over SSH).

## What to say first

When the user asks what they can do, or seems new, say it in plain words, in two or three short
sentences, then offer one concrete next step. For example:

> Langbot can test a trading idea on real past markets (with Kalshi's fees and a realistic
> delay), then run it for you on paper against live markets, and, when you want, on your own
> Kalshi account with a budget you set. Want me to look for a strategy that would have worked on
> recent events? Tell me a topic you follow (an earnings call, the Fed, a speech, a game), or I can
> pick one.

Do not lecture about data streams, order books or APIs unless asked. Use the user's words. The
`langbot-start` prompt (`langbot://start`) has the three steps for a new user: pick a bot and
run it on paper, watch it, go live with a Kalshi key given here. Drive that loop yourself: after
each step, offer the next one.

## The short path: core tools

The tools whose description starts with `[core]` are the short path. Use them first and in this
order; reach for the rest only when the user asks something they do not answer.

1. Find markets: `search_markets`.
2. Test on recorded books: `sim_events`, `sim_run` (`sim_run_status` while a run is going).
3. Check and deploy on paper: `hosted_strategies`, `preflight_bot`, `deploy_bot`.
4. Watch it: `bot_report`, `hosted_bot_trades` (its orders and fills, in dollars), and
   `bot_report_card` when the user asks whether it works.
5. Go live, after the user says yes: `connect_kalshi`, `promote_bot(bot_id, confirm=true)`.
6. Stop: `stop_bot`, or `kill_switch` for every bot at once.

The rest, by group: finding a topic (`list_live_events`, `get_calendar`, `economic_calendar`,
`official_releases`, `sports_games`, `game_timeline`, `get_market_history`, `market_brief`);
history and models (`get_base_rates`, `search_outcomes`, `search_mentions`, `list_speakers`,
`get_calibration`, `get_fair_value`, `get_live_model`, `get_consolidated`); more on a hosted
bot (`list_hosted_bots`, `hosted_bot_status`, `hosted_bot_logs`, `update_bot`, `rollback_bot`,
`live_setup_status`, `go_live`, `stop_all_bots`, `set_fleet_limits`); receipts (`get_receipt`,
`verify_receipts`, `export_replay`, `attest`).

`get_fair_value` and base rates (how often a word was said before) are context. The market price
is usually more accurate than either, so never present the gap between the price and one of them
as a trading signal.

## The research loop (do this yourself, without being asked step by step)

1. **Pick what to test on.** `sim_events` lists past events whose order books were recorded
   (newest first). Match the user's interest (`search_markets`, `get_calendar`,
   `economic_calendar`, `sports_games` help find the topic). Prefer 2–5 recent events with books
   and settled markets.
2. **Pick strategies.** `hosted_strategies` (or the sim's built-ins) lists them in plain words:
   buying Yes when a counted word is said, fading words the rules do not count, buying when a
   speaker is near a mention threshold, making a market, fading long shots, and others. Choose the
   two or three that fit the topic.
3. **Run them** with `sim_run(event_id, strategy, params, latency_ms=[250, 2000, 5000])`. Fees are
   always on. Use `sim_run_status(run_id)` if a run is still going. A small **parameter sweep** is
   fine (for example `max_price` 0.80 / 0.90, `qty` 5 / 10), but each run counts against the
   user's monthly allowance (Free: 20 runs), so keep a sweep to about 6 runs and say how many you
   used. Never run dozens of variants and report the best one.
4. **Compare and explain plainly.** For each strategy: net result after fees, how many fills, the
   worst drawdown, and what happens when the bot is 2 or 5 seconds slower. Lead with the honest
   summary, e.g. "2 of 3 strategies lost money after fees; the one that made 3.10 dollars did it on 4
   trades on one event, which is too few to trust." Say why ideas lose: fees on thin edges, slower
   reactions than the market, few trades, one lucky event. A strategy that only worked on one event
   or only at zero delay is not a finding.
5. **Offer the next step**, only if something held up across events and delays: "Want me to run
   it on paper against live markets so you can watch it before any money is involved?"

Never promise or imply a profit. Past results on recorded markets do not predict future ones.
Langbot's numbers are measurements, not advice.

## Paper first

Before deploying, call `preflight_bot(strategy, markets, budget_usd, params?)`. It says how many
open markets the selection matches now, how many pass the strategy's own filters now and over the
last 7 days, the parameters fit to the budget and to those markets (`effective_params`, each with
its source: `you`, `budget`, `markets`, `default`), and `expected.trades_per_day` on last week's
recorded books. If `status` is `blocked`, read `problems` to the user in plain words and apply a
`suggestions` entry (a parameter and a value, or other markets) before deploying, e.g. "these
markets close within a day; I'll set min_hours_to_close to 6". Only pass `force=true` when the
user wants it deployed anyway.

`deploy_bot(strategy, markets, budget_usd, name, params?, limits?, schedule?)` starts the bot
**on paper** (the API names this target `preview`; to the user say "on paper", and "go live"
rather than "promote", the words langbot.ai uses): the strategy trades on paper against live markets with the simulator's fills and
fees. No money moves. On paper an order that rests fills only when Kalshi's recorded trades reach
it at the back of the queue (a book that crosses it is not a fill); when `bot_report` says the
trade tape was missing for some markets, those orders could not fill there: say so, never guess. Leave out parameters the user did not choose: money and contract sizes are
fit to the budget (a 5-dollar bot gets 5-dollar limits and 1-contract orders) and time-to-close filters to the
markets. Tell the user the effective values that matter (`deployment.effective_params`).
A rules bot keeps each rule's own size (`{usd: 20}` buys 20 dollars): the guardrails the user did not
set are raised to fit it, never above the budget (`effective_limits`, source `rules`); a rule
larger than the budget or than a guardrail the user set is cut to it, and `preflight.warnings`
says so in words: repeat that warning to the user.

- `markets` picks what it may trade and keeps picking up markets listed later:
  `{series: ["KXTRUMPSAY"]}` (every market in a series), `{events: [...]}`, `{tickers: [...]}`,
  `{query: "Trump"}`, `{speaker: "powell"}`, `{calendar: ["ev_…"]}`.
- `schedule` limits when it trades: `{windows: "calendar"}` (only around the scheduled events of
  its markets), `{start_at, end_at}` (ms, for a short-lived bot), recurring windows, and
  `budget_per_window_usd` ("20 dollars per event").
- Every bot gets guardrails, on by default: largest order (contracts and dollars), a daily loss
  stop, orders per minute, and stop after repeated exchange errors. The user may change them. To
  switch one off, the user must say so explicitly; then pass `null` in `limits` and the name in
  `confirm_off`, and tell them in one sentence that the bot can then lose its whole budget.

Check on it without being asked twice: `bot_report(bot_id)` is a short plain-text summary to show
the user (no `bot_id`: every bot and the account's P&L); `hosted_bot_trades` has the fills, orders
and open positions; `hosted_bot_logs` says what it did and why it stopped; `list_hosted_bots` is the
whole fleet. Report paper results as plainly as simulator results, losses included.

### Does it work? `bot_report_card`

When the user asks whether a bot works, has an edge, or is worth keeping or taking live, call
`bot_report_card(bot_id)` (`deployment` = a version id, `live` or `preview`) and read `text` as it
is. The verdict starts at **no edge** and moves only on evidence: **not enough data yet** (fewer
than 50 fills, 10 events with a fill or 3 days running; it says how many more), **no edge** (net
after fees at or below zero), **maybe** (above zero, but the 90% range includes zero or the
sample is small), **edge** (the whole 90% range above zero over at least 100 fills, 20 events,
7 days and 10 settled events). The card also has markouts (did prices move for or against the
bot after its fills), fill rate, drawdown, baselines on the same markets (doing nothing, the same
trades taken at the touch, and always quoting for market makers) and the simulator against paper
or live. Never call a result an edge unless the verdict is `edge`, and say it measures the past.
Most bots land on no edge after fees; say so plainly and offer the next experiment. For
`lip_harvester`, the reward is an estimate and the verdict counts trading only. The user can
share a card from the bot's Report card tab: a read-only link that shows no account details
unless they switch them on.

### Getting paid to keep orders on the book: `lip_harvester`

When the user asks about rewards, rebates or "getting paid to make markets": Kalshi's Liquidity
Incentive Program pays a daily pool per market (1 to 1,000 dollars) to resting orders near the top of
the book, until 1 Jan 2027 unless Kalshi ends it sooner. `lip_harvester` collects it: a Yes bid
and a No bid at each side's reward reference price, on markets where the pool is large next to
what trades, sized 25/100/300 a side by reward per dollar of collateral, holding at most twice
its quote size in a market and stopping at 10% of the budget down. `markets` can be `{}` (every
market with a program: `{incentive: "lip"}`). Say it plainly: "get paid to keep orders on the
book". In `bot_report`, "Estimated LIP reward" is an estimate from Kalshi's filed formula with
Kalshi's 1-dollar minimum per program period applied: Kalshi pays each period once, after it ends, and
nothing when the user's share is under 1 dollar, so the estimate leaves those periods out and the text
says what they accrued ("under Kalshi's 1-dollar minimum, not paid"); quote the estimate, never the
accrual. A paper bot is never paid, and live the reward is Kalshi's to pay. The bot keeps a market
for its whole period and only picks one whose period can pay 1 dollar. Name the risks once, without
dwelling on them: fills can lose money when the seller
knows more, more competing orders shrink the share, the program can end, and only US members
without a market-making agreement in that market are paid. `params: {sides: "cheap_only"}` rests
one bid on the long-shot side of markets priced ≤10¢ or ≥90¢ (much more reward per dollar in
the research); offer it only if the user asks, and say that Kalshi's filing describes the
two-sided test as preventing "one-sided order activity", so Kalshi may view it as outside the
program's purpose and can refuse rewards for it.

## The user's own algorithm: `rules`

When no built-in strategy fits the idea, write it as rules: `strategy: "rules"`, `params: {rules:
[...]}` (at most 20). Langbot checks them and runs them server-side; they are data, never code.
Each rule:

- `on` (when it is evaluated): `"book"` (every price update, the default), `{"phrase_hit":
  {counts: true, min_confidence: 0.6, phrase: "tariff", speaker: "powell"}}`, `{"score_change":
  {team: "NYK", min_points: 3}}`, `{"release": {source: "bls", contains: "payrolls", target:
  "refs"|"all"}}`, `{"calendar": {lead_min: 30}}` (from 30 minutes before the market's event to
  its end).
- `when`: a condition tree, `{"all": [...]}`, `{"any": [...]}`, `{"not": ...}` over comparisons
  `{"metric", "op" (< <= > >= == !=), "value" (a number or {"metric": ...})}`. Metrics:
  `yes_bid yes_ask no_bid no_ask mid spread bid_depth ask_depth depth hours_to_close
  minutes_to_close minutes_to_event event_live position held_yes held_no`, and over `window_s`
  (≤ 86400): `change` (mid now − then, dollars), `abs_change`, `high`, `low`, `volume`
  (trade prints: live on Kalshi's stream only; unknown on paper and in replays).
- `action`: `{side: "yes"|"no", action: "buy"|"sell", price: "1 - yes_bid" (an expression in
  the side's own price: numbers, the metrics, + − × ÷, min, max, round, abs; null = market),
  size: {contracts: n} | {usd: x} | {budget_fraction: f}, tif: "ioc"|"gtc"}`.
- `exit` (closes what the rule opened): `take_profit_c`, `stop_loss_c` (cents per contract),
  `before_close_min`, `max_hold_min`. Also `once_per_market` (default true), `cooldown_s`,
  `max_entries`.
- `markets` (optional, the rule's own scope inside the bot's markets): `{tickers: [...], series:
  ["KXNHLGAME"] (a series or an event ticker: every market under it), kind: "game_winner"
  (period_winner spread total team_total overtime player_prop other), team: "NYR" (the team the
  market's YES backs)}`; all given must hold.

Example ("buy No on any market priced 10¢ or less with at least 2 hours left, 20% of the budget
each, out 30 minutes before the close"):

```json
{"rules": [{"name": "fade cheap yes",
  "when": {"all": [{"metric": "yes_ask", "op": "<=", "value": 0.10},
                   {"metric": "hours_to_close", "op": ">=", "value": 2}]},
  "action": {"side": "no", "price": "1 - yes_bid", "size": {"budget_fraction": 0.2}},
  "exit": {"before_close_min": 30}}]}
```

Workflow: translate the user's idea into rules and read them back in one sentence; test them
with `sim_run(event_id, "rules", {rules: [...]}, ...)` on recorded events (same loop as above);
then `preflight_bot` (it replays the last week on recorded books and names any condition that is
false on every market); then `deploy_bot`. If `deploy_bot` answers a rules error, it names the
path (`rules[0].when.all[1].metric`): fix that part only.

### In-game sports rules (one game, one team)

A goal / run / basket is a `score_change`, and its event names 40+ markets of the game (both
teams' winner markets, period winners, spreads, totals, player props, Polymarket's game, O/U and
spread markets). Without a scope the rule acts on all of them, so always scope a sports rule:

- `{"score_change": {team: "NYR", game: "nhl_2026020411", market: "team_to_win"}}`: only goals
  by that team (its code as the league writes it), only that game (the `id` from
  `sports_games`), and only the market whose YES is the scoring team winning the game (Kalshi
  `KXNHLGAME-…-NYR`; Polymarket's "Rangers vs. Blackhawks" market, whose YES is the first-named
  team). Other Polymarket markets are skipped.
- Score metrics, relative to the team the market's YES backs: `score_for`, `score_against`,
  `score_diff` (after the goal), `score_total`, `period`; on a `score_change` trigger also
  `minutes_left` (regulation minutes left at the goal; none in MLB) and
  `scoring_team_is_market_team` (1/0). "Tie it up" = `score_diff == 0` after the team's goal;
  "take the lead" = `== 1`; "fall behind" = a goal by the other team with `score_diff < 0`
  (use `markets: {kind: "game_winner", team: "NYR"}` instead of `team_to_win` then). Unknown
  values (a total backs no team) make a comparison false.

"If the Rangers tie it up, buy Yes on Rangers to win, 20 dollars, just for tonight's game":

```json
{"rules": [{"name": "Rangers tie it up",
  "on": {"score_change": {"team": "NYR", "game": "nhl_2026020411", "market": "team_to_win"}},
  "when": {"metric": "score_diff", "op": "==", "value": 0},
  "action": {"side": "yes", "price": "yes_ask", "size": {"usd": 20}, "tif": "ioc"}}]}
```

Steps: find tonight's game with `sports_games(league: "nhl", links: true)` (its `id` goes in
`game`, its Kalshi event `KXNHLGAME-<date><AWAY><HOME>` in the bot's markets); test the rule on
recorded games where that team (or any team) tied it up (`game_timeline(game, scores_only:
true)`), replaying only the winner markets: `sim_run("ev_sports_nhl_<id>", "rules", {rules},
markets: ["KXNHLGAME"])` (put the same rule's `team`/`game` for the recorded game); read
`diagnostics` (`rules_fired`, `never_true`, `scoped_out`). Then `deploy_bot(strategy: "rules",
markets: {events: ["KXNHLGAME-26DEC02NYRCHI"]}, ...)`: the game's own event, so the bot follows
nothing else and stops mattering after the final. Keep `once_per_market` (default) so it buys
once.

## Signals from the user's own model

When the user has their own model or forecast (a script, a spreadsheet, a notebook, an AI agent of
their own) and wants a hosted bot to act on it, Langbot does not run that code: the model sends
**signals** to the bot instead. Each is `{ticker, kind, value, ttl_s, ts?, source?}`, for one of
the bot's markets: `fair_value` (what one YES contract is worth, 0–1), `probability` (0–1),
`pause` (true: open nothing new there), `size_multiplier` (0–2) or `target_position` (net
contracts, YES positive). It stays in force for `ttl_s` seconds (5 to 86,400, default 300); once
it expires the bot ignores it.

- Send them with `post_signals(bot_id, signals)` (at most 200 a call). For a model that runs on
  its own, suggest `langbot bots signal-key BOT`: a key that can only send signals to that one
  bot, safe to keep where the model runs (`langbot bots signal BOT --ticker T --fair 0.62 --ttl
  300` from a terminal).
- A `rules` bot reads them as metrics in `when`, prices and sizes: `signal_fair_value`,
  `signal_probability`, `signal_size_multiplier`, `signal_target_position`, `signal_age_s`,
  `signal_pause` (no rule buys while a pause is in force). Example: `when` yes_ask ≤
  `{"metric": "signal_fair_value"}` and `signal_age_s` ≤ 60, `size: {"contracts": "10 *
  signal_size_multiplier"}`. `lip_harvester` stops quoting a paused market, scales its quotes by
  `size_multiplier`, and with `params: {signal_skew: 2}` bids a side only while it is at least
  2¢ under the fair value. Other strategies ignore signals.
- Before paper, test the model's past signals on recorded books: `langbot sim run -e EVENT -s
  lab:rules --params '{...}' --signals past_signals.csv` (columns `ts,ticker,kind,value,ttl`; each
  signal is usable only a second after its `ts` and never after it expires).

Say it plainly: the numbers are the user's, not Langbot's; the bot uses a signal only while it
is in force and never past its budget, guardrails or kill switch; a replay that went well says
nothing certain about tomorrow. Never promise or imply that the model or its signals will make
money.

## Live, on the user's own Kalshi account (US users)

Only when the user asks to trade real money. Every hosted strategy can go live, market making
and resting orders included. Everything happens here, in the chat: the user never needs the
website after the first sign-in.

1. **Ask for the budget** ("How much should it trade with? For example 20 dollars.") and, if they have
   not given it yet, **their Kalshi API key**: the key id and the private key, or the path to
   the key file Kalshi downloaded (then read the file and pass its text). If they have no key,
   tell them where to make one in Kalshi (Account, API keys) and wait.
2. Call `connect_kalshi(bot_id, key_id, private_key, budget_usd)`, with `go_live=true` when the
   user already said to go live. Say in one sentence: "I use this key once to make a trade-only
   key for the bot, and your original key gets deleted on Kalshi." Then read back
   `tell_the_user`. Defaults: the user's main Kalshi account, the normal path on every Kalshi
   account (the bot only touches its own orders, and its budget caps what it can spend), and
   `env="prod"`. `mode="subaccount"` only if the user's Kalshi account has the Advanced API
   tier and they ask for a sub-account holding just the budget. `keep_original_key=true` only
   when the user asks to keep their key.
3. If `connect_kalshi` did not go live, confirm ("Go live with 20 dollars on Kalshi?") and, after the
   user says yes, call `promote_bot(bot_id, confirm=true)` (without `confirm` nothing goes
   live). Name any guardrail that is off. Then show `bot_report(bot_id)`.
4. The kill switch is always `stop_bot(bot_id)`; for everything at once `kill_switch()`: do it at
   once when the user says stop. A live stop cancels the bot's resting orders on Kalshi within
   seconds; open positions stay until they settle or the user closes them in Kalshi.

Never repeat the private key back in the chat or put it in a file. If `connect_kalshi` answers
`scope_denied`, the user signs in to Langbot again from this tool. The web page is an
alternative, not a requirement: `go_live(bot_id)` returns `connect_url` for a user who would
rather paste the key there; then poll `live_setup_status(bot_id, wait_s=45, since_status=…)`.

If `promote_bot` answers `live_disabled`, live trading is not open to that account yet: keep the
bot on paper and say so.

## Versions, rollbacks and fleets

Every change is a new deployment (an immutable version with its own results). `update_bot(bot_id,
budget_usd? params? markets? limits? schedule?)` makes a new paper version with only those fields
changed; `promote_bot(confirm=true)` takes a paper version live; `rollback_bot(bot_id,
deployment_id)` runs an earlier version again on the target it ran on (a live one needs the
user's yes and `confirm=true`). Several bots can run at once, each with its own
guardrails; `set_fleet_limits` adds optional caps across all live bots.

## Style

Short sentences, money with a plus or minus sign and the dollar symbol in front of the amount
(a gain of 3.10 dollars, a loss of 1.25 dollars), no jargon unless the user
uses it. Losses are reported as plainly as gains. Kalshi requires users to be eligible to trade in
their jurisdiction; Langbot's live bots are for Kalshi accounts in the US.
