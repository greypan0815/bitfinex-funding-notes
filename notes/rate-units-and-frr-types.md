# Rate units and FRR types

## Units: the raw rate is a daily fraction

Bitfinex funding offers, trades and the funding book carry the rate as a **daily fraction**: the share of the amount paid as interest per day. To show a percentage, multiply by 100. To show an annual percentage, multiply the daily fraction by 365 and by 100. That is a simple, non-compounding annualisation; label it as such.

Keep the unit explicit everywhere a rate is stored or compared. Mixing a daily fraction with a percentage or an annualised figure is the most common bug in funding tools.

### The FRR statistics unit is different

The funding statistics endpoint (`GET /v2/funding/stats/{symbol}/hist`) returns FRR in its own unit: the documented conversion multiplies the raw value by 365 to get the daily fraction. So:

- daily fraction = raw FRR × 365
- annual percentage = raw FRR × 365 × 365 × 100

Do not compare a raw FRR statistic with an offer rate without converting it first.

## Rate types

| Choice | Before the offer matches | After it matches |
| --- | --- | --- |
| Fixed rate | Stays at the rate you submitted | Fixed for the contract |
| FRR | Follows the Flash Return Rate | Keeps following FRR, re-priced over time |
| FRR Delta Variable | FRR plus or minus your offset | Keeps following FRR with the offset |
| FRR Delta Fixed | FRR plus or minus your offset | Locked at the rate at the moment of matching |

FRR is Bitfinex's amount-weighted average of active fixed-rate funding. It moves with the market. It is not a floor, a forecast or a recommendation. See the official pages for [FRR](https://support.bitfinex.com/hc/en-us/articles/213919009-What-is-the-Bitfinex-Funding-Flash-Return-Rate) and [FRR Delta](https://support.bitfinex.com/hc/en-us/articles/115003284729-What-is-the-Bitfinex-Funding-FRR-Delta).

## What the API can and cannot tell you

- A funding credit or loan reported with `RATE_TYPE` = `VAR` does **not** tell FRR Delta Fixed apart from FRR Delta Variable. Treat its rate as an observation, not as proof of a fixed or floating contract.
- Do not reconstruct a past contract's rate from today's FRR.
- The rate on a funding trade (`/v2/auth/r/funding/trades/...`) is the rate **at execution**. For FRR Delta Fixed that is the contract's rate. For FRR and FRR Delta Variable it is only where the contract started, because the rate keeps moving.
- To know which type a contract is, match the trade's `OFFER_ID` to the offer you submitted. If you cannot, report the type as unknown rather than guessing.

---

## 中文摘要

- Bitfinex offer、成交紀錄與 Funding Book 的 rate 是「日利率小數」。轉成百分比乘 100；年化（單利）再乘 365。儲存與比較時一定要標明單位。
- Funding statistics 端點回傳的 FRR 單位不同：原始值 × 365 才是日利率小數。
- 四種選擇：固定利率（成交後固定）、FRR（持續跟著 FRR）、FRR Delta Variable（成交後仍跟著 FRR 加減差值）、FRR Delta Fixed（成交當下鎖定）。
- API 的 `RATE_TYPE = VAR` 分不出 FRR Delta Fixed 與 Variable；成交紀錄的 rate 只是成交當下的值。要判斷類型，請用成交紀錄的 `OFFER_ID` 對回自己送出的 offer，對不上就標「未知」，不要猜。
