# Transfer

These methods hand over a bot with all its campaigns, or a single campaign, to another account, and
move a campaign to another bot of yours. The same actions in the web dashboard are described in the
[transfer guide](https://docs.altercpa.top/en/guide/transfer/).

<a id="recipe"></a>

## Typical task: transfer a bot

Ask the recipient for their transfer token and check whose it is. In the examples
`3f9a1c…b07e` is your API key and `RECIPIENT_TOKEN` is the recipient's token:

```bash
curl -H "Authorization: Bearer 3f9a1c…b07e" \
     "https://my.altercpa.top/api/transfer/resolve.json?token=RECIPIENT_TOKEN"
# {"status":"ok","name":"Ivan Petrov","paid":true,"slots":12}
```

If the name is right, `paid` is `true` and `slots` is enough for all the bot's campaigns (`-1` means
no limit), transfer it:

```bash
curl -H "Authorization: Bearer 3f9a1c…b07e" \
     -d "bot=42" -d "token=RECIPIENT_TOKEN" -d "leads=1" \
     "https://my.altercpa.top/api/transfer/bot.json"
# {"status":"ok"}
```

> [!WARNING]
> **Leads are deleted by default**
>
> Without `leads=1` the leads of the transferred campaigns and their statistics are deleted permanently.

---

<a id="how-it-works"></a>

## How the transfer works

