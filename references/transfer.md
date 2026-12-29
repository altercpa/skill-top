# Transfer

Hand over a bot (with all of its campaigns) or a single campaign to another
account — in one atomic operation. See also: [Transfer guide](https://docs.altercpa.top/en/guide/transfer/).

All requests are authenticated (your API key). The `token`
and `resolve` endpoints work on any plan; `bot`, `camp`, `targets` and `move` require
your own subscription to be active (a free-plan period counts). Every response is HTTP 200 with an
`application/json` body; success or failure is determined by the `status` field,
not by the HTTP code.

---

<a id="how-it-works"></a>

## How the transfer works

The transfer uses a **transfer token** — a 32-character hexadecimal code held by
each user, separate from the API key. It identifies the recipient without revealing
their Telegram ID or username. The sender obtains the recipient's transfer token
out of band (for example, via direct message), checks it with
[resolve](transfer.md#transfer-resolve) to confirm the transfer is possible,
and then calls the transfer endpoint.

**Acceptance conditions** are checked before any data is moved:

- The recipient must have an **active** subscription at the moment of the transfer — any plan, a free one included, as long as its period has not expired (otherwise `unpaid`).
- The recipient must have **enough free campaign slots** for the campaigns being
  transferred.

In addition, the **sender** must have an active subscription too: the `bot` and
`camp` endpoints return `unpaid` before they run if it has lapsed.

**The fate of leads** is controlled by the `leads` parameter, which is **optional**
and defaults to `0`:

- `leads=1` (any non-zero value) — all leads, statistics, and history are
  re-attributed to the recipient.
- `leads=0` (the default when the parameter is omitted) — all leads of the
  transferred campaigns and their related records are **permanently deleted**. To
  keep the leads, you must pass `leads=1` explicitly.

**Postbacks** are controlled by the optional `keep_postbacks` parameter. By default they
are cleared and the recipient's global postbacks apply to the campaigns; custom events
that move with a bot stay but are disabled until the recipient sets their URLs and enables them. With
`true` the recipient sees your postback URLs, including any token in them. Postbacks already
queued for leads you hand over (`leads=1`) still go to their original URLs. The
[postback log](leads-stats.md) of those leads, queued postbacks included, moves to the
recipient only with `keep_postbacks=true`; otherwise it stays with you. The tracker flow
is never transferred.

All write operations run inside a single database transaction. Messages still
queued for sending to the moved leads are dropped in either case.

**CRM on transfer.** If the transferred bot has CRM enabled, its dialogs and logged
events follow the same `leads` choice (moved to the recipient or deleted) and are
**detached from your operators**; custom event definitions always move with the bot
(their postback URLs only with `keep_postbacks=true`).
The bot is removed from your teams (your operators lose access at once) and CRM mode
is switched off on it — the recipient re-enables it. When transferring a **single
campaign**, dialogs stay with the previous bot (which stays with you); with `leads=0`
the events tied to the deleted leads are removed as well.

---

<a id="transfer-token"></a>

## Get your transfer token

`GET /api/transfer/token.json`

Returns your current transfer token. If a token has not been generated yet, it is
created and stored on first access. Share it with whoever wants to hand a bot or a
campaign over to you.

```json
{ "status": "ok", "token": "YOUR_TRANSFER_TOKEN" }
```

| Error | Meaning |
|---|---|
| `db` | Database error while reading or saving the token |

---

<a id="transfer-token-regen"></a>

## Regenerate the transfer token

`POST /api/transfer/token.json`

Generates a new 32-character transfer token. The old token stops working
immediately — any transfer a sender initiated with the old token will fail with a
`notfound` error.

```json
{ "status": "ok", "token": "NEW_TRANSFER_TOKEN" }
```

| Error | Meaning |
|---|---|
| `db` | Database error while updating the token |

---

<a id="transfer-resolve"></a>

## Resolve the recipient

`GET /api/transfer/resolve.json`

Looks up an account name by its transfer token and checks acceptance readiness.
Call it before [transfer/bot](transfer.md#transfer-bot) or
[transfer/camp](transfer.md#transfer-camp) to make sure the transfer is
possible.

| Parameter | Required | Description |
|---|---|---|
| `token` | ✓ | The recipient's transfer token |

```json
{
  "status": "ok",
  "name": "Ivan Petrov",
  "paid": true,
  "slots": 12
}
```

`name` is the recipient account's display name. `paid` tells whether the recipient's
subscription is active **right now** (any plan, a free one included): it is `false`
once the period has expired. `slots` is the number of free campaign slots:

| `slots` value | Meaning |
|---|---|
| `-1` | Unlimited plan |
| `0` | No free slots: the subscription is not active (`paid: false`), or the plan is already full |
| `> 0` | Plan limit minus the recipient's number of non-deleted campaigns |

An account that is over its limit (after a downgrade, say) reports `0`, so `-1` always
means unlimited; the transfer itself always enforces the limit.

| Error | Meaning |
|---|---|
| `func` | The `token` parameter was not passed or is empty |
| `notfound` | No account found with this transfer token |
| `self` | This is your own transfer token |
| `db` | Database error during the lookup |

---

<a id="transfer-bot"></a>

## Transfer a bot

`POST /api/transfer/bot.json`

Transfers a bot and **all** of its non-deleted campaigns to the recipient. Each
campaign's leads are re-attributed or deleted depending on `leads`, and the journal
history follows the bot to its new owner.

| Parameter | Required | Description |
|---|---|---|
| `bot` | ✓ | Bot ID (you must own it) |
| `token` | ✓ | The recipient's transfer token |
| `leads` | | `1` — re-attribute leads to the recipient; `0` (default) — delete them permanently |
| `keep_postbacks` | | `true`: keep the own postbacks of the campaigns and of the bot's custom events; `false` (default): clear them |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | `bot` or `token` not passed |
| `self` | This is your own transfer token — you can't transfer to yourself |
| `access` | You are not the owner of this bot |
| `notfound` | The transfer token does not match any account |
| `unpaid` | Your subscription is inactive, or the recipient has no active subscription |
| `quarantine` | The recipient's account can't receive a bot: it is under moderation review or blocked |
| `limit` | The recipient does not have enough free slots for the transferred campaigns |
| `held` | The bot or one of its campaigns is frozen by moderation, or your account is under moderation review |
| `busy` | The bot or a campaign changed meanwhile — retry |
| `db` | Database or transaction error |

---

<a id="transfer-camp"></a>

## Transfer a campaign

`POST /api/transfer/camp.json`

Transfers a single campaign to the recipient. The recipient must have an active bot
that is an administrator of the campaign's chat — a suitable bot is picked
automatically and becomes the campaign's new bot.

A sent picture exists only inside the old bot, so before the campaign changes bots we
download its pictures (welcome, screens, follow-up messages) through the old bot; the new
bot uploads them on its first send. Nothing is posted to the channel. If Telegram says for
certain that the old bot can't hand a picture out, the call fails with `media_lost` and
nothing changes: retry later, or repeat it with `drop_media=1` to transfer without those
pictures.

| Parameter | Required | Description |
|---|---|---|
| `camp` | ✓ | Campaign ID (you must own it) |
| `token` | ✓ | The recipient's transfer token |
| `leads` | | `1` — re-attribute leads (and rebind them to the new bot); `0` (default) — delete them permanently |
| `keep_postbacks` | | `true`: keep the campaign's own postbacks; `false` (default): clear them |
| `drop_media` | | `1` — go on even if some pictures can no longer be copied |

```json
{ "status": "ok", "media_lost": false }
```

`media_lost` is `true` only when `drop_media=1` really left pictures behind.

| Error | Meaning |
|---|---|
| `func` | `camp` or `token` not passed |
| `self` | This is your own transfer token — you can't transfer to yourself |
| `access` | You are not the owner of this campaign |
| `notfound` | The transfer token does not match any account |
| `unpaid` | Your subscription is inactive, or the recipient has no active subscription |
| `limit` | The recipient has no free slot for the campaign |
| `nobot` | The recipient has no active bot that is an administrator of this campaign's chat |
| `held` | The campaign or its bot is frozen by moderation, or your account is under moderation review |
| `media_lost` | Some pictures can't be copied from the old bot; nothing changed |
| `busy` | More than 10 campaign transfers/moves per minute, the media couldn't be copied just now, or the campaign changed meanwhile — retry shortly |
| `db` | Database or transaction error |

---

<a id="transfer-self"></a>

## Move a campaign between your own bots

Re-points a campaign to **another of your own bots** (same owner) — for example, if
the previous bot stopped working (lost admin rights or its token was revoked) and
another of your bots already administers the same group/channel. The recipient
doesn't change, so no token and no payment/slot checks are needed, and **leads are
always kept** (the `leads` parameter is not used here).

In one transaction the following move to the new bot: the campaign itself, the chat's
organic journal history, the CRM dialogs of the campaign's subscribers (for operator
chat to keep working, the new bot must be in the operator's team) and any in-flight
group cleanup. Pictures are downloaded through the **previous** bot (this works even if
it merely lost group admin) and the new bot uploads them on its first send; if the
previous bot can no longer hand them out, the move fails with `media_lost` until you
retry with `drop_media=1`. Messages still queued for sending are dropped. A campaign (or
its bot) frozen by moderation is not eligible for the move.

---

<a id="transfer-targets"></a>

## Bots available for the move

`GET /api/transfer/targets.json`

Returns your **other** active bots that administer the campaign's chat — the valid
destinations for the move.

| Parameter | Required | Description |
|---|---|---|
| `camp` | ✓ | Campaign ID (you must own it) |

```json
{
  "status": "ok",
  "data": [
    { "id": 9, "name": "Backup Bot", "username": "mybackupbot" }
  ]
}
```

`data` is an array (may be empty if there are no suitable bots).

| Error | Meaning |
|---|---|
| `func` | `camp` equals `0` |
| `access` | The campaign isn't yours |
| `busy` | More than 20 requests per minute |
| `db` | Database error |

---

<a id="transfer-move"></a>

## Move a campaign to your bot

`POST /api/transfer/move.json`

Re-points the campaign to the specified bot of yours (one of the
[available destinations](transfer.md#transfer-targets)).

| Parameter | Required | Description |
|---|---|---|
| `camp` | ✓ | Campaign ID (you must own it) |
| `bot` | ✓ | The ID of your active bot that administers the campaign's chat, different from the current one |
| `drop_media` | | `1` — go on even if some pictures can no longer be copied |

```json
{ "status": "ok", "media_lost": false }
```

`media_lost` is `true` only when `drop_media=1` really left pictures behind.

| Error | Meaning |
|---|---|
| `func` | `camp` or `bot` not passed, or the same bot given (a no-op move) |
| `access` | The campaign isn't yours |
| `held` | The campaign or its current bot is frozen by moderation |
| `notadmin` | The target bot is not an active administrator of the chat |
| `media_lost` | Some pictures can't be copied from the previous bot; nothing changed |
| `busy` | More than 10 campaign transfers/moves per minute, the media couldn't be copied just now, or the campaign changed meanwhile — retry shortly |
| `db` | Database or transaction error |
