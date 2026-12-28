# MAX Exchange WebSocket API

## Introduction

Official documentation for the MAX Exchange WebSocket API.

__Endpoint__: `wss://max-stream.maicoin.com/ws`

__Important note__
> * Prices and volumes are strings; timestamps and depths are numbers.
> * Request messages are rate limited to 20 per second and 200 per minute.
> * New connections from one IP are rate limited to 600 per hour.

## Keep connection

You need to send ping frames to keep the connection open. If the server receives no ping for 130 seconds, it closes the connection. Many libraries send pings for you; check yours first.

```javascript
const WebSocket = require('ws');
const url = "wss://max-stream.maicoin.com/ws"
const ws = new WebSocket(url);

ws.on('open', function open() {
  setInterval(() => {
    ws.ping("test")
  }, 30000);
})
ws.on('pong', function incoming(data) {
  // it will show "server pong test" on the screen
  console.log('server pong', data.toString());
});
```

You can also send a `ping` action to check that the server answers.

```json
{"action": "ping", "id": "client1"}
```

The server replies with `pong`:

```json
{"e": "pong", "i": "client1", "T": 1678096431125}
```

### Field

<!-- ws:begin fields command=pong -->
| Field | Type | Description |
|---|---|---|
| `e` | string | event, `pong` |
| `i` | string | the id you sent with the command; omitted when you sent none |
| `T` | number | time the message was sent, unix timestamp in milliseconds |
<!-- ws:end -->

## IP Rate limit
- Receiving a 429 response will result in an automatic IP ban; it is your responsibility to refrain from spamming.
- A `Retry-After` header is included in 429 responses, indicating the Unix timestamp in seconds for when you can reconnect.
- Rate limit violations will result in a penalty. You must wait for the full period of the penalty before making any subsequent requests. Otherwise, the penalty time will be reset and the period of being banned will be prolonged.

## Response key alias
Responses use short keys to keep messages small. Each channel's page has a field table with the full description; the common keys are:

| abbr  | meaning            | comment             |
|-------|--------------------| ------------------- |
| `e`   | `event`            | 
| `E`   | `errors`           | 
| `c`   | `channel`          | 
| `i`   | `id`               | 
| `s`   | `subscription`     | 
| `T`   | `at`               | // or `created_at` |
| `TU`  | `updated_at`       |
| `ST`  | `startTime`        | 
| `ET`  | `endTime`          | 
| `k`   | `kline`            | 
| `a`   | `asks`             | 
| `b`   | `bids`             | 
| `M`   | `market`           | 
| `ms`  | `markets`          |
| `m`   | `maker`            | 
| `p`   | `price`            | 
| `v`   | `volume`           | 
| `O`   | `open`             | 
| `C`   | `close`            | 
| `H`   | `high`             | 
| `L`   | `low`              | 
| `V`   | `volume in BTC`    |
| `tk`  | `ticker`           | 
| `o`   | `orders`           | 
| `t`   | `trades`           | 
| `sd`  | `side`             | 
| `ot`  | `ord_type`         | 
| `sp`  | `stop_price`       | 
| `ap`  | `avg_price`        | 
| `tc`  | `trade_count`      | 
| `B`   | `balances`         | 
| `rv`  | `remaining_volume` | 
| `ev`  | `executed_volume`  | or `filled` |
| `qv`  | `quote_volume`     | quote volume used in kline |
| `S`   | `state`            | 
| `R`   | `resolution`       | kline resolution |
| `cu`  | `currency`         | 
| `fc`  | `fee currency`     | 
| `fd`  | `fee discounted`   | fee is discounted or not (e.g. use MAX TOKEN to pay fee) |
| `av`  | `available`        | 
| `l`   | `locked`           | 
| `f`   | `fee`              | 
| `oi`  | `order id`         | in trade |
| `ti`  | `trade id`         | 
| `ci`  | `client oid`       | 
| `gi`  | `group id`         | 
| `tr`  | `trend`            | 
| `co`  | `code`             |
| `sa`  | `sub-account`      | sub-account serial number, empty for the main account |
| `rpi` | `rpi`              | whether a trade filled an RPI order |
| `stk` | `staked`           | in balances |
| `fi`  | `first id`         | in book |
| `li`  | `last id`          | in book |
| `v`   | `version`          | in book |


## Error response

If you get an error response, its messages are collected in an array.

```json
{
  "e": "error",
  "E": ["...."],
  "i": "client1",
  "T": 1234567890000
}
```

For a `sub` or `unsub` command in which no subscription took effect, the error also carries `failed`, which tells you which subscriptions failed and why; see [Subscribe failures](public_channels.md#subscribe-failures).

### Field

<!-- ws:begin fields command=error -->
| Field | Type | Description |
|---|---|---|
| `e` | string | event, `error` |
| `E` | array | error messages |
| `E[]` | string | one error message, starting with its error code, such as E-1004, when it has one |
| `i` | string | the id you sent with the command; empty when you sent none |
| `T` | number | time the message was sent, unix timestamp in milliseconds |
| `co` | number | always 0; the error code is part of each message in E |
| `failed` | array | subscriptions of the command that did not take effect; only on the error of a sub or unsub command in which no subscription took effect |
| `failed[]` | object | one subscription that did not take effect |
| `failed[].index` | number | position of the subscription in the subscriptions array of the command, starting at 0 |
| `failed[].channel` | string | channel of that subscription as you sent it, cut to 32 characters followed by ... if longer |
| `failed[].market` | string | market of that subscription as you sent it, cut the same way; omitted when empty |
| `failed[].currency` | string | currency of that subscription as you sent it, cut to 16 characters followed by ... if longer; omitted when empty |
| `failed[].code` | string | why it did not take effect: invalid_channel, invalid_market, invalid_currency, invalid_depth, invalid_resolution, invalid_subscription, subscribe_failed or unsubscribe_failed |
| `failed[].error` | string | human-readable message; its wording may change, so branch on code instead |
<!-- ws:end -->

### Example

When you send a command with invalid action, you will get following error message:

```json
{
  "e": "error",
  "E": [ "E-1004: invalid action"],
  "i": "client1",
  "T": 1678096431125
}
```

### Error type 

| code | error message                                    | description             
| ---- | ------------------------------------------------ | ------------------- 
| 1000 | cannot subscribe                                 | A valid subscription could not take effect. Try again later.
| 1003 | cannot load data                                 | The snapshots of your subscriptions could not be loaded. The subscriptions are still in effect.
| 1004 | invalid action                                   | The action in `action` field is not supported.
| 1005 | invalid json                                     | The command is not in a valid JSON format.
| 1006 | invalid nonce (difference of 30 seconds or more) | The difference between the nonce you provided and the server's nonce is more than 30 seconds.
| 1007 | authentication failed                            | Not authenticated. Might need to check your api key/secret or the way you send auth command.
| 1012 | nonce has already been used                      | The nonce you provided has already been used.