**A transfer token** is a 32-character code the sender uses to specify the recipient. It is not an
API key: it gives no access to the account and does not reveal the Telegram ID or username. Everyone
gets their own token with [transfer/token](#transfer-token).

**The sender's subscription.** `token` and `resolve` always work. The other methods need an active
subscription; the free plan is fine. After it ends, requests with an API key still go through during
the [grace period](authentication.md#errors), then return `unpaid`.

**Conditions for the recipient.** Their subscription must be active at the moment of the transfer,
also on any plan but with no grace period (`unpaid`), and the transferred campaigns must fit into
their plan's limit (`limit`).

**Switch values.** `leads` and `keep_postbacks` are turned on with `1`, `true`, `yes`
or `on`, and off with `0`, `false`, `no` or `off`; without the parameter the switch is off. For any
other value, an empty one included, the API returns `func` and transfers nothing. The same happens with two
different values for one switch and with a body that is neither JSON nor a form (`multipart/form-data` included).

**Leads** (`leads`):

- `1`: the leads, their history and statistics go to the recipient.
- `0`, the default: the leads of the transferred campaigns, their journal, postbacks and statistics
  are deleted permanently.

**Postbacks** (`keep_postbacks`):

- `0`, the default: the campaigns' templates are cleared and the recipient's global postbacks
  apply. The bot's custom events move without a URL and disabled: the recipient sets their own
  address and enables them.
- `1`: the URLs are kept. Conversions will go to your tracker, and the recipient will see the
  addresses, including the token if they contain one.
- With `leads=1`, postbacks already waiting to be sent go to their previous addresses in any case.
  [Postback log](leads-stats.md#postback-list) records move to the recipient only with
  `keep_postbacks=1`, otherwise they stay with you.

**What is not transferred.** The tracker flow is always detached, and the recipient creates their own.
Manual broadcasts stay with you. Messages waiting to be sent to the transferred leads are cancelled.

**CRM when transferring a bot.** Dialogs and sent events follow the `leads` choice: they move without
being tied to your operators, or are deleted. The bot disappears from your teams, and the CRM is
turned off for it; the recipient turns it on themselves.

**CRM when transferring a campaign.** Dialogs stay with you, on the previous bot. Sent events
also stay, and with `leads=0` they are deleted along with the leads.

A transfer is carried out completely or not at all: on any error the bot, campaigns and leads
stay with you.

---

<a id="transfer-token"></a>

## Get your transfer token

`GET /api/transfer/token.json`

Returns your transfer token, creating it on the first request. Give this token to whoever is
transferring a bot or campaign to you.

No parameters.

```json
{ "status": "ok", "token": "YOUR_TRANSFER_TOKEN" }
```

| Error | Meaning |
|---|---|
| `db` | Temporary error, retry the request |

---

<a id="transfer-token-regen"></a>

## Reset the transfer token

`POST /api/transfer/token.json`

Creates a new token. The previous one stops working immediately: requests with it return `notfound`.

No parameters.

```json
{ "status": "ok", "token": "NEW_TRANSFER_TOKEN" }
```

| Error | Meaning |
|---|---|
| `db` | Temporary error, retry the request |

---

<a id="transfer-resolve"></a>

## Look up the recipient

`GET /api/transfer/resolve.json`

Shows whose token it is and whether the account is ready to accept campaigns. Call it before
[transfer/bot](#transfer-bot) and [transfer/camp](#transfer-camp).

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

`name` is the recipient's account name, `paid` is whether their subscription is active right now (the
free plan counts too). `slots` is how many more campaigns they can accept:

| `slots` | Meaning |
|---|---|
| `-1` | No limit |
| `0` | No room: the plan's limit is used up or the subscription is not active |
| `> 0` | Free slots. All campaigns except deleted ones count towards the limit |

`resolve` does not check the rest: whether the recipient has a suitable bot (`nobot`) and whether the
account can accept a bot (`quarantine`) becomes clear only during the transfer.

| Error | Meaning |
|---|---|
| `func` | `token` is missing |
| `notfound` | No account with this transfer token was found |
| `self` | This is your own transfer token |
| `db` | Temporary error, retry the request |

---

<a id="transfer-bot"></a>

## Transfer a bot

`POST /api/transfer/bot.json`

Transfers a bot and **all** its campaigns except deleted ones, together with screens and triggered
messages. The bot's token and pictures keep working, nothing needs changing. The bot's activity
journal goes to the recipient in full. Leads and statistics of previously deleted campaigns
stay with you whatever `leads` is.

| Parameter | Required | Description |
|---|---|---|
| `bot` | ✓ | ID of your bot |
| `token` | ✓ | The recipient's transfer token |
| `leads` | | `1`: transfer the leads to the recipient; `0` (default): delete them permanently |
| `keep_postbacks` | | `1`: keep the postback URLs of the campaigns and custom events; `0` (default): clear them |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | `bot` or `token` is missing, or the value of `leads` or `keep_postbacks` is not recognised |
| `self` | This is your own token |
| `access` | The bot is not yours or does not exist |
| `notfound` | No account with this token was found |
| `unpaid` | Your subscription or the recipient's is not active |
| `quarantine` | The recipient's account can't accept bots right now: it is under review or blocked |
| `limit` | The bot's campaigns don't fit into the recipient's limit |
| `held` | The bot, one of its campaigns or your account is under review |
| `busy` | The bot changed during the transfer: retry the request |
| `db` | Temporary error, retry the request |

---

<a id="transfer-camp"></a>

## Transfer a campaign

`POST /api/transfer/camp.json`

Transfers one campaign together with its screens and triggered messages. The recipient must have an
active bot with administrator rights in the campaign's chat. The bot is picked automatically, at
random if several are suitable.

**Links.** The bot name in the deep link changes, so after the transfer the recipient needs to take
the updated link and replace it in their ads.

**Pictures.** We download pictures that have already been sent (welcome message, screens, triggered
messages) through the previous bot, and the new bot uploads them on its first send. Nothing is posted
to the channel. The request can take about a minute, so give your client a generous timeout.

If Telegram won't give a picture back, you get `media_lost` and nothing changes. Retry later
or send `drop_media=1` to continue without it.

| Parameter | Required | Description |
|---|---|---|
| `camp` | ✓ | ID of your campaign |
| `token` | ✓ | The recipient's transfer token |
| `leads` | | `1`: transfer the leads to the recipient; `0` (default): delete them permanently |
| `keep_postbacks` | | `1`: keep the campaign's postback URLs; `0` (default): clear them |
| `drop_media` | | `1`: continue without the pictures that could not be downloaded; `0` by default |

```json
{ "status": "ok", "media_lost": false }
```

`media_lost: true` means that some pictures were lost because of `drop_media=1`.

| Error | Meaning |
|---|---|
| `func` | `camp` or `token` is missing, or the value of `leads` or `keep_postbacks` is not recognised |
| `self` | This is your own token |
| `access` | The campaign is not yours or does not exist |
| `notfound` | No account with this token was found |
| `unpaid` | Your subscription or the recipient's is not active |
| `limit` | The recipient has no room for another campaign |
| `nobot` | The recipient has no active bot with administrator rights in the campaign's chat |
| `held` | The campaign, its bot or your account is under review |
| `media_lost` | Some pictures can't be downloaded through the previous bot; nothing changed |
| `busy` | More than 10 `transfer/camp` and `transfer/move` calls per minute (shared limit), another transfer is already in progress, the pictures could not be downloaded just now, or the campaign changed. Wait a minute and retry |
| `db` | Temporary error, retry the request |

---

<a id="transfer-self"></a>

## Move a campaign between your own bots

If a bot lost its administrator rights or its token was revoked, you can move the campaign to
another bot of yours that already administers the same chat. First get the suitable bots
with [transfer/targets](#transfer-targets), then call [transfer/move](#transfer-move).

No recipient token is needed here, and the campaign limit is not checked. Settings, postbacks, the
tracker flow, leads and statistics are kept; a move has no `leads` or `keep_postbacks` parameters.

- **Links** change: the deep link will carry the new bot's name, so replace the link wherever you
  entered it yourself. In a flow created with [`camp/flow`](campaigns.md#camp-flow) it changes by
  itself; if the tracker did not respond, repeat [`camp/flowsync`](campaigns.md#camp-flowsync).
- **Pictures** are downloaded through the previous bot, as [when transferring a campaign](#transfer-camp).
  It doesn't need administrator rights for this, but it does need a working token.
- **CRM dialogs** of the campaign's subscribers move to the new bot. Operators will see them if the new
  bot [is in their team](crm.md#crm-team-bots). If a subscriber already has a dialog with the new
  bot, the old one stays on the previous bot.
- **Messages waiting to be sent** are cancelled, and a group cleanup already started continues through
  the new bot.

---

<a id="transfer-targets"></a>

## Bots available for the move

`GET /api/transfer/targets.json`

Your other active bots with administrator rights in the campaign's chat, newest first.

| Parameter | Required | Description |
|---|---|---|
| `camp` | ✓ | ID of your campaign |

```json
{
  "status": "ok",
  "data": [
    { "id": 9, "name": "Backup Bot", "username": "mybackupbot" }
  ]
}
```

An empty `data` means there are no suitable bots: add a bot to the campaign's chat as an administrator.

| Error | Meaning |
|---|---|
| `func` | `camp` is missing |
| `access` | The campaign is not yours or does not exist |
| `busy` | More than 20 requests per minute |
| `db` | Temporary error, retry the request |

---

<a id="transfer-move"></a>

## Move a campaign to your bot

`POST /api/transfer/move.json`

Moves the campaign to the specified bot from the [available](#transfer-targets) ones.

| Parameter | Required | Description |
|---|---|---|
| `camp` | ✓ | ID of your campaign |
| `bot` | ✓ | ID of another active bot of yours that is an administrator of the campaign's chat |
| `drop_media` | | `1`: continue without the pictures that could not be downloaded; `0` by default |

```bash
curl -H "Authorization: Bearer 3f9a1c…b07e" -d "camp=5" -d "bot=9" \
     "https://my.altercpa.top/api/transfer/move.json"
```

```json
{ "status": "ok", "media_lost": false }
```

`media_lost: true` means that some pictures were lost because of `drop_media=1`.

| Error | Meaning |
|---|---|
| `func` | `camp` or `bot` is missing, or the campaign is already on this bot |
| `access` | The campaign is not yours or does not exist |
| `held` | The campaign or its current bot is under review |
| `notadmin` | The bot is not yours, not active or not an administrator of the chat |
| `media_lost` | Some pictures can't be downloaded through the previous bot; nothing changed |
| `busy` | More than 10 `transfer/camp` and `transfer/move` calls per minute (shared limit), another transfer is already in progress, the pictures could not be downloaded just now, or the campaign changed. Wait a minute and retry |
| `db` | Temporary error, retry the request |
