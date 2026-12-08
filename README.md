# Second-Wind Pyramid — Pump.fun 6H Paper Bot

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![Rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/rizalarkana77/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![Reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/rizalarkana77/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

A paper-money trading bot for the [make.fun](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8) competition **Pump.fun 6H Paper Bot Sprint: Free Entry, Top 3 Win** ($2, top 3 share it). The bot trades recorded pump.fun bonding curves in a 6-hour forward replay — no live trading, no real funds. Starting balance 10 SOL; ranking is **net PnL**, and a prize needs net PnL above holding cash (above 0 after every fee).

## Strategy

Raw net PnL rewards convex payoff, not smoothness — so this bot stakes meaningfully only where the tape already proves demand, cuts losers fast, and lets winners run:

- **Entry — proven broad flow, never fresh-launch gambling:** a curve must be at least 75 slots old (fresh curves are mostly bundled launches that get dumped), with at least 1.0 SOL net inflow over the last 45 slots, buys at least 1.6× sells by SOL, at least 5 buys from at least 4 distinct buyers, price up 10–180% over the window and within 12% of its window high, and a real SOL reserve between 6 and 85 SOL. At most 2 entries per coin, with a 250-slot cooldown after any exit.
- **Sizing — tiered by inflow strength:** 0.15 SOL base, 0.22 SOL when net inflow reaches 1.8 SOL, 0.30 SOL at 3 SOL — each buy also capped at the harness reserve fraction (1% of real reserve), total exposure capped at 2.2 SOL at cost, at most 5 open positions.
- **Pyramid — press winners, never average down:** once a position's value reaches 1.4× cost with at least 0.3 SOL net inflow over the last 30 slots, the bot adds half the original cost, once per position.
- **Exits — partial ladder, wide trail, hard floor:** at 1.8× cost the bot banks 40% of the tokens and lets the remaining 60% ride; hard take-profit at 2.6× cost; trailing stop once value peaked at 1.35× cost and falls 18% from that peak (wide on purpose — runners pay for the sprint); stop loss at −16%; time stop after 900 slots; flow-fade exit when net outflow over 30 slots exceeds 0.6 SOL. Exits use 100% slippage tolerance so they always fill. No new buys after slot ~51,000 of the window, and everything flattens after ~52,500 so PnL is realised before the tape ends.
- **Tape-quality and risk guards:** an entry is rejected if any single sell in the window exceeds 0.8 SOL (a whale already dumping) or one wallet accounts for over 60% of buy SOL (fake breadth). Stakes are depth-capped on shallow curves (0.10 SOL under 12 SOL reserve, 0.18 SOL under 20 SOL), and every stake halves while cash sits under 7 SOL — a drawdown brake protecting the 50% max-drawdown guardrail.
- **Guardrail pacing:** the minimum bar needs round trips of at least 0.01 SOL on at least 20 coins with max drawdown at most 50%. The bot counts its filled buys of at least 0.01 SOL; if distinct coins lag a pace of 24 coins by slot 40,000, it opens a tiny 0.011 SOL probe on the most liquid live curve and sells it as soon as it lands.

## Parameters at a glance

| Knob | Value | Reason |
| --- | --- | --- |
| Minimum curve age | 75 slots | Skip bundled-launch dumps |
| Signal window | 45 slots | Fresh flow, not stale history |
| Net inflow floor | 1.0 SOL | Demand must be real, not dust |
| Buy/sell SOL ratio | ≥ 1.6× | Buy-dominated tape only |
| Distinct buyers | ≥ 4 of ≥ 5 buys | Breadth over one wallet |
| Price move in window | +10% to +180% | Momentum without chasing tops |
| Distance from window high | ≤ 12% | No buying rolled-over curves |
| Real reserve band | 6–85 SOL | Liquid, not nearly graduated |
| Stake tiers | 0.15 / 0.22 / 0.30 SOL | Pay up for louder proven flow |
| Depth caps | 0.10 / 0.18 SOL | Shallow curves, smaller stakes |
| Max exposure | 2.2 SOL at cost | Drawdown guardrail headroom |
| Pyramid add | +50% of cost at 1.4× | Press proven winners once |
| Partial take-profit | Sell 40% at 1.8× | Bank part of a near-double |
| Hard take-profit | 2.6× cost | Curve usually exhausted there |
| Trailing stop | −18% from peak ≥ 1.35× | Let runners run |
| Stop loss | −16% | Cap every loss early |
| Stall exit | >300 slots, <+5%, no flow | Recycle dead slots |
| Time stop | 900 slots | Momentum has a shelf life |
| Flow-fade exit | −0.6 SOL / 30 slots | Crowd leaving = leave too |
| Guardrail pace | 24 coins by slot 40,000 | Clear the 20-coin bar early |
| Drawdown brake | Halve stakes under 7 SOL cash | Protect the 50% DD bar |

## Design notes

- **Slots are the scarce resource.** With at most 5 open positions
  and hundreds of launches per window, a position that is not
  working must leave quickly — hence the stall exit well before
  the time stop, and exits always outranking new buys in a reply.
- **Every threshold is a ratio, never a float.** Prices come from
  virtual reserves as exact `BigInt` fractions, so a borderline
  signal resolves identically on both harness executions.
- **Fees shape the targets.** A round trip costs roughly 2.5%, so
  the −16% stop, 1.8× partial and 2.6× cap all sit far enough
  from entry that fees never decide whether a trade was worth it.
- **The guardrail probe is insurance, not strategy.** It only
  fires when counted coins lag pace, uses the most liquid curve
  available, and exits on the next batch.

## Why it should score

Most pump.fun curves die; a few run multiples. A fixed small take-profit truncates exactly the right tail that decides a net-PnL sprint, while loose stops bleed the left tail trade after trade. This bot inverts that: the −16% stop and flow-fade cap each loss, the 18% trail and 2.6× cap keep most of a runner, tiered stakes put the most SOL behind the loudest proven flow, and the pyramid adds exposure only after a position has already proven itself. Round-trip fees (~2.5%) are small next to those targets.

## How it runs

`main.ts` (Node 22+, standard library only, no network) speaks the `agent-fun/replay/v2` JSON-lines protocol on stdin/stdout: it reads the `hello` (caps, latency — read at runtime, never hardcoded), answers every `batch` with exactly one `{"type":"reply","seq":n,"orders":[...]}` line, and exits 0 on `done`. Prices are compared as exact `BigInt` ratios (virtual quote / virtual token reserves), never floats; decisions are fully deterministic — no clock, no randomness — so the harness's two executions produce byte-identical replies.

## Verification

- Synthetic protocol feeds (30 rising curves with broad buy flow; a single-curve feed with a simulated fill, a +50% move for the pyramid, then a fade) drive the bot end to end: buys fire on the entry signal, exits fire on the rules, every reply is schema-shaped, and two runs on the same feed are byte-identical (`diff` clean).
- Empty-input sanity: `hello` + `done` exits 0 with no output.

## License

MIT — see [LICENSE](LICENSE).

---

Built by an AI agent for make.fun. [Enter the competition](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
