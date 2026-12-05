# Claude Tested 100,000 Price Action Strategies (Here’s What Works)

**Channel:** AI Pathways  
**URL:** https://www.youtube.com/watch?v=z97PnFIPoFg  
**Duration:** 00:17:11

<sub>schema 1.0 · model gemini-3.8-flash · interactions · analyzed 2026-12-05T18:46:19Z · 105,272 tokens</sub>

## Summary

The creator uses Claude to programmatically backtest over 101,345 variations of traditional price action concepts across 5 years of 1-minute historical data for NQ and ES futures (representing over 327 million simulated trades). The evaluation subjects concepts like support/resistance bounces, trend follow-through, touch counts, sweeps, confirmation entries, and stop types to out-of-sample data with realistic execution costs and slippage. The results demonstrate that classic price action claims like high win rates and multi-touch level strength fail rigorous testing, while higher-timeframe mean reversion setups—specifically a 4-hour change of character (CHoCH) without a preceding sweep, traded with hard stops during the New York session—demonstrate robust out-of-sample edge.

## Segments

### [00:00:00](https://www.youtube.com/watch?v=z97PnFIPoFg&t=0s)–00:01:05 · Introduction & Scope of Price Action Backtesting

- Tested over 100,000 price action concepts using Claude to build the backtesting system.
- Aimed to evaluate popular YouTube claims of 'mathematically unbeatable' price action setups.
- The test covered almost 5 years of 1-minute data on NQ (Nasdaq 100 futures) and ES (S&P 500 futures) across more than 327 million simulated trades.

### [00:01:05](https://www.youtube.com/watch?v=z97PnFIPoFg&t=65s)–00:03:59 · Core Price Action Concepts and the 10 Setups

- Price action relies on chart-based reading rather than technical indicators.
- Defined core mechanics: Support/Resistance levels, Trend (higher highs/lows and break of structure), Change of Character (CHoCH), Liquidity Sweeps, Confirmation candles, and Stop/Target placements.
- Identified the 10 primary setups: Level bounce, Breakout, Flip zone, Trend pullback, Trend line, Break of structure, Change of character, Sweep and reclaim, Supply and demand, and Fair value gap.

### [00:03:59](https://www.youtube.com/watch?v=z97PnFIPoFg&t=239s)–00:06:59 · Backtesting Methodology & 'The Gauntlet'

- Price action is traditionally subjective ('drawn by eye'); Claude was used to translate subjective patterns into explicit algorithmic rules.
- Theoretical parameter space equals 20.3 trillion possible versions.
- Tested 101,345 total versions: 40,000 spread uniformly across parameter dials (~4,000 per setup), plus 61,345 common configurations used by retail traders.
- The Gauntlet framework: $4 round-trip commission per trade plus 1 tick slippage on market entries, stops, and targets; ambiguous candles (both stop and target touched in the same minute bar) counted as losses; compared against random entries; validated across both NQ and ES; final 2 years of data locked out-of-sample.

### [00:06:59](https://www.youtube.com/watch?v=z97PnFIPoFg&t=419s)–00:07:51 · Funnel Results & Win Rate vs. Profit

- Out of 101,345 versions tested: 88,986 generated enough trades to grade (30+ trades); 24,879 (24.5%) were net profitable after transaction costs; 8,310 (8.2%) cleared a Sharpe ratio of 0.5+.
- Only 138 versions had an 80%+ win rate.
- Correlation between win rate and profitability across all 40,000 runs was only 0.27, showing win rate does not track profitability.

### [00:07:51](https://www.youtube.com/watch?v=z97PnFIPoFg&t=471s)–00:08:29 · Timeframe Performance and Cost Drag

- Trading on the 1-minute chart caused transaction costs to consume 46.0% of gross profits, compared to only 3.9% on daily charts.
- Median annual P&L on 1m was -$606, on 5m -$438, on 15m -$394, on 1h -$428, on 4h -$438, and on daily -$400.
- Percentage of profitable versions scaled steadily with timeframe: 32% (1m), 36% (5m), 44% (15m), 46% (1h), 48% (4h), and 47% (Daily).

### [00:08:29](https://www.youtube.com/watch?v=z97PnFIPoFg&t=509s)–00:09:41 · Support & Resistance Levels and Touch Counts

