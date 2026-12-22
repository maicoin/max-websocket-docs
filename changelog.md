## Unreleased (2027-01-06)

### New Features
* `sub` and `unsub` responses report every subscription that did not take effect in `failed`: its position in your command (`index`), a `code` you can act on, and a message. See [Subscribe failures](public_channels.md#subscribe-failures). A response in which every subscription took effect is unchanged.

### Changes
* `s` in `subscribed` lists only the subscriptions that took effect. A subscription sent twice in one command is listed once, and its snapshot is sent once.
* When some subscriptions of a `sub` command fail, you receive the `subscribed` message first, then a single `error` message for the failed subscriptions, then the snapshots. Before, the order could vary and the `error` message could be repeated.
* When no subscription of a `sub` command takes effect, you receive only the `error` message, never a `subscribed` message.
* When some subscriptions of an `unsub` command fail, the `unsubscribed` message now comes before the `error` message, as for `sub`.
* An `unsub` subscription without a `channel` is reported as failed instead of being acknowledged.
* Channel, market and resolution values repeated in error messages are cut to 32 characters, followed by `...`.

### Bug Fixes
* When a `sub` command listed `pool_quota` before `ticker`, a `ticker` snapshot could carry the data of another subscription in the same command, and ticker data could arrive as a message without `c` or `e`. Each snapshot now matches its subscription.

### Documentation
* The responses to commands have field tables, generated from `ws_surface.json` like those of the channels: `subscribed`, `unsubscribed`, `authenticated`, `pong` and the error response. `ws_surface.json` is now version 4 and describes their fields under `command_events`.
* The `ping` action and its `pong` response are documented.

## 26.85.0 (2026-10-13)

### Documentation
No change to the messages the server sends; the documentation now describes all of it.
* Every channel and private filter has a field table, generated from `ws_surface.json`, a machine-readable description of the API. The order book, public trade and pool quota pages have one for the first time.
* Fields that were already sent but not documented:
  * `rpi` in public trades, private trades and fast trades: whether the trade filled an RPI order.
  * `sa` in orders, trades, fast trades, balances, AD ratio, borrowing and pool quota: the sub-account serial number, empty for the main account.
  * `qv` in klines: volume in the quote currency.
  * `gs`, `gsm` and `ds` in market status: grid trading support, the supported grid investment modes, and DCA support.
* Fields that can be `null` are marked as such.
* The authentication page lists every private filter, what it sends and where it is described, and documents the `subAccount` parameter.
* The `3d` and `1w` kline resolutions are documented.
* Wording across the pages is clearer, and the unsubscribe example is valid JSON.

## 25.25.0 (2024-12-02)
- Support the mwallet_fast_trade_update filter for private channel.

## 25.24.0 (2024-11-27)
- Support the fast_trade_update filter for private channel.

## 25.14.0 (2024-11-04)

### New Features
#### Websocket IP Rate Limit
- Receiving a 429 response will result in an automatic IP ban; it is your responsibility to refrain from spamming.
- A `Retry-After` header is included in 429 responses, indicating the Unix timestamp in seconds for when you can reconnect.
- Rate limit violations will result in a penalty. You must wait for the full period of the penalty before making any subsequent requests. Otherwise, the penalty time will be reset and the period of being banned will be prolonged.

## 25.12.0 (2024-10-22)

### New Features
* The order book supports using the version, first and last ID to verify data continuity.

## 6.66.0 (2024-05-13)

### New Features
* rate limit when your ip connection over 1440 per day


## 6.1.0 (2024-01-05)

### New Features
* rate limit when your request messages over 20 per second
* rate limit when your request messages over 200 per minute

## 5.120.0 (2023-12-04)

### New Features
* rate limit alert when your request messages over 20 per second (only alert message)
* rate limit alert when your request messages over 200 per minute (only alert message)

## v3.46.1 (2021-10-06)

### New Features
* Support MWallet related channels

## 1.3.0 (2020-08-18)

### Bug Fixes
* align json fields of open orders with MAX Rest API v2
* check ip if it is in trusted ip list from API key settings
