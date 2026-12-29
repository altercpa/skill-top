# Bots

Connecting and managing the Telegram bots that greet subscribers and track joins
to your chats, plus editing the bot profile (name, description, avatar).

Every endpoint in this section requires authentication with your API key
(see [Profile and API key](profile.md#profile-apikey)) **and an active
subscription** (a free-plan period counts). Without a subscription the request returns the `unpaid` error; with a
missing or invalid key — `key`; for a banned account — `ban`.

GET calls that take an `id` parameter (the bot ID) must carry the API key in the
`Authorization: Bearer` header: the `?id=` form of the key would collide with that
parameter. POST calls may keep the key in `?id=` and send the bot ID in the body (see
[Authentication](authentication.md#api-key)).

Every response is HTTP 200 with `Content-Type: application/json`. Success or failure
is signalled by the `status` field in the body, not by the HTTP code. An error always
comes back as `{"status":"error","error":"<code>"}`.

---

<a id="bots-list"></a>

## Bots list

`GET /api/bots/list.json`

Returns the bots connected to your account, sorted newest to oldest. Soft-deleted bots
(status `3`) are excluded from the list. When the list is opened, bot names and
`@username`s are synced in the background with Telegram (at most one sweep per user
every 5 minutes), so a bot renamed in Telegram is picked up without a manual
reconnect.

```json
{
  "status": "ok",
  "data": [
    {
      "id": 7,
      "tg": 7123456789,
      "username": "mytrackbot",
      "name": "My Tracking Bot",
      "status": 0,
      "created": 1746100800,
      "default_campaign": 0
    }
  ]
}
```

`data` is an array (empty `[]` when there are no bots). The `created` field is Unix
time in seconds (an integer), not a date string. The `default_campaign` field is the
id of the [default campaign](bots.md#bots-default) launched when the bot is
opened without a campaign code; `0` means none is pinned (the newest active campaign is
used instead).

| `status` | Meaning |
|---|---|
| `0` | Active |
| `1` | Disabled |
| `2` | Token rejected: Telegram no longer accepts it (revoked, or the bot deleted). Connect the bot again with a new token |
| `4` | Sleep (paused because the subscription lapsed; resumes on renewal) |
| `5` | Under review: the bot isn't serving (see [Connect a bot](#bots-add)) |

| Error | Meaning |
|---|---|
| `db` | Database error |

---

<a id="bots-add"></a>

## Connect a bot

`POST /api/bots/add.json`

Connects a bot by its BotFather token. The token is validated via the Telegram API
(`getMe`), stored encrypted, and then a webhook is registered to receive updates.

| Parameter | Required | Description |
|---|---|---|
| `token` | ✓ | Bot token from @BotFather, e.g. `1234567890:AABBCCdd…` |

```json
{
  "status": "ok",
  "data": {
    "id": 7,
    "tg": 7123456789,
    "username": "mytrackbot",
    "name": "My Tracking Bot",
    "status": 0,
    "created": 0,
    "default_campaign": 0
  }
}
```

`created` is not filled in this response (`0`). `status` is normally `0`; `5` means
the bot was saved but put under review and doesn't greet subscribers. Clean up its
name and description in Telegram, then connect it again with the same token — the
review is lifted once the texts are clean.

**Recovery on re-adding:** if you previously disconnected this bot and add the same
token again, the existing record is reactivated (status becomes active) — no duplicate
is created, and the bot's campaigns are preserved. A token already linked to another
account is rejected.

**New token:** after revoking a token in BotFather, send the new one here. It is the same
bot, so the same record is updated, the status returns to `0` and its campaigns work
again.

| Error | Meaning |
|---|---|
| `token` | Token not provided, invalid or revoked (Telegram rejected `getMe`) |
| `exists` | This Telegram bot is already connected to another account |
| `quarantine` | Your account is under moderation review: it can't connect a bot it doesn't have, a disconnected one included. Reconnecting a bot from [your list](bots.md#bots-list) works |
| `webhook` | Token is valid, but webhook registration failed (the new record is rolled back) |
| `func` | Internal error (token encryption or client construction) |
| `busy` | More than 20 connection attempts per minute |
| `db` | Database error |

---

<a id="bots-chats"></a>

## Chats where the bot is an administrator

`GET /api/bots/chats.json`

Returns the chats where the bot is an administrator, as far as we have been told
by Telegram, **excluding** chats already occupied by one of your live campaigns (one chat — one
campaign). It is used as the selection list when creating a campaign: always take the
chat from here, the API itself doesn't refuse a second campaign on the same chat.
An empty list is normal (the bot was just added, isn't an admin anywhere, or all its
chats are already taken).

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

`data` is an array, the latest learned chat first (empty `[]` if none is known or all
chats are already taken). The `type` field is the Telegram chat type string (`channel`,
`group`, `supergroup`). A chat is listed the moment the connected bot is granted
administrator rights in it and stays listed while it has them, through disconnecting and
reconnecting the bot. If an expected chat is missing, take the bot's administrator rights
away and grant them again, then retry the request.

| Error | Meaning |
|---|---|
| `func` | Bot ID not provided or zero |
| `access` | The bot does not belong to your account |

---

<a id="bots-campaigns"></a>

## Bot campaigns

`GET /api/bots/campaigns.json`

Returns this bot's campaigns (excluding deleted ones, newest first) — the selection
list for pinning a [default campaign](bots.md#bots-default).

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Bot ID |

```json
{
  "status": "ok",
  "data": [
    { "id": 42, "name": "Summer promo", "status": 0 }
  ]
}
```

`data` is an array (empty `[]` if the bot has no campaigns). The `status` field matches
the campaign status (`0` active, `1` paused, etc.).

| Error | Meaning |
|---|---|
| `func` | Bot ID not provided or zero |
| `access` | The bot does not belong to your account |
| `db` | Database error |

---

<a id="bots-default"></a>

## Default campaign

`POST /api/bots/default.json`

Pins the campaign a bot runs when a subscriber opens it **without a campaign code** (a
plain `/start`). If no campaign is pinned, the bot's newest active campaign is used. The
pinned campaign must be one of this bot's live (non-deleted) campaigns.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Bot ID |
| `campaign` | ✓ | Campaign id to pin; `0` clears the pin (falls back to "newest active") |

```json
{ "status": "ok" }
```

The pin is advisory: if you later pause or delete the pinned campaign, the bot
gracefully falls back to the newest active one — there's no need to reset the field.

| Error | Meaning |
|---|---|
| `func` | Bot ID not provided or zero |
| `access` | The bot isn't yours, or the given campaign is not found / not on this bot / deleted |
| `db` | Database error |

---

<a id="bots-del"></a>

## Disconnect a bot

`POST /api/bots/del.json`

Soft-deletes a bot (status `3`), drops the Telegram webhook (best-effort) and clears
the cache. The record is retained for history; all leads, journal and statistics
referencing this bot remain. The bot can be reconnected — the "Recovery on re-adding"
logic applies.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Bot ID |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | Bot ID not provided or zero |
| `access` | Record not found or does not belong to your account |
| `db` | Database error |

---

<a id="bots-profile"></a>

## Bot profile

`GET /api/bots/profile.json`

Returns the bot's profile from the Telegram side (name, description and short
description), querying it directly from the Bot API (`getMyName`, `getMyDescription`,
`getMyShortDescription`). These fields are not stored in the database — Telegram is the
source of truth.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Bot ID |

```json
{
  "status": "ok",
  "data": {
    "name": "My Tracking Bot",
    "description": "This bot greets new subscribers and tracks joins.",
    "short_description": "Telegram join tracking"
  }
}
```

| Error | Meaning |
|---|---|
| `func` | Bot ID not provided/zero or internal error (token decryption) |
| `access` | Bot not found or does not belong to your account |
| `busy` | More than 30 requests per minute |
| `db` | Database error |
| `tg` | One of the Bot API requests failed |

---

<a id="bots-profile-set"></a>

## Save bot profile

`POST /api/bots/profile.json`

Saves the bot's name, description and short description by sending them to Telegram
(`setMyName`, `setMyDescription`, `setMyShortDescription`). The new name is also
mirrored into the bot record, so the [bots list](bots.md#bots-list) reflects the
change immediately.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Bot ID |
| `name` | | Bot name. Sent to Telegram as-is and mirrored to the bots list |
| `description` | | Full bot description |
| `short_description` | | Short description (the "about" text) |

All three texts are applied on every call, so send all of them: a field you leave out
counts as empty and is cleared in Telegram (read the current values with
[Bot profile](#bots-profile) first). If the new texts are put under review, the call
still returns `ok` and the bot switches to status `5` in the [bots list](#bots-list).

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | Bot ID not provided/zero or internal error (token decryption) |
| `access` | Bot not found or does not belong to your account |
| `busy` | More than 20 saves per minute |
| `db` | Database error |
| `tg` | One of the Bot API requests failed |

---

<a id="bots-photo"></a>

## Bot avatar

`POST /api/bots/photo.json`

Accepts an image as part of a multipart form (the `file` field) and sets it as the
bot's profile photo via Telegram (`setMyProfilePhoto`). The file is passed straight to
Telegram and stored nowhere. The limit is 5 MiB. Send a JPEG: the file is not converted
on the way, and Telegram specifies JPG for static profile photos (other formats may
come back as `tg`). The request is sent as `multipart/form-data`. Up to 20 photo
uploads per hour per account.

| Parameter | Required | Description |
|---|---|---|
| `file` | ✓ | Image file (JPEG, up to 5 MiB) |
| `id` | ✓ | Bot ID (form field) |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `busy` | More than 20 photo uploads in an hour |
| `size` | Could not parse the form or the body size exceeds 5 MiB |
| `func` | Bot ID not provided/zero, the `file` part is missing, or an internal error |
| `access` | Bot not found or does not belong to your account |
| `db` | Database error |
| `tg` | The `setMyProfilePhoto` Bot API request failed |