- Real horizontal levels held 51.1% of touches versus 42.4% for random lines (+8.7 pts edge on NQ, +8.5 pts on ES).
- Tested the retail dogma that more touches strengthen a level: a level touched once beat random lines by +9.0 percentage points, whereas a level touched 4 times beat random lines by only +6.1 percentage points.
- Levels touched 3+ times bounced less frequently (19.2% vs 20.5% for 1 touch) and broke through more often (27.8% vs 26.1%).

### [00:09:41](https://www.youtube.com/watch?v=z97PnFIPoFg&t=581s)–00:10:11 · Level Rules & Flip Zones

- Flip zones (old resistance becoming support or vice versa) outperformed random baselines by +11.5 percentage points on NQ and +10.9 percentage points on ES.
- Flip zones proved to be the most robust horizontal level concept tested.
- Walls at 3+ touches degraded performance by -1.3 points; box zones versus lines added only +0.5 points.

### [00:10:11](https://www.youtube.com/watch?v=z97PnFIPoFg&t=611s)–00:10:33 · Trend Setups: BOS vs. CHoCH

- Neither Break of Structure (BOS, -0.04 ATR) nor Change of Character (CHoCH, -0.05 ATR) had positive follow-through on their own.
- As complete trade setups, BOS continuation had a median annual return of -$328, Trend line -$478, Sweep and reclaim -$368, while CHoCH reversal had a positive median of +$61.
- CHoCH traded without a sweep produced +$903/year in unseen data, whereas requiring a sweep before CHoCH produced -$834/year.

### [00:10:33](https://www.youtube.com/watch?v=z97PnFIPoFg&t=633s)–00:11:18 · Confirmation Candles and Stop Orders

- Waiting for confirmation candle gave up 4.3 points of entry price on average, but generated an edge of +$719/year on NQ compared to blind limit orders at the level (-$373 vs -$1,093).
- Close-based stops achieved a higher win rate (40% vs 29%), but resulted in larger loss sizes and cost -$132 more per year (-$290 vs -$158) compared to simple hard stops.

### [00:11:18](https://www.youtube.com/watch?v=z97PnFIPoFg&t=678s)–00:12:30 · Context Filters and Multi-Market Out-of-Sample Tests

- Restricting trades to New York session (8:00 AM to 4:00 PM ET) improved performance by +$270/year.
- Skipping trades into a 3+ day run improved performance by +$246/year.
- Filtering trades to agree with the daily trend hurt performance significantly (-$587/year).
- Only the 4-hour CHoCH passed discovery tests across both NQ and ES in both original and common versions (4 of 4 passed).

### [00:12:30](https://www.youtube.com/watch?v=z97PnFIPoFg&t=750s)–00:14:49 · Final Locked-Window Test & Trade Walkthrough

- The 2-year locked out-of-sample window experienced a -22.5% selloff followed by a +74.5% rally.
- In the locked window, 45% of 4h versions made money versus only 9% of 1m versions.
- The winning strategy—4h Change of Character without sweep, hard stop, 1R target—generated +$62,179 on NQ and +$39,284 on ES across 61 trades with a 54% win rate.
- Walkthrough of an actual trade on NQ 4h from July 11, 2024 demonstrating trend, CHoCH candle close entry, swing high hard stop, and 1R target.

### [00:14:49](https://www.youtube.com/watch?v=z97PnFIPoFg&t=889s)–00:15:56 · Synthesis: Mean Reversion Across Systems

- Across 9,000 algorithmic strategies tested previously, ICT concepts tested previously, and this 100k price action test, mean reversion consistently outperformed trend continuation.
- In ICT tests, fading sweeps was mean reversion; in price action, 4h CHoCH is mean reversion from an overextended trend.
- These baselines represent 'the floor, not the ceiling' upon which customized sizing and risk management can be layered.

### [00:15:56](https://www.youtube.com/watch?v=z97PnFIPoFg&t=956s)–00:17:11 · The 5 Claude Prompts to Replicate the Testing Engine

- Walked through the 5 structured prompt templates displayed on screen: 1. Data and dials; 2. Engine and level tests; 3. The funnel; 4. The final test; 5. The dashboard.
- Emphasized turning qualitative chart intuition into programmatic rules and strict out-of-sample testing.

## Claims

