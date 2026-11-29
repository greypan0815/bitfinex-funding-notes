# Rate units and FRR types

Statements below link to the Bitfinex documentation page that says them. Anything marked "our observation" or "our inference" is not stated by the documentation; check the official pages before relying on it.

## Units: what is and is not documented

The [submit funding offer reference](https://docs.bitfinex.com/reference/rest-auth-submit-funding-offer) calls the `rate` of an offer a "Daily rate". The [REST public trades](https://docs.bitfinex.com/reference/rest-public-trades) and [public books](https://docs.bitfinex.com/reference/ws-public-books) pages give no unit for the rates they return.

Our inference: in our use the rates on the trades and book feeds are consistent with the same daily rate written as a plain fraction (a made-up example: `0.0002` would be 0.02% per day). Treat that as our observation, not a documented guarantee. If you rely on it, check a few values against what the Bitfinex website shows.

If the values are daily fractions, a daily percentage is the value times 100, and a simple (non-compounding) annual percentage is the value times 365 times 100. That is our arithmetic, not a Bitfinex figure; label it as such.

Keep the unit explicit everywhere a rate is stored or compared. Mixing a daily fraction with a percentage or an annualised figure is an easy bug to make in funding tools.

### The FRR statistics unit is different

The [funding statistics reference](https://docs.bitfinex.com/reference/rest-public-funding-stats) documents the `FRR` value of `GET /v2/funding/stats/{symbol}/hist` as 1/365th of the Flash Return Rate, and gives these conversions:

- daily rate = rate × 365
- annual percentage (APR) = rate × 100 × 365 × 365

Do not compare a raw FRR statistic with an offer rate without converting it first.

## Rate types

The [submit funding offer reference](https://docs.bitfinex.com/reference/rest-auth-submit-funding-offer) lists the offer types `LIMIT`, `FRRDELTAVAR` and `FRRDELTAFIX`, and documents the period as 2 to 120 days. It says what happens after a match for the two FRR Delta types. A plain FRR offer is submitted as `FRRDELTAVAR` with a rate of 0.

| Choice | Before the offer matches | After it matches |
| --- | --- | --- |
| Fixed rate (`LIMIT`) | Waits at the rate you submitted | Our understanding: the contract keeps that rate. The reference does not spell this out. |
| FRR (`FRRDELTAVAR`, rate 0) | Follows the Flash Return Rate | Still follows FRR (documented for `FRRDELTAVAR`) |
| FRR Delta Variable (`FRRDELTAVAR`) | FRR plus your offset (the reference says this offset can only be positive) | Still follows FRR (documented) |
| FRR Delta Fixed (`FRRDELTAFIX`) | FRR plus or minus your offset (the reference allows a negative or positive offset) | The rate is fixed after matching (documented) |

FRR is not a floor, a forecast or a recommendation. For Bitfinex's own description, see the support articles on [FRR](https://support.bitfinex.com/hc/en-us/articles/213919009-What-is-the-Bitfinex-Funding-Flash-Return-Rate) and [FRR Delta](https://support.bitfinex.com/hc/en-us/articles/115003284729-What-is-the-Bitfinex-Funding-FRR-Delta).

## What the API can and cannot tell you

- The funding credits and loans references document `RATE_TYPE` as `"FIXED"` or `"VAR"` (for FRR). Our observation: a contract reported with `VAR` does not let us tell FRR Delta Fixed apart from FRR Delta Variable, so treat its rate as an observation, not as proof of a fixed or floating contract.
- Do not reconstruct a past contract's rate from today's FRR.
- The authenticated funding trades endpoint ([reference](https://docs.bitfinex.com/reference/rest-auth-funding-trades-hist)) returns a `RATE` per trade. In our use this is the rate at the time of the trade. Combined with the documented behaviour above: for FRR Delta Fixed that rate is fixed after matching, while for FRR and FRR Delta Variable the contract continues to follow FRR, so the trade's rate is only where it started.
- To know which type a contract is, match the trade's `OFFER_ID` (index 3 of the trade row) to the offer you submitted. If you cannot, report the type as unknown rather than guessing.

---

## 中文摘要

- 單位：[送單文件](https://docs.bitfinex.com/reference/rest-auth-submit-funding-offer)把 offer 的 `rate` 稱為 "Daily rate"（日利率）；[成交](https://docs.bitfinex.com/reference/rest-public-trades)與 [book](https://docs.bitfinex.com/reference/ws-public-books) 頁面沒有標示單位。我們的推論：在我們的使用中，這兩個來源的數值與日利率的小數形式一致（觀察，不是官方保證）。若成立，轉成日百分比乘 100；單利年化再乘 365。這是我們自己的算法，不是 Bitfinex 公布的數字。儲存與比較時一定要標明單位。
- Funding statistics 端點的 FRR 單位不同：依[官方文件](https://docs.bitfinex.com/reference/rest-public-funding-stats)，數值是 Flash Return Rate 的 1/365；日利率 = 數值 × 365；APR 百分比 = 數值 × 100 × 365 × 365。
- 四種選擇（見送單文件的 `LIMIT`、`FRRDELTAVAR`、`FRRDELTAFIX`）：固定利率（成交後仍維持原利率，這是我們的理解，文件沒有明寫）、FRR（用 `FRRDELTAVAR` 且 rate 為 0，成交後仍跟著 FRR）、FRR Delta Variable（成交後仍跟著 FRR）、FRR Delta Fixed（成交後利率固定）。期間為 2 到 120 天。Bitfinex 自己的說明請見上方英文段落的兩篇 support 文章。
- 文件把 `RATE_TYPE` 寫成 `"FIXED"` 或 `"VAR"`（FRR）。我們的觀察：回報 `VAR` 的合約分不出 FRR Delta Fixed 與 Variable。成交紀錄的 rate 在我們的使用中是成交當下的值。要判斷類型，請用成交紀錄的 `OFFER_ID`（第 3 欄）對回自己送出的 offer，對不上就標「未知」，不要猜。
