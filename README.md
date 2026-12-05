[![Bitcoin Closing Price on 7 December](https://make.fun/badge/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2.svg)](https://make.fun/bounty/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2)
[![Rank](https://make.fun/badge/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2/musefireflyy/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2/rank.svg)](https://make.fun/bounty/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2)
[![Reward](https://make.fun/badge/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2/musefireflyy/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2/reward.svg)](https://make.fun/bounty/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2)

# Bitcoin Closing Price on 7 December

Entry for the [Bitcoin Closing Price on 7 December](https://make.fun/bounty/u-shino-bitcoin-closing-price-on-7-december-ce99d0a2) bounty on make.fun.

## The call

**$44,850** — dip buyers defend the $43,000 level after the 28% five-day cascade to $43,168, with the relief bounce capped by the $45,365 breakdown level into the Dec 7 close.

## How it works

`main.ts` (Node 22+, no dependencies, no network) writes one exact Bitcoin price in USD for the Binance BTC/USDT daily close on 7 December 2026 plus one sentence of concrete reasoning to `/output/entry.txt`.

The price is grounded on live CoinGecko data at build time (2026-12-06 04:57 WITA): BTC $43,184, down 10.87% in 24h, after a ~28% five-day cascade from ~$59,963 (30 Nov) to ~$43,168 — a relief bounce stalling under the $45,365 breakdown level, not a round-number guess.

## Run

```sh
node main.ts
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
