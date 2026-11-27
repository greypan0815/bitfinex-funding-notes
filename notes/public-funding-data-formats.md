# Public funding data formats

All endpoints below are public: no API key is needed. Symbols for funding start with `f`, for example `fUSD` or `fUST`.

## Funding trades

`GET https://api-pub.bitfinex.com/v2/trades/fUSD/hist` returns rows of:

```
[ID, MTS, AMOUNT, RATE, PERIOD]
```

- `MTS` is milliseconds since the epoch.
- `AMOUNT` is signed: a **negative** amount is the borrower (bid) side, positive is the provider (offer) side.
- `RATE` is a daily fraction (see [rate units](rate-units-and-frr-types.md)).
- `PERIOD` is the funding period in days.

The same rows arrive on the WebSocket `trades` channel. Public REST endpoints are rate limited; when you hit the limit Bitfinex answers HTTP 429 and blocks the client for a while, so space requests out and back off instead of retrying immediately.

## Funding book over WebSocket

Connect to `wss://api-pub.bitfinex.com/ws/2`, then subscribe:

```json
{ "event": "conf", "flags": 65536 }
{ "event": "subscribe", "channel": "book", "symbol": "fUSD", "prec": "P0", "freq": "F0", "len": "100" }
```

Flag `65536` (SEQ_ALL) adds a sequence number to the end of every message, heartbeats included. Each funding book row is:

```
[RATE, PERIOD, COUNT, AMOUNT]
```

- Positive `AMOUNT` is an offer (providers), negative is a bid (borrowers).
- A row with `COUNT > 0` **replaces** the level identified by side, rate and period. It is not added to it.
- A row with `COUNT = 0` **removes** that level; `AMOUNT` is `1` or `-1` only to say which side.
- The first message is a full snapshot; later messages are single-row updates.
- Sequence numbers must increase by exactly one. On any gap, reorder or malformed frame, throw the book away and reconnect for a fresh snapshot. A book that skipped a message is wrong in ways you cannot detect later.

Parse rates and amounts as decimals, not floating point, if you sum or compare them.

References: [public books](https://docs.bitfinex.com/reference/ws-public-books), [WebSocket general](https://docs.bitfinex.com/docs/ws-general).

## Funding statistics

`GET https://api-pub.bitfinex.com/v2/funding/stats/fUSD/hist?limit=N` (at most 250 rows) returns history rows where, among other fields:

- index 0: `MTS`
- index 3: `FRR` (in the statistics unit, see [rate units](rate-units-and-frr-types.md))
- index 4: average period in days
- index 7: total funding amount
- index 8: funding amount used

The share used is index 8 divided by index 7.

---

## 中文摘要

- 成交紀錄：`[ID, MTS, AMOUNT, RATE, PERIOD]`，AMOUNT 為負是借款方。REST 有頻率限制，超過會回 429 並暫時封鎖，請拉開間隔並退避。
- Funding Book：開啟 SEQ_ALL（`65536`）取得序號；每列 `[RATE, PERIOD, COUNT, AMOUNT]`，COUNT > 0 是「取代」該價位，COUNT = 0 是「刪除」。序號一斷就丟掉整本簿子重新連線。
- Funding statistics：第 3 欄是 FRR（統計單位），第 7、8 欄是總額與已使用額。