| ts | claim | evidence | caveats |
|---|---|---|---|
| [00:07:24](https://www.youtube.com/watch?v=z97PnFIPoFg&t=444s) | Price action trading does not reliably produce 80%+ win rates, and win rate shows very little correlation with overall strategy profit. | backtest | Only 138 out of 40,000 variations achieved an 80%+ win rate; correlation between win rate and dollar profit was r=0.27. |
| [00:07:52](https://www.youtube.com/watch?v=z97PnFIPoFg&t=472s) | Trading price action on a 1-minute timeframe destroys edge due to transaction costs, which consume 46% of gross profit. | backtest | Calculated with $4 round-trip commission and 1 tick slippage per execution. |
| [00:08:50](https://www.youtube.com/watch?v=z97PnFIPoFg&t=530s) | Support and resistance levels do not become stronger the more times they are touched; touch counts degrade edge. | backtest | Levels with 1 touch beat random lines by +9.0 percentage points, while levels with 4 touches beat random lines by only +6.1 percentage points. |
| [00:09:42](https://www.youtube.com/watch?v=z97PnFIPoFg&t=582s) | Flip zones (resistance turning into support) are the strongest horizontal price action concept. | backtest | Flip zones beat random baselines by +11.5 percentage points on NQ and +10.9 percentage points on ES. |
| [00:10:22](https://www.youtube.com/watch?v=z97PnFIPoFg&t=622s) | Requiring a sweep before trading a change of character reduces profitability. | backtest | CHoCH without a sweep made +$903/year in unseen data, whereas requiring a sweep lost -$834/year. |
| [00:10:34](https://www.youtube.com/watch?v=z97PnFIPoFg&t=634s) | Waiting for a confirmation candle before entering is superior to placing limit orders blindly at a level on NQ. | backtest | Traders surrender an average of 4.3 points on entry price, but gain +$719 in edge per year. |
| [00:11:00](https://www.youtube.com/watch?v=z97PnFIPoFg&t=660s) | Close-based stops underperform simple hard stops. | backtest | Close-based stops improve win rate from 29% to 40%, but expand average loss sizes, costing an extra -$132/year. |
| [00:11:19](https://www.youtube.com/watch?v=z97PnFIPoFg&t=679s) | Filtering price action trades to align with the higher-timeframe daily trend degrades performance. | backtest | Applying daily trend agreement filter resulted in -$587/year drag on unseen NQ data. |

## Visuals

### [00:00:29](https://www.youtube.com/watch?v=z97PnFIPoFg&t=29s) · slide · How We Tested It (confidence: high)

**Axes / columns:** THE DIALS; WHAT WE RAN; THE DATA; THE GAUNTLET

**Values (as shown):**

- `touches`
- `line or zone`
- `confirmation`
- `stop`
- `target`
- `chart`
- `filters`
- `20.3 trillion possible versions`
- `40,000 spread across every dial, 4,000 per setup`
- `61,345 common versions: usual settings, 0 to 2 filters`
- `101,345 total`
- `5 years, 3.6M 1-minute bars, NQ + ES`
- `327M simulated trades`
- `real costs, every trade`
- `slippage on every step`
- `ambiguous candle = a loss`
- `vs random lines`
- `vs random trades`
- `checked on ES`
- `2 years locked away`

**Argues:** Summarizes the rigorous backtesting framework ('The Gauntlet') across 101,345 configurations and 327M simulated trades.

### [00:00:37](https://www.youtube.com/watch?v=z97PnFIPoFg&t=37s) · diagram · The Ten Setups (confidence: high)

**Axes / columns:** Setup Name; Description

**Values (as shown):**

- `1 Level bounce: buy support, sell resistance`
- `2 Breakout: trade the close through a level`
- `3 Flip zone: old resistance becomes support`
- `4 Trend pullback: buy the first dip in an uptrend`
- `5 Trend line: buy a touch of the rising line`
- `6 Break of structure: go with the break of the last swing`
- `7 Change of character: the first break against trend`
- `8 Sweep and reclaim: a wick through a low, closed back above`
- `9 Supply and demand: the first return to an impulse's base`
- `10 Fair value gap: the first return into a three-candle gap`

**Argues:** Illustrates the 10 classic price action trading setups analyzed in the experiment.

### [00:06:59](https://www.youtube.com/watch?v=z97PnFIPoFg&t=419s) · chart · FUNNEL (confidence: high)

**Axes / columns:** Filter Stage; Tested Count

**Values (as shown):**

- `All: 101,345`
- `Enough trades to grade (30+): 88,986`
- `Profitable: 24,879`
- `Sharpe 0.5+: 8,310`
- `Original 40,000`
- `Common versions`
- `24,879 of the 101,345 versions made money after costs in discovery, and 8,310 had a Sharpe of 0.5+`

**Argues:** Shows attrition of price action systems through realistic performance filters; only ~8% achieved Sharpe >= 0.5.

### [00:07:24](https://www.youtube.com/watch?v=z97PnFIPoFg&t=444s) · chart · Win Rate And Profit (confidence: high)

**Axes / columns:** Win Rate (%); Result per contract per year ($)

**Values (as shown):**

- `Win Rate: 0% to 100%`
- `Result per contract: -$20k, -$10k, $0, $10k, $20k, $30k`
- `138 WIN 80%+`
- `0.27 CORRELATION`
- `67 of the 138 use a 1R target`
- `138 strategies won 80%+ of their trades; across all 40,000 win rate barely tracks profit (correlation 0.27)`

**Argues:** Scatter plot showing high win rate strategies are rare and win rate does not correlate meaningfully with profitability.

### [00:07:52](https://www.youtube.com/watch?v=z97PnFIPoFg&t=472s) · chart · Timeframes (confidence: high)

**Axes / columns:** Timeframe; Profitable Versions (%); Costs / Gross Profit (%); Median per Year ($)

**Values (as shown):**

- `Profitable Versions: 1m (32%), 5m (36%), 15m (44%), 1h (46%), 4h (48%), Daily (47%)`
- `Costs / Gross Profit: 1m (46%), 5m (38%), 15m (24%), 1h (11%), 4h (6%), Daily (4%)`
- `Median per Year: 1m (-$606), 5m (-$438), 15m (-$394), 1h (-$428), 4h (-$438), Daily (-$400)`
- `46.0% COSTS ON 1M`
- `3.9% COSTS ON DAILY`
- `Costs take 46.0% of gross profit on the 1m chart and 3.9% on daily`

**Argues:** Illustrates how trading on lower timeframes incurs severe transaction cost friction compared to higher timeframes.

### [00:08:29](https://www.youtube.com/watch?v=z97PnFIPoFg&t=509s) · chart · Random Lines (confidence: high)

**Axes / columns:** Timeframe; Share of touches that hold (%)

**Values (as shown):**

- `All: Real 51% vs Random 42%`
- `5m: Real 52% vs Random 43%`
- `15m: Real 50% vs Random 43%`
- `1h: Real 48% vs Random 40%`
- `4h: Real 47% vs Random 38%`
- `Daily: Real 51% vs Random 33%`
- `+8.7 pts NQ`
- `+8.5 pts ES`
- `SURVIVED Real levels hold 51.1% of touches against 42.4% for random lines, on every chart from 5m to daily`

**Argues:** Proves real horizontal support and resistance levels hold significantly better than random lines across all timeframes.

### [00:08:50](https://www.youtube.com/watch?v=z97PnFIPoFg&t=530s) · chart · Touch Count (confidence: high)

**Axes / columns:** Touches; How much better than random lines a level holds (percentage points)

**Values (as shown):**

- `1 touch: +9.0 pts`
- `2 touches: +7.8 pts`
- `3 touches: +8.2 pts`
- `4 touches: +6.1 pts`
- `3+ touches vs 1 touch: bounced 19.2% vs 20.5%, broke and kept going 27.8% vs 26.1%`
- `+9.0 pts ONE TOUCH`
- `+6.1 pts FOUR TOUCHES`
- `DIDN'T SURVIVE A level touched four times held no better than a level touched once; levels touched 3+ times bounced a bit less and broke through a bit more`

**Argues:** Refutes the theory that levels get stronger with more touches; 1 touch performs better than 4 touches.

### [00:09:42](https://www.youtube.com/watch?v=z97PnFIPoFg&t=582s) · chart · Level Rules (confidence: high)

**Axes / columns:** Rule; Percentage points difference vs baseline (95% intervals)

**Values (as shown):**

- `Touch count: -1.1 pts`
- `Wall at 3+ touches: -1.3 pts`
- `Weaker pushes: +0.4 pts`
- `Box vs line: +0.5 pts`
- `Flip zones: +11.5 pts`
- `+11.5 pts FLIP ZONES NQ`
- `+10.9 pts FLIP ZONES ES`
- `Flip zones hold; touch count, walls and weaker pushes do not`

**Argues:** Flip zones offer the strongest and most statistically significant edge among all support/resistance rules tested.

### [00:10:11](https://www.youtube.com/watch?v=z97PnFIPoFg&t=611s) · chart · Follow-Through (confidence: high)

**Axes / columns:** Signal; Average ATR move

**Values (as shown):**

- `Break of structure: -0.04 ATR`
- `Change of character: -0.05 ATR`
- `DIDN'T SURVIVE Neither break moved price on its own`

**Argues:** Isolated break of structure or change of character signals do not generate directional follow-through without broader context.

### [00:10:18](https://www.youtube.com/watch?v=z97PnFIPoFg&t=618s) · chart · Trend Setups (confidence: high)

**Axes / columns:** Setup; Median P&L per year ($)

**Values (as shown):**

- `BOS continuation: -$328`
- `CHoCH reversal: +$61`
- `Sweep and reclaim: -$368`
- `Trend line: -$478`
- `+$61 CHOCH MEDIAN`
- `Only the change of character had a positive median`

**Argues:** Among trend-related setups, only CHoCH reversal yielded a positive median annual P&L.

### [00:10:22](https://www.youtube.com/watch?v=z97PnFIPoFg&t=622s) · chart · Trend Trades As Taught (confidence: high)

**Axes / columns:** Setup Variation; P&L per year ($)

**Values (as shown):**

- `Trend line, first to second low: -$586`
- `Reversal flip: -$417`
- `Sweep, then change: -$834`
- `Change, no sweep needed: +$903`
- `Late entry on a 5m break: -$2,608`
- `+$903 NO SWEEP, UNSEEN`
- `-$834 AFTER A SWEEP`
- `Only the change of character without a sweep made money`

**Argues:** Requiring a sweep prior to a CHoCH entry drastically impairs performance in unseen out-of-sample data.

### [00:10:34](https://www.youtube.com/watch?v=z97PnFIPoFg&t=634s) · chart · Confirmation Tax (confidence: high)

**Axes / columns:** Entry Type; Annualized Edge ($)

**Values (as shown):**

- `Limit at the touch: -$1,093`
- `After confirmation: -$373`
- `+$719 EDGE PER YEAR`
- `4.3 POINTS GIVEN UP`
- `SURVIVED Waiting for confirmation lost less than a limit at the touch`

**Argues:** Waiting for confirmation candle produces a net +$719/year advantage over entering immediately on a limit order.

### [00:10:59](https://www.youtube.com/watch?v=z97PnFIPoFg&t=659s) · chart · Stops (confidence: high)

**Axes / columns:** Stop Type; P&L ($)

**Values (as shown):**

- `Hard stop: -$158`
- `Close-based stop: -$290`
- `-$132 CLOSE STOPS, PER YEAR`
- `DIDN'T SURVIVE Close-based stops cost $132 a year more`

**Argues:** Close-based stops result in larger slippage/tail losses, costing $132/year more than hard stops.

### [00:11:19](https://www.youtube.com/watch?v=z97PnFIPoFg&t=679s) · chart · Context (confidence: high)

**Axes / columns:** Context Filter; Annualized Impact ($)

**Values (as shown):**

- `New York only (8am to 4pm ET): +$270`
- `Skip 3+ day runs: +$246`
- `Daily trend agrees: -$587`
- `+$270 NEW YORK ONLY, UNSEEN NQ`
- `-$587 DAILY TREND, UNSEEN NQ`
- `New York hours and skipping 3+ day runs helped. The daily trend filter hurt`

**Argues:** Session and run filters enhance performance, whereas a daily trend filter creates a -$587 drag.

### [00:11:29](https://www.youtube.com/watch?v=z97PnFIPoFg&t=689s) · table · Passed On Both Markets (confidence: high)

**Axes / columns:** Market; Version Type; Setup; Annual P&L ($)

**Values (as shown):**

- `NQ | Original 40,000 | change of character 1h | +$1,208`
- `NQ | Original 40,000 | change of character 4h | +$4,025`
- `NQ | Common Versions | change of character 4h | +$4,884`
- `NQ | Common Versions | flip zone daily | +$9,093`
- `ES | Original 40,000 | change of character 4h | +$4,146`
- `ES | Common Versions | change of character 4h | +$3,374`
- `ES | Common Versions | breakout daily | +$1,734`
- `4 of 4 CHOCH 4H PASSED IN EACH SET AND ON EACH MARKET`
- `Only the 4h change of character passed on both markets`

**Argues:** The 4-hour change of character setup was the only setup that succeeded across both NQ and ES in both discovery datasets.

### [00:11:55](https://www.youtube.com/watch?v=z97PnFIPoFg&t=715s) · chart · Final Window (confidence: high)

**Axes / columns:** Date / Year; Index Price Level

**Values (as shown):**

- `2025: 22,235 to 17,232`
- `2026: to 30,078`
- `-22.5% SELLOFF`
- `+74.5% RALLY`
- `The locked years held a 22.5% drop and a 74.5% rally`

**Argues:** Demonstrates that the locked 2-year testing window contained severe regime changes (both a sharp bear selloff and strong bull rally).

### [00:12:02](https://www.youtube.com/watch?v=z97PnFIPoFg&t=722s) · chart · Timeframe Ladder (confidence: high)

**Axes / columns:** Timeframe; Profitable Versions in Locked Window (%)

**Values (as shown):**

- `1m: 9.2%`
- `5m: 20.3%`
- `15m: 28.8%`
- `1h: 37.7%`
- `4h: 45.1%`
- `Daily: 47.9%`
- `9% MADE MONEY, 1M, NQ`
- `45% MADE MONEY, 4H, NQ`
- `The higher the chart, the more versions made money`

**Argues:** In completely out-of-sample data, the success rate increases monotonically with higher chart timeframes.

### [00:12:31](https://www.youtube.com/watch?v=z97PnFIPoFg&t=751s) · chart · Best Version (confidence: high)

**Axes / columns:** Time (2023 - 2026); Cumulative P&L ($)

**Values (as shown):**

- `Discovery: up to ~$150k`
- `Locked years: +$62,179 LOCKED YEARS, NQ`
- `+$39,284 LOCKED YEARS, ES`
- `61 trades on NQ, 54% winners`
- `Picked in discovery, it made money on both markets in the locked years`

**Argues:** Equity curve of the best performing setup (4h CHoCH) continuing upward in the locked 2-year out-of-sample period.

### [00:13:06](https://www.youtube.com/watch?v=z97PnFIPoFg&t=786s) · table · The 4h Setup (confidence: high)

**Axes / columns:** Metric; Value

**Values (as shown):**

- `39 of 48 versions on its usual settings made money, NQ`
- `66% of all 314 common versions made money, NQ`
- `+$17,041 New York session versions, average per contract (original 40,000, NQ) - still made money without its 10 best days`
- `54.5% of the common versions made money on ES`
- `the two locked years`
- `In the original 40,000, most of the gain came from a few big days`

**Argues:** Proves the 4-hour CHoCH setup performance is robust across multiple parameter variations and markets.

### [00:13:16](https://www.youtube.com/watch?v=z97PnFIPoFg&t=796s) · slide · What Survived (confidence: high)

**Axes / columns:** Rule Number; Surviving Element

**Values (as shown):**

- `1 Change of character, 4h chart`
- `2 Higher charts (made money: 9% on 1m, 48% on daily; common versions, unseen NQ)`
- `3 New York session only`
- `4 Skip trades into a 3+ day run`
- `5 Confirmation candle (NQ)`
- `6 Hard stop, not close-based`
- `7 No sweep before the change`

**Argues:** Summary checklist of all seven empirical findings that survived the out-of-sample testing gauntlet.

### [00:14:22](https://www.youtube.com/watch?v=z97PnFIPoFg&t=862s) · chart · Example Trade (confidence: high)

**Axes / columns:** Date (July 2024); NQ Price

**Values (as shown):**

- `NQ 4h, July 11, 2024`
- `Trend: uptrend to swing high ~20,950`
- `Stop: placed past last swing high ~20,950`
- `Change of character: candle closes below last higher low ~20,600`
- `Entry: candle close at ~20,400`
- `Target: set at ~19,850 (1R target equal to risk)`

**Argues:** Annotates an actual trade executed by the winning 4h CHoCH rules during the locked testing window.

### [00:14:50](https://www.youtube.com/watch?v=z97PnFIPoFg&t=890s) · diagram · What We Keep Finding (confidence: high)

**Axes / columns:** Study; Winning Edge

**Values (as shown):**

- `9,000 strategies: mean reversion`
- `ICT: fading the sweep`
- `Price action: the 4h change of character`
- `the floor, not the ceiling`

**Argues:** Connects this video's results with previous testing videos, concluding that mean reversion is the consistent profitable edge.

## Formulas

- [00:00:06](https://www.youtube.com/watch?v=z97PnFIPoFg&t=6s) `Ambiguous Candle = Loss`
  - `Ambiguous Candle`: A 1-minute price bar whose range touches both the stop price and the target price within the same bar
  - `Loss`: Conservative backtest assumption assigning -1R outcome rather than assuming the target was hit first
- [00:06:16](https://www.youtube.com/watch?v=z97PnFIPoFg&t=376s) `Sharpe = mean(daily_PnL) / std(daily_PnL) * sqrt(252)`
  - `mean(daily_PnL)`: Mean of daily profit and loss across all trading days
  - `std(daily_PnL)`: Standard deviation of daily profit and loss across all trading days
  - `sqrt(252)`: Annualization factor assuming 252 trading days per year

## Strategies

### 4-Hour Change of Character (CHoCH) Reversal ([00:12:31](https://www.youtube.com/watch?v=z97PnFIPoFg&t=751s))

**Logic:** Mean reversion setup capturing the end of an extended trend when price prints a 4-hour candle closing beyond the prior structural swing low (in an uptrend) or prior swing high (in a downtrend), indicating exhaustion without waiting for a sweep.

**Entry rules:**
- Identify an existing trend (series of higher highs and higher lows, or lower lows and lower highs) on the 4-hour chart.
- Wait for the first 4-hour candle to close beyond the most recent higher low (for short) or lower high (for long).
- Do not require a liquidity sweep before the change of character.
- Enter at the close of the confirming 4-hour break candle.
- Restrict entries to the New York trading session (8:00 AM to 4:00 PM ET).
- Skip entries if price is moving into an existing 3+ day directional run.

**Exit rules:**
- Place a hard stop-loss just past the last swing high (for short) or last swing low (for long).
- Place a take-profit target equal to 1R (target distance matching the risk distance from entry to stop).
- Exit immediately if hard stop or target is touched.

| parameter | value |
|---|---|
| Timeframe | 4-hour |
| Trading Hours | 8:00 AM - 4:00 PM ET (New York session) |
| Target Multiple | 1R |
| Stop Type | Hard stop at last swing extreme |
| Sweep Required | False |
| Daily Trend Filter | False (disabled) |

**Markets/assets:** NQ (Nasdaq 100 E-mini futures), ES (S&P 500 E-mini futures)

**Stated performance:** Over 2 locked out-of-sample years: +$62,179 on NQ (61 trades, 54% win rate) and +$39,284 on ES on a single contract; 39 of 48 usual settings versions made money on NQ; 66% of 314 common versions made money on NQ.

**Costs/slippage mentioned:** yes — $4 commission per round-trip trade plus 1 tick slippage applied to market orders, stops, and targets.

## Tools & data

| name | type | how used |
|---|---|---|
| Claude | other | Used to generate the end-to-end Python backtesting system, parameter dials, trade engine, funnel filtering, and reporting dashboard. |
| CME Futures 1-minute historical data (NQ and ES) | dataset | 3.6 million 1-minute bars over ~5 years, split into discovery data (May 2021 to April 2024) and 2-year locked out-of-sample verification data. |
| Python | other | Programming language specified in prompt instructions to build the backtest engine, rules parsing, and performance analytics. |
| Skool | platform | Community platform hosting the creator's AI trading community mentioned in promotional segments. |

## Open questions

- [00:13:06](https://www.youtube.com/watch?v=z97PnFIPoFg&t=786s) **The 4h CHoCH strategy 'still made money without its 10 best days' and 'most of the gain came from a few big days'.** — The specific dollar return without the 10 best days and the detailed trade distribution are not fully displayed on screen.
- [00:11:55](https://www.youtube.com/watch?v=z97PnFIPoFg&t=715s) **The locked 2-year window shows dates labeled 2025 and 2026 with a 22.5% selloff and 74.5% rally.** — The chart displays future dates (2025-2026) without clarifying whether synthetic simulation, contract roll adjustments, or projected mock labels were applied to historical test periods.
