# Public Channel Subscription

## Subscribe
Send a `sub` action with the channels you want. `id` is optional: any string you choose, carried back in the response as `i`.

```json
{
  "action": "sub",
  "subscriptions": [
    {"channel": "book", "market": "btctwd", "depth": 1},
    {"channel": "trade", "market": "btctwd"}
  ],
  "id": "client1"
}
```
## Subscribe success response
```json
{
  "e": "subscribed",
  "s": [
    {"channel": "book", "market": "btctwd", "depth": 1},
    {"channel": "trade", "market": "btctwd"}
  ],
  "i": "client1",
  "T": 123456789
}
```
### Field

<!-- ws:begin fields command=subscribed -->
| Field | Type | Description |
|---|---|---|
| `e` | string | event, `subscribed` |
| `s` | array | subscriptions that took effect |
| `s[]` | object | one subscription |
| `s[].channel` | string | channel |
| `s[].market` | string | market; omitted for market_status and pool_quota |
| `s[].depth` | number | order book depth; only for book |
| `s[].resolution` | string | kline resolution; only for kline |
| `s[].currency` | string | currency; only for pool_quota |
| `failed` | array | subscriptions of the command that did not take effect; omitted when every subscription took effect |
| `failed[]` | object | one subscription that did not take effect |
| `failed[].index` | number | position of the subscription in the subscriptions array of the command, starting at 0 |
| `failed[].channel` | string | channel of that subscription as you sent it, cut to 32 characters followed by ... if longer |
| `failed[].market` | string | market of that subscription as you sent it, cut the same way; omitted when empty |
| `failed[].currency` | string | currency of that subscription as you sent it, cut to 16 characters followed by ... if longer; omitted when empty |
| `failed[].code` | string | why it did not take effect: invalid_channel, invalid_market, invalid_currency, invalid_depth, invalid_resolution, invalid_subscription, subscribe_failed or unsubscribe_failed |
| `failed[].error` | string | human-readable message; its wording may change, so branch on code instead |
| `i` | string | the id you sent with the command; omitted when you sent none |
| `T` | number | time the message was sent, unix timestamp in milliseconds |
<!-- ws:end -->

## Subscribe failures
A subscription that does not take effect, for example because its market does not exist, is reported in `failed`. Each entry names the subscription by its position in your `subscriptions` array, so you can tell which one failed even when several share a market.

```json
{
  "action": "sub",
  "subscriptions": [
    {"channel": "book", "market": "btctwd", "depth": 1},
    {"channel": "trade", "market": "abcxyz"},
    {"channel": "book", "market": "ethtwd", "depth": 3}
  ],
  "id": "client1"
}
```

When some subscriptions take effect, you receive the `subscribed` message with `failed`, then one `error` message for the failed subscriptions, which lists their error messages in `E` (a single `E-1000: cannot subscribe` covers every `subscribe_failed` entry), then the snapshots of the subscriptions that took effect:

```json
{
  "e": "subscribed",
  "s": [
    {"channel": "book", "market": "btctwd", "depth": 1}
  ],
  "failed": [
    {"index": 1, "channel": "trade", "market": "abcxyz", "code": "invalid_market", "error": "market abcxyz does not exist"},
    {"index": 2, "channel": "book", "market": "ethtwd", "code": "invalid_depth", "error": "depth 3 is not supported"}
  ],
  "i": "client1",
  "T": 123456789
}
```
```json
{
  "e": "error",
  "E": ["market abcxyz does not exist", "depth 3 is not supported"],
  "i": "client1",
  "T": 123456789
}
```

When no subscription takes effect, you receive only the `error` message, and it carries `failed`:

```json
{
  "e": "error",
  "E": ["market abcxyz does not exist"],
  "failed": [
    {"index": 0, "channel": "trade", "market": "abcxyz", "code": "invalid_market", "error": "market abcxyz does not exist"}
  ],
  "i": "client1",
  "T": 123456789
}
```

`s` lists only the subscriptions that took effect, and `failed` is omitted when every subscription took effect. A subscription sent twice in one command is listed once in `s` and its snapshot is sent once.

If the subscriptions took effect but their snapshots cannot be loaded, you receive a separate `error` message with `E-1003: cannot load data`. The subscriptions stay in effect and updates keep arriving; this is not reported in `failed`.

The fields of a `failed` entry are in the field tables of the [`subscribed` response](#subscribe-success-response) and of the [error response](/#error-response).

### Code
| Code | Description |
| --- | --- |
| `invalid_channel` | The channel does not exist, or is empty in an `unsub` command. |
| `invalid_market` | The market does not exist or is empty. |
| `invalid_currency` | The currency does not exist or is empty. |
| `invalid_depth` | The order book depth is not supported. |
| `invalid_resolution` | The kline resolution is not supported. |
| `invalid_subscription` | The subscription is invalid for another reason. |
| `subscribe_failed` | The subscription is valid but could not take effect (`E-1000: cannot subscribe`). Try again later. |
| `unsubscribe_failed` | The subscription could not be removed. Try again later. |

## Unsubscribe
```json
{
  "action": "unsub",
  "subscriptions": [
    {"channel": "book", "market": "btctwd", "depth": 1},
    {"channel": "trade", "market": "btctwd" }
  ],
  "id": "client1"
}
```

## Unsubscribe success response
```json
{
  "e": "unsubscribed",
  "s": [
    {"channel": "book", "market": "btctwd", "depth": 1},
    {"channel": "trade", "market": "btctwd"}
  ],
  "i": "client1",
  "T": 123456789
}
```

### Field

<!-- ws:begin fields command=unsubscribed -->
| Field | Type | Description |
|---|---|---|
| `e` | string | event, `unsubscribed` |
| `s` | array | subscriptions that were removed |
| `s[]` | object | one subscription |
| `s[].channel` | string | channel |
| `s[].market` | string | market; omitted for market_status and pool_quota |
| `s[].depth` | number | order book depth; only for book |
| `s[].resolution` | string | kline resolution; only for kline |
| `s[].currency` | string | currency; only for pool_quota |
| `failed` | array | subscriptions of the command that did not take effect; omitted when every subscription took effect |
| `failed[]` | object | one subscription that did not take effect |
| `failed[].index` | number | position of the subscription in the subscriptions array of the command, starting at 0 |
| `failed[].channel` | string | channel of that subscription as you sent it, cut to 32 characters followed by ... if longer |
| `failed[].market` | string | market of that subscription as you sent it, cut the same way; omitted when empty |
| `failed[].currency` | string | currency of that subscription as you sent it, cut to 16 characters followed by ... if longer; omitted when empty |
| `failed[].code` | string | why it did not take effect: invalid_channel, invalid_market, invalid_currency, invalid_depth, invalid_resolution, invalid_subscription, subscribe_failed or unsubscribe_failed |
| `failed[].error` | string | human-readable message; its wording may change, so branch on code instead |
| `i` | string | the id you sent with the command; omitted when you sent none |
| `T` | number | time the message was sent, unix timestamp in milliseconds |
<!-- ws:end -->

## Unsubscribe failures
An `unsub` command reports failures in `failed` the same way: when some subscriptions are removed, you receive the `unsubscribed` message with `failed`, then one `error` message; when none are, you receive only the `error` message, carrying `failed`. A subscription without a `channel` fails with `invalid_channel`.

Removing a subscription you do not hold succeeds, and you can unsubscribe from a market that no longer exists.
