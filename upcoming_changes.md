## Upcomping Changes

### Changes (2027-01-06)
#### Per-subscription results for `sub` and `unsub`
- `sub` and `unsub` responses will report every subscription that did not take effect in a new `failed` field: its position in your `subscriptions` array (`index`), a `code` such as `invalid_market` or `subscribe_failed`, and a message. A response in which every subscription takes effect stays unchanged.
- `s` in `subscribed` will list only the subscriptions that took effect, each once.
- When some subscriptions of a command fail, you will receive the `subscribed` or `unsubscribed` message first, then a single `error` message for the failed subscriptions.
- When no subscription of a `sub` command takes effect, you will receive only the `error` message, carrying `failed`, and no `subscribed` message.
- An `unsub` subscription without a `channel` will be reported as failed.
- Channel, market and resolution values repeated in error messages will be cut to 32 characters, followed by `...`.
