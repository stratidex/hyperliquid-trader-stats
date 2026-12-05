# Hyperliquid trader statistics (updated daily)

How many Hyperliquid traders make money? Aggregate statistics of **Hyperliquid's public leaderboard**, computed every day by
[StratiDex](https://stratidex.io/stats) — share of accounts in profit and at a loss, median ROI, and how concentrated the profits are.
No addresses, only aggregates.

## Latest figures (2026-12-05)

- **63 % of active Hyperliquid traders lost money over the last 30 days** — 12,532 of 19,790 accounts that traded in that period.
- **The top 1 % took 81 % of all profits** over the last 30 days.
- The median active account returned **−18.1 %** over 30 days; 6.6 % doubled their money.
- Accounts in profit made $1.83 billion together over 30 days; accounts at a loss lost $1.57 billion.
- The leaderboard listed **47,242 accounts**; 2,213 were worth over $1 million (median account value: $117).

| Period | Active accounts | In profit | At a loss | Median ROI |
|---|---|---|---|---|
| 24 hours | 11,028 | 35 % | 58 % | −2.8 % |
| 7 days | 14,562 | 36 % | 57 % | −3.4 % |
| 30 days | 19,790 | 28 % | 63 % | −18.1 % |
| All time | 45,733 | 41 % | 58 % | −20.9 % |

## Files

- [`data/latest.json`](data/latest.json) — today's figures, all periods.
- [`data/history.csv`](data/history.csv) — one row per day, from 2026-11-17.
- The same figures, in ten languages, with a FAQ: **https://stratidex.io/stats**

## Method

Source: Hyperliquid's public leaderboard (`https://stats-data.hyperliquid.xyz/Mainnet/leaderboard`), read once a day — the same file the radar of
[StratiDex](https://stratidex.io), a Telegram bot for trading and copy trading on Hyperliquid, reads. An account is **active** over a period
when its traded volume is above zero; it is **in profit** or **at a loss** according to its PnL over that period, and its ROI is the one
Hyperliquid reports. The **median ROI** is that of the active accounts. The **top 1 %** is the 1 % of active accounts with the largest PnL;
its share is their profits over the sum of all positive PnL. The leaderboard lists the accounts Hyperliquid ranks publicly, not every
wallet that ever used the exchange.

## License and citation

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to reuse with attribution.

Cite as: *StratiDex, Hyperliquid trader statistics, 2026-12-05, https://stratidex.io/stats*

---

Want to follow the traders who win? [StratiDex](https://stratidex.io/traders) lists them every day from the same public data —
and [@stratidex_bot](https://t.me/stratidex_bot) copies one from Telegram, at your size.
