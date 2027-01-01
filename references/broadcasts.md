# Broadcasts

Two kinds of messages to your leads: **triggered** ones go out by themselves a set time after a
lead changes status, **manual** ones you start for an audience you choose. For how this looks in
the web dashboard, see the [broadcasts guide](https://docs.altercpa.top/en/guide/broadcasts/).

<a id="recipe"></a>

## Typical task: start a broadcast and wait for it to finish

The message goes to everyone who unsubscribed or was banned in campaigns 12 and 18. The first call
returns the broadcast ID (`5` here).

```bash
API=https://my.altercpa.top/api
AUTH="Authorization: Bearer 3f9a1c…b07e"

# 1. Draft: returns {"status":"ok","id":5}
curl -H "$AUTH" -d "name=May win-back" "$API/broadcast/add.json"

# 2. Content and audience: 24 = Cancel (8) + Trash (16)
curl -H "$AUTH" -H "Content-Type: application/json" "$API/broadcast/edit.json" -d '{
  "id": 5, "name": "May win-back", "statuses": 24, "campaigns": [12, 18],
  "text": "We miss you — here is 20% off 🎁",
  "button": "Claim", "link": "https://example.com/back?click={click}"
}'

# 3. Start: returns {"status":"ok","queued":1240}
curl -H "$AUTH" -d "id=5" "$API/broadcast/start.json"

# 4. Progress: sent, failed, queued; status 2 means done
curl -H "$AUTH" "$API/broadcast/get.json?id=5"
```

Before starting, check `total` and `remaining` in `broadcast/get`: that is the audience size.
Polling the progress once a minute is enough. Status `2` does not appear right after the last
message but within about 15 minutes; `queued: 0` tells you earlier that sending is over.

<a id="rules"></a>

## General rules

- **Subscription.** Every call requires an active subscription (the free plan counts too),
  otherwise `unpaid`.
- **The broadcasts feature on your plan** is needed only for `add`, `edit`, `start` and enabling
  a triggered block (`on=1`), otherwise `broadcasts`. Everything else works without it. But if you
  switch to a plan without broadcasts, running and paused broadcasts are cancelled.
- **Authentication.** Authenticate GET calls that take an `id` parameter with the
  `Authorization: Bearer` header: `?id=` is taken by the campaign or broadcast ID. In a POST you
  can keep the key in `?id=` and send the resource ID in the body.
- **Time** is in Unix seconds, `0` means not set.
- **Opt-out.** Every message gets a **🚫 Unsubscribe** button. Anyone who taps it, sends the bot
  `unsubscribe` or blocks the bot gets no more broadcasts from that bot in any campaign: they are
  not counted in `total` or `remaining`. Only they can undo it, by sending the bot `subscribe` or
  `resubscribe`.
- **Macros** work in the text and in the button link, except `{status}`, which comes out empty.
  See the [macro reference](https://docs.altercpa.top/en/trackers/#macro-reference) for the list.
- **The button link** starts with `https://`, `http://`, `tg://`, `t.me/`, `telegram.me/` or
  `@`, otherwise `func`. The button appears only if both the caption and the link are set.
- **Length.** `text` is up to 4096 characters, 1024 with media; markup and link addresses inside
  the text don't count. `name` and `button` are up to 128 characters, `link` up to 2048: anything
  over is cut off without an error.

Lead status codes are the same in every call. In a manual broadcast the statuses add up to the
`statuses` mask:

| Code | Status | Bit in `statuses` |
|---|---|---|
| `0` | Start (`wait`) | 1 |
| `1` | Request (`hold`) | 2 |
| `2` | Approve (`approve`) | 4 |
| `3` | Cancel (`cancel`) | 8 |
| `4` | Trash (`trash`) | 16 |

---

<a id="camp-broadcast"></a>

## Get campaign blocks

`GET /api/camp/broadcast.json`

The campaign's triggered messages: always five blocks, one per
[lead status](#rules). A status that isn't configured comes back as an empty block with `on: 0`.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Campaign ID |

```json
{
  "status": "ok",
  "data": [
    { "status": 0, "on": 1, "delay": 1800,
      "text": "Welcome! Tap the button below 👇",
      "media": "", "media_type": 0,
      "button": "Open", "link": "https://example.com/l?click={click}" },
    { "status": 1, "on": 0, "delay": 0, "text": "", "media": "", "media_type": 0, "button": "", "link": "" },
    { "status": 2, "on": 0, "delay": 0, "text": "", "media": "", "media_type": 0, "button": "", "link": "" },
    { "status": 3, "on": 0, "delay": 0, "text": "", "media": "", "media_type": 0, "button": "", "link": "" },
    { "status": 4, "on": 0, "delay": 0, "text": "", "media": "", "media_type": 0, "button": "", "link": "" }
  ]
}
```

`delay` is in **seconds** after the lead enters the status. `media_type`: `0` none,
`1` photo, `2` video.

A message is scheduled at the moment the lead enters the status, so enabling a block or changing
its delay affects only those who enter the status later. If the lead changes status before the
message is sent, the message for the previous status does not go out.

| Error | Meaning |
|---|---|
| `func` | `id` is not set |
| `access` | The campaign is not yours or is deleted |
| `db` | Temporary error, retry the request |

---

<a id="camp-broadcast-set"></a>

## Save one block

`POST /api/camp/broadcast.json`

Creates or updates the block for one status. The block is replaced as a whole: send every
field, because omitted ones are cleared, and without `on` the block is switched off.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Campaign ID |
| `status` | ✓ | Lead status `0`–`4`: which block to replace |
| `on` | | `1` enable, `0` disable |
| `delay` | | Seconds between entering the status and sending |
| `text` | | Message text (Telegram Markdown, macros allowed); up to 4096 characters, 1024 with media |
| `media` | | The `media` value from the [`media/upload`](campaigns.md#media-upload) response or from a block you have read; empty removes the media |
| `media_type` | | `1` photo, `2` video (from the upload response) |
| `button` | | Button caption |
| `link` | | Button URL (macros allowed), see the [general rules](#rules) |

```json
{ "status": "ok" }
```

The broadcasts feature is needed only for enabling (`on=1`): you can disable a block or edit a
disabled one on any plan. The text of an enabled block is checked after saving, and the campaign may
switch to the **Under review** status.

| Error | Meaning |
|---|---|
| `func` | `id` is not set, `status` is not set or not `0`–`4`, `media_type` is neither `1` nor `2`, the link is invalid, or the media is not yours |
| `media` | The file no longer exists: upload it again |
| `broadcasts` | Enabling a block on a plan without the broadcasts feature |
| `access` | The campaign is not yours or is deleted |
| `held` | The campaign is under review, so a block can't be enabled |
| `long` | Enabling a block whose text is over the limit (4096 characters, 1024 with media) |
| `markup` | Enabling a block whose text has an unclosed `*`, `_`, `` ` `` or `[` |
| `db` | Temporary error, retry the request |

---

<a id="camp-btest"></a>

## Send a block to yourself

`POST /api/camp/btest.json`

The campaign's bot sends you the **saved** block the way a lead gets it: with the media, the buttons and
sample macro values. No counter or daily limit changes. The bot can write to you only if you have opened it
and pressed Start; a plain Start, without a campaign link, creates no lead. The opt-out button of a test does
nothing.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Campaign ID |
| `status` | ✓ | Lead status `0`–`4` |

```json
{ "status": "ok", "bot": "my_bot" }
```

| Error | Meaning |
|---|---|
| `func` | `id` is not set, `status` is not set or not `0`–`4` |
| `access` | The campaign is not yours or is deleted |
| `busy` | More than 10 previews per minute (the limit is shared with [`broadcast/test`](#broadcast-test)) |
| `nostart` | You have not opened the bot yet; the answer carries its username: `"bot": "my_bot"` |
| `nobot` | No active bot can send the test |
| `held` | The campaign is under review |
| `empty` | Nothing to send: no text and no media, or the block was never saved |
| `long` | The text is over Telegram's limit |
| `button` | Telegram refused the button URL |
| `media` | The media file is not available |
| `tg` | Telegram did not accept the message, try later |
| `db` | Temporary error, retry the request |

---

<a id="broadcast-list"></a>

## List broadcasts

`GET /api/broadcast/list.json`

All your manual broadcasts, newest first. No parameters. The fields are the same as in
[`broadcast/get`](#broadcast-get), but here `campaigns` is always `null`, `remaining` is always `0`,
and `total` is a stored value: for drafts, running and paused broadcasts it is refreshed every
15 minutes.

```json
{
  "status": "ok",
  "data": [
    {
      "id": 5,
      "name": "May win-back",
      "status": 1,
      "statuses": 24,
      "campaigns": null,
      "created_from": 0, "created_to": 0,
      "status_from": 1714521600, "status_to": 1717199999,
      "text": "We miss you — here is 20% off 🎁",
      "media": "", "media_type": 0,
      "button": "Claim", "link": "https://example.com/back?click={click}",
      "total": 1240, "remaining": 0,
      "queued": 440, "sent": 800, "failed": 0,
      "started": 1717500000, "start_at": 0, "created": 1717490000
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `status` | `0` draft, `1` running, `2` done, `3` cancelled, `4` paused, `5` scheduled |
| `statuses` | [Lead status mask](#rules): `24` = Cancel + Trash |
| `campaigns` | IDs of the selected campaigns; `[]` means all your campaigns |
| `created_from` / `created_to` | Bounds of the lead creation time, inclusive |
| `status_from` / `status_to` | Bounds of the last status change time, inclusive |
| `total` | How many leads match the filters |
| `remaining` | How many of them the broadcast has not reached yet |
| `queued` | Messages waiting to be sent |
| `sent` / `failed` | Sent / not delivered over all starts, until a [reset](#broadcast-reset) |
| `started` | Time of the first start |
| `start_at` | For a scheduled broadcast, when it starts. In any other status, the time of a scheduled start that did not happen; `0` if there was none |
| `created` | When the broadcast was created |

| Error | Meaning |
|---|---|
| `db` | Temporary error, retry the request |

---

<a id="broadcast-quota"></a>

## Daily limit gauge

`GET /api/broadcast/quota.json`

The daily limit of manual sends, how many have gone out today and how many messages are waiting.
No parameters.

```json
{ "status": "ok", "data": { "cap": 500, "used": 120, "queued": 440 } }
```

| Field | Meaning |
|---|---|
| `cap` | Daily limit of manual sends from your plan. `0` means unlimited; on a plan without the broadcasts feature it is also `0` |
| `used` | Manual messages sent today (UTC day) |
| `queued` | All messages waiting to be sent: triggered and manual, including paused broadcasts |

When the limit is used up, the remaining manual messages are not lost: they wait for the next UTC
day. Triggered messages don't count towards the limit.

| Error | Meaning |
|---|---|
| `db` | Temporary error, retry the request |

---

<a id="broadcast-get"></a>

## Get one broadcast

`GET /api/broadcast/get.json`

One broadcast with its campaign list and filters. If the broadcast is not running, `total` and
`remaining` are counted at the moment of the request: this is how you find out the audience size
before starting. `remaining` is what **Top up** will send; for a paused broadcast it also includes
the messages waiting to be sent. For a running broadcast `remaining` is `0`, so watch `queued`.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Broadcast ID |

```json
{
  "status": "ok",
  "data": {
    "id": 5, "name": "May win-back", "status": 2, "statuses": 24,
    "campaigns": [12, 18],
    "created_from": 0, "created_to": 0,
    "status_from": 1714521600, "status_to": 1717199999,
    "text": "We miss you — here is 20% off 🎁",
    "media": "", "media_type": 0,
    "button": "Claim", "link": "https://example.com/back?click={click}",
    "total": 1300, "remaining": 60,
    "queued": 0, "sent": 1240, "failed": 0,
    "started": 1717500000, "start_at": 0, "created": 1717490000
  }
}
```

The other fields are described in the [broadcast list](#broadcast-list). `total` and `remaining`
include leads of campaigns under review, although a start will skip them.

| Error | Meaning |
|---|---|
| `func` | `id` is not set |
| `access` | The broadcast is not yours or not found |
| `db` | Temporary error, retry the request |

---

<a id="broadcast-add"></a>

## Create a draft

`POST /api/broadcast/add.json`

Creates an empty draft; the text and audience are set by [`broadcast/edit`](#broadcast-edit).
Requires the broadcasts feature. You can keep up to **100** broadcasts.

| Parameter | Required | Description |
|---|---|---|
| `name` | | Name, up to 128 characters |

```json
{ "status": "ok", "id": 5 }
```

`id` arrives as a **top-level field** next to `status`, not inside `data`.

| Error | Meaning |
|---|---|
| `broadcasts` | Your plan does not include the broadcasts feature |
| `limit` | You already have 100 broadcasts: delete one you don't need |
| `db` | Temporary error, retry the request |

---

<a id="broadcast-edit"></a>

## Edit a broadcast

`POST /api/broadcast/edit.json`

Saves the content and audience of a broadcast. Requires the broadcasts feature. Every call
**rewrites all the fields**: anything omitted is cleared. Without `statuses` the broadcast selects
nobody, and without `campaigns` it goes to **all** your campaigns.

You can edit a broadcast in any state. In a running one, the new text and set of statuses apply to
messages that haven't gone out yet, while campaigns and time filters apply from the next start. The
text is checked on saving: if it doesn't pass, the edit is saved, but a broadcast that was running
or paused is cancelled.

The API does not reject an empty broadcast, but every send of it will fail: set `text` or
`media`.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Broadcast ID |
| `name` | | Name |
| `statuses` | | [Lead status mask](#rules), `1`–`31` |
| `campaigns` | | Campaign IDs: a comma-separated string, e.g. `"12,18"`, or a JSON array; empty = all your campaigns. IDs that aren't yours are silently dropped, but a list without a single campaign of yours is refused (`access`). IDs already selected in the broadcast stay even if the campaign was transferred or deleted. Only the first 500 IDs count |
| `created_from` / `created_to` | | Lead creation time (unix, inclusive; `0` = no bound). For "through May 31" send 23:59:59 of that day |
| `status_from` / `status_to` | | Time of the lead's last status change (unix, inclusive; `0` = no bound) |
| `text` | | Message text (Telegram Markdown, macros allowed) |
| `media` / `media_type` | | Values from the [`media/upload`](campaigns.md#media-upload) response: the file and its type (`1` photo, `2` video) |
| `button` / `link` | | Button caption and URL (macros allowed) |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `markup` | The broadcast is scheduled and the text has an unclosed `*`, `_`, `` ` `` or `[` |
| `func` | `id` is not set, the link is invalid, the media is not yours, or the campaign list can't be read |
| `media` | The new file no longer exists: upload it again |
| `long` | `text` is over the limit (4096 characters, 1024 with media); nothing was saved |
| `broadcasts` | Your plan does not include the broadcasts feature |
| `access` | The broadcast is not yours, or none of the listed campaigns is yours |
| `db` | Temporary error, retry the request |

---

<a id="broadcast-start"></a>

## Start (always "top up")

`POST /api/broadcast/start.json`

Sends the message to all matching leads this broadcast has **not reached yet** and switches it to
`running`. Requires the broadcasts feature. Starting a done or cancelled broadcast again
(**Top up** in the web dashboard) goes only to the remaining and new leads; to message everyone again,
call [`reset`](#broadcast-reset) first.

You can start a draft, done, cancelled or scheduled broadcast. People who opted out of the bot's broadcasts
and leads of campaigns under review are skipped.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Broadcast ID |
| `start_at` | | When to start (unix, at most a year ahead). Without it or with `0`, at once |

With `start_at` the broadcast gets status `5` and starts by itself within a minute after that time. Calling again
with another `start_at` moves the start, [`cancel`](#broadcast-cancel) removes it. The audience is picked at the start.
A scheduled start needs a live plan at that moment: the API [grace period](authentication.md#errors) does not
count here. If the subscription has ended by then, there is nobody to send to, or the service is more than an hour late,
the broadcast does not start: its status goes back to `0` (or to `3` if it has run before), and `start_at` keeps the missed time.

```json
{ "status": "ok", "queued": 60 }
```

`queued` arrives as a **top-level field**: the number of messages queued for sending. `0` is
returned when the start is scheduled; without `start_at` it means the broadcast did not start, usually because no new lead matched the filters. Check the current
status in [`broadcast/get`](#broadcast-get).

| Error | Meaning |
|---|---|
| `func` | `id` is not set |
| `broadcasts` | Your plan does not include the broadcasts feature |
| `state` | The broadcast is already running or paused; or it was edited while starting, in which case repeat the call |
| `time` | `start_at` is not a number, is in the past or more than a year ahead; two different values were sent, or the request body cannot be read |
| `markup` | The text has an unclosed `*`, `_`, `` ` `` or `[` |
| `access` | The broadcast is not yours |
| `db` | Temporary error, retry the request |

---

<a id="broadcast-pause"></a>

## Pause

`POST /api/broadcast/pause.json`

`running → paused`. Unsent messages are kept and wait for
[`resume`](#broadcast-resume).

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Broadcast ID |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | `id` is not set |
| `state` | The broadcast is not `running` or not yours |
| `db` | Temporary error, retry the request |

---

<a id="broadcast-resume"></a>

## Resume

`POST /api/broadcast/resume.json`

`paused → running`: sending continues from where it stopped, and nobody is messaged twice. The text
is checked again, and a broadcast that doesn't pass is cancelled, although the response is still
`ok`: check the resulting status in [`broadcast/get`](#broadcast-get).

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Broadcast ID |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | `id` is not set |
| `state` | The broadcast is not `paused` or not yours |
| `markup` | The text has an unclosed `*`, `_`, `` ` `` or `[` |
| `db` | Temporary error, retry the request |

---

<a id="broadcast-reset"></a>

## Reset

`POST /api/broadcast/reset.json`

Clears the counters and the list of reached leads and returns the broadcast to `draft`. The name,
filters and message are kept. The next start goes to the **whole** audience, including those who
already got the message. Cancel a running or paused broadcast first.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Broadcast ID |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | `id` is not set |
| `state` | The broadcast is running or paused (cancel it first), or not yours |
| `db` | Temporary error, retry the request |

---

<a id="broadcast-cancel"></a>

## Stop (cancel)

`POST /api/broadcast/cancel.json`

`running`/`paused → cancelled`: unsent messages are deleted. The broadcast remembers who already got
the message, so a new [`start`](#broadcast-start) reaches only the rest. A scheduled one only loses
its time: it goes back to `draft`, or to `cancelled` if it has run before.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Broadcast ID |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | `id` is not set |
| `state` | The broadcast is not `running`/`paused`/`scheduled` or not yours |
| `db` | Temporary error, retry the request |

---

<a id="broadcast-del"></a>

## Delete

`POST /api/broadcast/del.json`

Deletes a broadcast in any status except `running`: cancel a running one first. Deleting a paused
broadcast also deletes its unsent messages.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Broadcast ID |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | `id` is not set |
| `state` | The broadcast is `running` (cancel it first) or not yours |
| `db` | Temporary error, retry the request |

---

<a id="broadcast-test"></a>

## Send to yourself

`POST /api/broadcast/test.json`

The bot of one of the broadcast's campaigns sends you the **saved** message the way a lead gets it: with the
media, the buttons and sample macro values. It is the first of those bots that you have opened (up to five are
asked). No counter, reach or daily limit changes. A bot can write to you only if you pressed Start in it; a plain
Start, without a campaign link, creates no lead. The opt-out button of a test does nothing. The broadcasts
feature is not needed.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Broadcast ID |

```json
{ "status": "ok", "bot": "my_bot" }
```

| Error | Meaning |
|---|---|
| `func` | `id` is not set |
| `access` | The broadcast is not yours |
| `busy` | More than 10 previews per minute (the limit is shared with [`camp/btest`](#camp-btest)) |
| `nostart` | You have not opened the bot yet; the answer carries its username: `"bot": "my_bot"` |
| `nobot` | No active bot can send the test |
| `held` | The campaign is under review |
| `empty` | Nothing to send: no text and no media, or the block was never saved |
| `long` | The text is over Telegram's limit |
| `button` | Telegram refused the button URL |
| `media` | The media file is not available |
| `tg` | Telegram did not accept the message, try later |
| `db` | Temporary error, retry the request |

---

<a id="errors"></a>

## Errors

| Error | Meaning |
|---|---|
| `broadcasts` | Your plan does not include the broadcasts feature: [upgrade your plan](https://docs.altercpa.top/en/guide/billing/) |
| `limit` | The limit of 100 broadcasts per user has been reached |
| `state` | The action is not allowed in the broadcast's current status (e.g. starting a running one) |
| `access` | The broadcast or campaign is not yours or not found. The `pause`, `resume`, `reset`, `cancel` and `del` actions return `state` in this case |
| `held` | The campaign is under review, so a triggered block can't be enabled |
| `media` | The file no longer exists: upload it again |
| `func` | A required parameter is missing or invalid (or the link is invalid / the media is not yours) |
| `long` | The text is over Telegram's limit (4096 characters, 1024 with media) |
| `time` | Invalid time of a delayed start |
| `markup` | The text has an unclosed formatting character: start, resume and enabling a block are refused |
| `busy` | More than 10 previews per minute |
| `unpaid` | The subscription is inactive |
| `db` | Temporary error, retry the request |
