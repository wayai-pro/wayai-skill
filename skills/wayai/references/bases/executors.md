# Signed webhooks: the SDK

Open this when a service of yours sends a delivery to a [webhook automation](../automations.md#webhook-triggers) with
`auth: hmac`, or checks a request that carries an `X-Data-Signature`.

**Do not write the signature by hand.** Constant-time comparison, the age of a request and the exact bytes of the body are easy
to get wrong. Use the package, which needs nothing else and runs wherever Web Crypto does:

```bash
npm i @wayai/executor-sdk
```

`signRequest` makes the headers of a request that you send. `verify` checks one that you receive, and `createExecutor` does it
for a whole handler, repeats included. How to call them is in the package's own README.

| Header | Meaning |
|---|---|
| `X-Data-Signature` | `v1,<lowercase-hex HMAC-SHA256>`. Several, with a space between them, while a secret is changed: one that matches is enough |
| `X-Data-Timestamp` | Unix **seconds**. The receiver refuses one that is too old |
| `X-Data-Id` | The id of the message, part of what is signed |
| `X-Data-Idempotency-Key` | Optional: the same on each repeat of one intent |

```
canonical = ["v1", id, timestamp, method, path, body].join("\n")
signature = HMAC-SHA256(secret, canonical)   → lowercase hex
```

`path` is the path with its query, and `body` the exact bytes sent: read them before anything parses the JSON.

The [API channel](../connections.md#api-channel)'s webhooks are signed in another way (`x-wayai-signature`): a check written for one refuses the other.

A base of the [earlier form](README.md#a-base-of-the-earlier-form) signs its webhooks with these headers too.
