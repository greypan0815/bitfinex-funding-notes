# Bitfinex Funding notes

[English](#english) · [繁體中文](#繁體中文)

## English

Plain-language guides and developer notes about **Bitfinex Funding** (margin funding / lending): what the rate types mean, how offers match, which API permissions automation needs, and how the public API represents funding data.

Written by the team behind [Bit-Riches](https://www.bit-riches.com/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes), a non-custodial Bitfinex Funding automation service. The full guides live on the Bit-Riches site; this repository keeps a short summary of each and the developer notes that do not fit there.

These notes describe how things work. They contain no market rates, no return figures and no recommendation of any platform. Nothing here is financial advice. Always check the [official Bitfinex documentation](https://docs.bitfinex.com/) before relying on a detail.

### Developer notes

| Note | What it covers |
| --- | --- |
| [Rate units and FRR types](notes/rate-units-and-frr-types.md) | Daily rate vs annual percentage, the FRR statistics unit, FRR / FRR Delta Fixed / FRR Delta Variable, and what the API can and cannot tell you about a contract's rate type. |
| [Public funding data formats](notes/public-funding-data-formats.md) | Funding trades, the funding book over WebSocket (sequence numbers, replace/remove rules), and funding statistics. |

### Guides (summaries)

| Guide | Summary | Full text |
| --- | --- | --- |
| Minimum API permissions for Funding automation | Which permission groups an automation tool needs, why withdrawals must stay off, and how to revoke a key. | [English](https://www.bit-riches.com/articles/bitfinex-api-minimum-permissions/en/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes) · [繁中](https://www.bit-riches.com/articles/bitfinex-api-minimum-permissions/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes) |
| FRR, Fixed, Variable and FRR Delta | How each rate choice behaves before and after an offer matches. | [English](https://www.bit-riches.com/articles/bitfinex-frr-fixed-variable-delta/en/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes) · [繁中](https://www.bit-riches.com/articles/bitfinex-frr-fixed-variable-delta/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes) |
| Fees, minimum amount and interest | How provider interest, platform fees, minimum offer size, seconds funded and early return combine. | [English](https://www.bit-riches.com/articles/bitfinex-funding-fees-minimum-interest/en/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes) · [繁中](https://www.bit-riches.com/articles/bitfinex-funding-fees-minimum-interest/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes) |
| Why an offer is missing or not matching | A troubleshooting order: wallet balance, minimum amount, permissions, rate type, rate and period, stale data. | [English](https://www.bit-riches.com/articles/bitfinex-funding-offer-troubleshooting/en/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes) · [繁中](https://www.bit-riches.com/articles/bitfinex-funding-offer-troubleshooting/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes) |
| Funding vs Borrow vs Margin | What providing funding, borrowing against collateral and margin trading each mean. | [English](https://www.bit-riches.com/articles/bitfinex-funding-vs-borrow-vs-margin/en/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes) · [繁中](https://www.bit-riches.com/articles/bitfinex-funding-vs-borrow-vs-margin/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes) |
| Checklist before connecting a lending bot | A neutral checklist for any automation tool: permissions, custody, revoking access, pricing model, what happens when a plan ends, how data gaps are shown. | [English](https://www.bit-riches.com/articles/bitfinex-lending-bot-checklist/en/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes) · [繁中](https://www.bit-riches.com/articles/bitfinex-lending-bot-checklist/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes) |
| Creating a manual Funding offer | Moving funds, choosing amount, rate and period, reading the funding book, reviewing a matched offer. | [English](https://www.bit-riches.com/articles/manual-bitfinex-funding-offer/en/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes) · [繁中](https://www.bit-riches.com/articles/manual-bitfinex-funding-offer/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes) |
| Revoking or rotating an API key | When to revoke or replace a key, the order of steps, and how to confirm the old key no longer works. | [English](https://www.bit-riches.com/articles/revoke-rotate-bitfinex-api-key/en/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes) · [繁中](https://www.bit-riches.com/articles/revoke-rotate-bitfinex-api-key/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes) |

### How to use this repository

Read the developer notes directly on GitHub, or follow a guide link for the full article. The notes are plain Markdown, so you can also clone the repository and search it locally:

```sh
git clone https://github.com/greypan0815/bitfinex-funding-notes
grep -ri "frr" bitfinex-funding-notes/notes
```

If you build tools on the public API, the Go libraries [bitfinex-funding-go](https://github.com/greypan0815/bitfinex-funding-go) (public funding trades) and [bitfinex-funding-book](https://github.com/greypan0815/bitfinex-funding-book) (sequence-checked funding book recorder) follow the conventions described here.

## 繁體中文

這裡整理 Bitfinex Funding（放貸）的觀念說明與開發者筆記：各種利率類型的意思、offer 怎麼成交、自動化工具需要哪些 API 權限，以及公開 API 怎麼表示 Funding 資料。完整文章放在 [Bit-Riches 官網](https://www.bit-riches.com/?utm_source=github&utm_medium=referral&utm_campaign=oss&utm_content=bitfinex-funding-notes')，這裡保留每篇的摘要，以及官網放不下的開發者筆記。

內容只說明運作方式，不含市場利率、收益數字，也不推薦任何平台，不構成投資建議。使用前請以 [Bitfinex 官方文件](https://docs.bitfinex.com/) 為準。

### 開發者筆記

| 筆記 | 內容 |
| --- | --- |
| [利率單位與 FRR 類型](notes/rate-units-and-frr-types.md)（英文） | 日利率與年化百分比的差別、FRR 統計值的單位、FRR / FRR Delta Fixed / FRR Delta Variable，以及 API 能與不能告訴你合約用哪種利率。 |
| [公開 Funding 資料格式](notes/public-funding-data-formats.md)（英文） | Funding 成交、WebSocket 上的 Funding Book（序號、更新與刪除規則），以及 Funding 統計資料。 |

### 指南摘要

上方 English 段落的表格每一列都有「繁中」連結，可直接閱讀中文全文。主題包括：自動化所需的最小 API 權限、FRR 與固定/浮動利率、手續費與最低金額、offer 沒有成交的排查順序、Funding 與借款及槓桿交易的差別、接上放貸機器人前的檢查清單、手動建立 Funding offer，以及撤銷或更換 API 金鑰。

### 引用方式

文字以 CC BY 4.0 授權。轉載或改寫時請註明「Bit-Riches and Grey Pan」，並附上原文連結。

## Contributing

Corrections are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit "Bit-Riches and Grey Pan" and link back to the original guide when you reuse it.
