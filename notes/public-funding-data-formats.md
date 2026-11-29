# Public funding data formats

All endpoints in this note are public: no API key is needed. Symbols for funding start with `f`, for example `fUSD` or `fUST`. Statements below link to the Bitfinex documentation page that says them. Anything marked "our observation" is what we have seen in use, not something the documentation states; check the official pages before relying on it.

## Funding trades

`GET https://api-pub.bitfinex.com/v2/trades/fUSD/hist` returns rows of:

```
[ID, MTS, AMOUNT, RATE, PERIOD]
```

The row layout is documented in the [REST public trades reference](https://docs.bitfinex.com/reference/rest-public-trades). That page also gives the request limit for this endpoint (15 requests per minute at the time of writing).

- `PERIOD` is the funding period in days, and `AMOUNT` is the amount of funding provided (positive) or taken (negative). Both are described on the [WebSocket public trades reference](https://docs.bitfinex.com/reference/ws-public-trades), which uses the same fields.
- `MTS` is a millisecond timestamp in the rows we have seen (our observation).
- The trades pages give no unit for `RATE`. See [rate units](rate-units-and-frr-types.md).

The same rows arrive on the WebSocket `trades` channel.

### Rate limits

Bitfinex documents request limits that differ by endpoint (10 to 90 requests per minute), a 60-second block for an IP address that exceeds them, and the error string `ERR_RATE_LIMIT`: [Requirements and limitations](https://docs.bitfinex.com/docs/requirements-and-limitations). Space requests out and back off after a rate-limit error instead of retrying immediately.

## Funding book over WebSocket

Connect to `wss://api-pub.bitfinex.com/ws/2`, then enable sequence numbers and subscribe:

```json
{ "event": "conf", "flags": 65536 }
{ "event": "subscribe", "channel": "book", "symbol": "fUSD", "prec": "P0", "freq": "F0", "len": "100" }
```

Flag `65536` is `SEQ_ALL`. The [WebSocket general reference](https://docs.bitfinex.com/docs/ws-general) describes it as adding sequence numbers to each event and marks it BETA. In our use heartbeat frames also carried a sequence number (our observation, not documented).

The [public books reference](https://docs.bitfinex.com/reference/ws-public-books) describes the rows and the update rules. Each funding book row is:

```
[RATE, PERIOD, COUNT, AMOUNT]
```

- For funding books the page says: if `AMOUNT` < 0 then it is a bid, otherwise an ask.
- A row with `COUNT = 0` deletes that price level; `AMOUNT` is `1` or `-1` to say which side.
- You first receive a snapshot, then updates.
- A row with `COUNT > 0` is an update for that level. In our use it replaces the level rather than adding to it (our observation).
- Our practice, not a Bitfinex rule: treat the sequence numbers as consecutive, and on any gap, reorder or malformed frame throw the book away and reconnect for a fresh snapshot. A book that skipped a message is wrong in ways you cannot detect later.

Parse rates and amounts as decimals, not floating point, if you sum or compare them.

## Funding statistics

`GET https://api-pub.bitfinex.com/v2/funding/stats/fUSD/hist?limit=N` returns history rows. The [funding statistics reference](https://docs.bitfinex.com/reference/rest-public-funding-stats) allows at most 250 rows per request and documents these positions:

- index 0: `MTS`
- index 3: `FRR`
- index 4: `AVG_PERIOD` (average period)
- index 7: `FUNDING_AMOUNT`
- index 8: `FUNDING_AMOUNT_USED`
- index 11: `FUNDING_BELOW_THRESHOLD`

The same page defines the unit of `FRR` in this endpoint; see [rate units](rate-units-and-frr-types.md). The share used is index 8 divided by index 7 (our arithmetic).

## Authenticated funding trades

Your own funding trades are not public. The [authenticated funding trades reference](https://docs.bitfinex.com/reference/rest-auth-funding-trades-hist) documents `POST https://api.bitfinex.com/v2/auth/r/funding/trades/{Symbol}/hist` (a POST, not a GET, on `api.bitfinex.com`), with `OFFER_ID` at index 3, `AMOUNT` at index 4, `RATE` at index 5 and `PERIOD` at index 6. It needs an API key.

---

## 中文摘要

- 成交紀錄：`[ID, MTS, AMOUNT, RATE, PERIOD]`，欄位見 [REST 文件](https://docs.bitfinex.com/reference/rest-public-trades)。`PERIOD` 以天計，AMOUNT 為提供（正數）或借入（負數）的資金量，兩者見 [WebSocket 文件](https://docs.bitfinex.com/reference/ws-public-trades)。成交頁面沒有標示 `RATE` 的單位。
- 頻率限制：依[官方說明](https://docs.bitfinex.com/docs/requirements-and-limitations)，各端點限制不同（每分鐘 10 到 90 次），超過的 IP 會被封鎖 60 秒，錯誤字串為 `ERR_RATE_LIMIT`。請拉開間隔，被限流後退避。
- Funding Book：`SEQ_ALL`（`65536`）會在每個事件加上序號，文件標為 BETA（見 [WebSocket 通用文件](https://docs.bitfinex.com/docs/ws-general)）；我們觀察到心跳訊息也有序號，但文件沒有寫。每列 `[RATE, PERIOD, COUNT, AMOUNT]`，依 [books 文件](https://docs.bitfinex.com/reference/ws-public-books)：Funding 的 AMOUNT 小於 0 為 bid，否則為 ask；COUNT = 0 表示刪除該價位；先收到快照再收到更新。COUNT > 0 是「取代」該價位，是我們的觀察。序號一斷就丟掉整本簿子重新連線，這是我們的做法，不是 Bitfinex 的規則。
- Funding statistics：依[官方文件](https://docs.bitfinex.com/reference/rest-public-funding-stats)，limit 上限 250；第 0 欄 MTS、第 3 欄 FRR、第 4 欄平均天期、第 7 欄 `FUNDING_AMOUNT`、第 8 欄 `FUNDING_AMOUNT_USED`、第 11 欄 `FUNDING_BELOW_THRESHOLD`。
- 驗證端點的 funding trades 是 `POST https://api.bitfinex.com/v2/auth/r/funding/trades/{Symbol}/hist`（見[官方文件](https://docs.bitfinex.com/reference/rest-auth-funding-trades-hist)），需要 API 金鑰。
