# Bots

Calls for connecting your Telegram bots: they greet subscribers and track joins to your chats. The bot's description and
avatar and the choice of a chat for a new campaign are here too. An active subscription is required, the free plan
included; without one the calls return `unpaid`.

**Typical task:** connect a bot and find a chat for a campaign.

```bash
AUTH="Authorization: Bearer 3f9a1c…b07e"

# 1. Connect the bot and note data.id from the response
curl -H "$AUTH" "https://my.altercpa.top/api/bots/add.json" \
     -d "token=1234567890:AABBCCdd…"

# 2. Make the bot an administrator of the channel or group in Telegram

# 3. Get the chat ID
curl -H "$AUTH" "https://my.altercpa.top/api/bots/chats.json?id=7"
```

Then pass the bot and chat IDs to [campaign creation](campaigns.md#camp-add).

In GET calls that take a bot `id`, pass the key in the header: the `?id=` parameter is already taken
([details](authentication.md#api-key)). Common errors are described in
[Authentication & conventions](authentication.md#errors).

---

<a id="bots-list"></a>

## Bots list

`GET /api/bots/list.json`

Returns your bots, newest first, without disconnected ones. No parameters.

```json
{
  "status": "ok",
  "data": [
    {
      "id": 7,
      "tg": 7123456789,
      "username": "YourBot",
      "name": "Your Bot",
      "status": 0,
      "created": 1746100800,
      "default_campaign": 0
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `id` | Bot ID in AlterCPA TOP. The other calls take this one |
| `tg` | Bot ID in Telegram |
| `username`, `name` | `@username` without the `@`, and the bot's name |
| `status` | Status, see below |
| `created` | When the bot was connected |
| `default_campaign` | ID of the [default campaign](#bots-default), `0` if none is chosen |

Names are checked against Telegram at most once every 5 minutes. Such a request can take up to 5 seconds longer than usual.

| `status` | Meaning |
|---|---|
| `0` | Active |
| `1` | Stopped, does not greet subscribers |
| `2` | Token rejected: it was revoked or the bot was deleted in Telegram. [Connect the bot](#bots-add) with a new token |
| `4` | Sleeping: the subscription has ended. Wakes up after payment |
| `5` | Under review, does not greet subscribers. What to do is described in [Connect a bot](#bots-add) |

| Error | Meaning |
|---|---|
| `db` | Temporary error, retry the request |

---

<a id="bots-add"></a>

## Connect a bot

`POST /api/bots/add.json`

Connects a bot by its token from @BotFather. The same call replaces a revoked token and brings back a disconnected bot.

| Parameter | Required | Description |
|---|---|---|
| `token` | ✓ | Bot token, for example `1234567890:AABBCCdd…` |

```json
{
  "status": "ok",
  "data": {
    "id": 7,
    "tg": 7123456789,
    "username": "YourBot",
    "name": "Your Bot",
    "status": 0,
    "created": 0,
    "default_campaign": 0
  }
}
```

`created` and `default_campaign` are always `0` in this response, even for a bot that was already connected. The
[bots list](#bots-list) returns the real values. The response can take up to 30 seconds, so allow for it in your timeout.

> [!WARNING]
> **The bot's updates will start coming to us**
>
> Connecting replaces the bot's webhook. If the bot already works in another service, that service stops receiving messages.

**Reconnecting.** A bot is recognised by its Telegram ID, so no duplicate appears: the `id`, campaigns and leads are kept,
and the status becomes `0`. This works both with the same token and with a new one after the old one was revoked.

**Status `5`.** The bot is connected but has been sent for review. Correct the bot's name, description and commands in
Telegram and connect it again with the same token. If the status does not change, write to @altercpachat.

| Error | Meaning |
|---|---|
| `token` | The token is missing, or Telegram did not confirm it: it is invalid, revoked or Telegram did not respond |
| `exists` | The bot belongs to another account, even if it was disconnected there |
| `quarantine` | Your account is under review: you can only connect a bot from [your list](#bots-list) |
| `webhook` | Telegram accepted the token but not the address for updates. A new bot will not appear in the list; one that was already connected works as before. Retry the request |
| `busy` | More than 20 attempts per minute, or this bot is being connected right now |
| `func` | Internal error, contact support |
| `db` | Temporary error, retry the request |

---

<a id="bots-chats"></a>

## Chats where the bot is an administrator

`GET /api/bots/chats.json`

Returns the channels and groups where the bot is an administrator and does not have a campaign yet. This is where you get
`chat` for a [new campaign](campaigns.md#camp-add).

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Bot ID |

```json
{
  "status": "ok",
  "data": [
    { "id": -1001234567890, "title": "My Channel", "type": "channel" }
  ]
}
```

`type`: `channel`, `group` or `supergroup`. The most recently added chat comes first. An empty array means that the bot is
not an administrator anywhere or all its chats are taken.

- **A chat appears** when a connected bot is given administrator rights or they are changed. If the chat you need is
  missing, remove the rights and grant them again.
- **A chat is hidden** while this bot has a non-deleted campaign on it, including a paused one. Campaigns of your other
  bots are not taken into account.
- **The API does not prevent a second campaign on the same chat**, so take chats only from this list.

| Error | Meaning |
|---|---|
| `func` | The bot `id` is missing |
| `access` | The bot was not found or is not yours |
| `db` | Temporary error, retry the request |

---

<a id="bots-campaigns"></a>

## Bot campaigns

`GET /api/bots/campaigns.json`

Returns the bot's non-deleted campaigns, newest first. It is a short list for choosing the
[default campaign](#bots-default); the [campaign list](campaigns.md#camp-list) returns all fields.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Bot ID |

```json
{
  "status": "ok",
  "data": [
    { "id": 5, "name": "Channel, July", "status": 0 }
  ]
}
```

`status`: `0` active, `1` paused, `3` sleeping, `4` under review. If there are no campaigns, the array is empty.

| Error | Meaning |
|---|---|
| `func` | The bot `id` is missing |
| `access` | The bot was not found or is not yours |
| `db` | Temporary error, retry the request |

---

<a id="bots-default"></a>

## Default campaign

`POST /api/bots/default.json`

Chooses the campaign for people who open the bot for the first time without a code in the link, with a plain `/start`. If
none is chosen or the chosen one is not active at the moment, the bot's newest active campaign is used. A subscriber who
has already come through a campaign's link sees that campaign's welcome again.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Bot ID |
| `campaign` | | ID of a non-deleted campaign of this bot. `0` clears the choice, as does a request without this parameter |

```json
{ "status": "ok" }
```

If you pause the chosen campaign and then resume it, the choice takes effect again by itself.

| Error | Meaning |
|---|---|
| `func` | The bot `id` is missing |
| `access` | The bot was not found or is not yours, or the campaign is deleted or belongs to another bot |
| `db` | Temporary error, retry the request |

---

<a id="bots-del"></a>

## Disconnect a bot

`POST /api/bots/del.json`

Disconnects the bot: it disappears from the list and stops greeting subscribers. Leads, the journal and statistics remain.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Bot ID |

```json
{ "status": "ok" }
```

The bot's campaigns are not deleted and keep their status: traffic through their links is not counted, yet they still take
up slots in the plan limit. [Move them](transfer.md#transfer-move) to another bot or
[delete them](campaigns.md#camp-del). You can bring the bot back by [reconnecting it](#bots-add).

| Error | Meaning |
|---|---|
| `func` | The bot `id` is missing |
| `access` | The bot was not found or is not yours |
| `db` | Temporary error, retry the request |

---

<a id="bots-profile"></a>

## Bot profile

`GET /api/bots/profile.json`

Reads the bot's current name, description and short description from Telegram.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Bot ID |

```json
{
  "status": "ok",
  "data": {
    "name": "Your Bot",
    "description": "Press Start to get the link to the channel.",
    "short_description": "Channel access"
  }
}
```

Subscribers see `description` in an empty chat with the bot and `short_description` in the bot's profile.

| Error | Meaning |
|---|---|
| `func` | The bot `id` is missing |
| `access` | The bot was not found or is not yours |
| `busy` | More than 30 requests per minute |
| `tg` | Telegram did not respond or rejected the request, for example because the token was revoked |
| `db` | Temporary error, retry the request |

---

<a id="bots-profile-set"></a>

## Save bot profile

`POST /api/bots/profile.json`

Writes the bot's name, description and short description to Telegram.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Bot ID |
| `name` | | Bot name, up to 64 characters in Telegram |
| `description` | | Description, up to 512 characters |
| `short_description` | | Short description, up to 120 characters |

> [!WARNING]
> **Pass all three texts**
>
> They are sent on every call. A field you leave out is sent empty and erases the previous text. Read the
> [current values](#bots-profile) first.

```json
{ "status": "ok" }
```

The texts are sent one after another: name, description, short description. If Telegram rejects one of them, `tg` is
returned, but those sent before it are already saved. After the call, check the status in the [bots list](#bots-list): `5`
means the bot was sent for review even though the response was `ok`.

| Error | Meaning |
|---|---|
| `func` | The bot `id` is missing |
| `access` | The bot was not found or is not yours |
| `busy` | More than 20 saves per minute |
| `tg` | Telegram rejected one of the texts, for example because it is too long, or did not respond |
| `db` | Temporary error, retry the request |

---

<a id="bots-photo"></a>

## Bot avatar

`POST /api/bots/photo.json`

Sets the bot's profile photo in Telegram. The request is sent as `multipart/form-data`.

| Parameter | Required | Description |
|---|---|---|
| `file` | ✓ | JPEG image. The whole request is at most 5 MiB |
| `id` | ✓ | Bot ID, a form field |

```bash
curl -H "Authorization: Bearer 3f9a1c…b07e" \
     "https://my.altercpa.top/api/bots/photo.json" \
     -F id=7 -F file=@avatar.jpg
```

```json
{ "status": "ok" }
```

The file is not converted: Telegram may refuse another format, in which case `tg` is returned.

| Error | Meaning |
|---|---|
| `busy` | More than 20 uploads per hour, failed ones count too |
| `size` | The request is larger than 5 MiB or was not sent as `multipart/form-data` |
| `func` | The bot `id` or `file` is missing |
| `access` | The bot was not found or is not yours |
| `tg` | Telegram did not accept the photo or did not respond |
| `db` | Temporary error, retry the request |
