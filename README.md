# USDT to INR daily price in India (dataset)

Daily USDT/INR prices on Indian exchange INR markets since **11 June 2024**, with the USD/INR reference rate and the premium Indian buyers pay for USDT. One row per day, updated every day.

- **File:** [`data/usdt-inr.csv`](data/usdt-inr.csv)
- **Live page and methodology:** [USDT to INR rate today — CryptoSaral](https://cryptosaral.com/price/usdt-inr/)
- **Update:** a GitHub Action copies the latest file from `https://cryptosaral.com/data/usdt-inr.csv` once a day (about 06:50 IST). If the download looks wrong (bad header or fewer rows than before), nothing is overwritten.

## Columns

| Column | Meaning |
|---|---|
| `day` | Date. Live rows use the India (IST) date; backfill rows use the UTC date of the exchange candle |
| `currency` | Always `INR` |
| `usdt_price_median` | Daily average USDT/INR price across the Indian exchange INR markets that answered (CoinDCX and WazirX public tickers) |
| `usdt_lowest_buy` | Lowest ask seen that day — the cheapest price to buy 1 USDT |
| `usdt_best_sell` | Highest bid seen that day — the best price to sell 1 USDT |
| `binance_p2p_buy` | Binance P2P buy price when available (empty for INR at the moment) |
| `reference_usd_rate` | USD/INR reference rate (live rows: Coinbase exchange-rate API; backfill rows: ECB reference rates via Frankfurter) |
| `premium_pct` | `usdt_price_median / reference_usd_rate − 1`, in percent |
| `snapshots` | How many price snapshots were averaged that day (`0` for backfill rows) |
| `source` | `live` = collected by CryptoSaral during the day; `backfill` = CoinDCX daily close |

## Notes

- USDT usually trades above the USD/INR reference rate in India; the premium reflects local demand, the 1% TDS on crypto transfers and the cost of moving rupees in and out of exchanges.
- Exchange prices are not a quote. The rate you get depends on the exchange, order size and fees.
- Nothing here is investment advice. Crypto is unregulated in India and can lose value.

## License and attribution

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit **CryptoSaral (cryptosaral.com)** and link to the [live USDT to INR page](https://cryptosaral.com/price/usdt-inr/) when you use it.
