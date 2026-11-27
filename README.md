# Bitfinex Funding notes

Plain-language guides and developer notes about **Bitfinex Funding** (margin funding / lending): what the rate types mean, how offers match, which API permissions automation needs, and how the public API represents funding data.

Written by the team behind [Bit-Riches](https://www.bit-riches.com/), a non-custodial Bitfinex Funding automation service. The full guides live on the Bit-Riches site; this repository keeps a short summary of each and the developer notes that do not fit there.

These notes describe how things work. They contain no market rates, no return figures and no recommendation of any platform. Nothing here is financial advice. Always check the [official Bitfinex documentation](https://docs.bitfinex.com/) before relying on a detail.

## Developer notes

| Note | What it covers |
| --- | --- |
| [Rate units and FRR types](notes/rate-units-and-frr-types.md) | Daily rate vs annual percentage, the FRR statistics unit, FRR / FRR Delta Fixed / FRR Delta Variable, and what the API can and cannot tell you about a contract's rate type. |
| [Public funding data formats](notes/public-funding-data-formats.md) | Funding trades, the funding book over WebSocket (sequence numbers, replace/remove rules), and funding statistics. |

## Guides (summaries)

| Guide | Summary | Full text |
| --- | --- | --- |
| Minimum API permissions for Funding automation | Which permission groups an automation tool needs, why withdrawals must stay off, and how to revoke a key. | [English](https://www.bit-riches.com/articles/bitfinex-api-minimum-permissions/en/) · [繁中](https://www.bit-riches.com/articles/bitfinex-api-minimum-permissions/) |
| FRR, Fixed, Variable and FRR Delta | How each rate choice behaves before and after an offer matches. | [English](https://www.bit-riches.com/articles/bitfinex-frr-fixed-variable-delta/en/) · [繁中](https://www.bit-riches.com/articles/bitfinex-frr-fixed-variable-delta/) |
| Fees, minimum amount and interest | How provider interest, platform fees, minimum offer size, seconds funded and early return combine. | [English](https://www.bit-riches.com/articles/bitfinex-funding-fees-minimum-interest/en/) · [繁中](https://www.bit-riches.com/articles/bitfinex-funding-fees-minimum-interest/) |
| Why an offer is missing or not matching | A troubleshooting order: wallet balance, minimum amount, permissions, rate type, rate and period, stale data. | [English](https://www.bit-riches.com/articles/bitfinex-funding-offer-troubleshooting/en/) · [繁中](https://www.bit-riches.com/articles/bitfinex-funding-offer-troubleshooting/) |
| Funding vs Borrow vs Margin | What providing funding, borrowing against collateral and margin trading each mean. | [English](https://www.bit-riches.com/articles/bitfinex-funding-vs-borrow-vs-margin/en/) · [繁中](https://www.bit-riches.com/articles/bitfinex-funding-vs-borrow-vs-margin/) |
| Checklist before connecting a lending bot | A neutral checklist for any automation tool: permissions, custody, revoking access, pricing model, what happens when a plan ends, how data gaps are shown. | [English](https://www.bit-riches.com/articles/bitfinex-lending-bot-checklist/en/) · [繁中](https://www.bit-riches.com/articles/bitfinex-lending-bot-checklist/) |
| Creating a manual Funding offer | Moving funds, choosing amount, rate and period, reading the funding book, reviewing a matched offer. | [English](https://www.bit-riches.com/articles/manual-bitfinex-funding-offer/en/) · [繁中](https://www.bit-riches.com/articles/manual-bitfinex-funding-offer/) |
| Revoking or rotating an API key | When to revoke or replace a key, the order of steps, and how to confirm the old key no longer works. | [English](https://www.bit-riches.com/articles/revoke-rotate-bitfinex-api-key/en/) · [繁中](https://www.bit-riches.com/articles/revoke-rotate-bitfinex-api-key/) |

## 中文說明

這裡整理 Bitfinex Funding（放貸）的觀念說明與開發者筆記：各種利率類型的意思、offer 怎麼成交、自動化需要哪些 API 權限，以及公開 API 怎麼表示 Funding 資料。完整文章在 Bit-Riches 官網，這裡只放摘要與官網放不下的開發者筆記。內容只說明運作方式，不含市場利率、收益數字，也不推薦任何平台，不構成投資建議。

## Contributing

Corrections are welcome as issues or pull requests. Please link the Bitfinex documentation that supports the change.

## License

Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit "Bit-Riches and Grey Pan" and link back to the original guide when you reuse it.
