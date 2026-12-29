# Campaigns, screens & media

These calls create and manage campaigns: the welcome and screens, postbacks, the ad link, the AlterCPA Lite
flow, the anti-spam guard and group cleanup. You need them when you have many campaigns or your script
creates them; doing the same by hand is described in the
[guide](https://docs.altercpa.top/en/guide/campaigns/).

- **Authentication.** The simplest way is to pass the `Authorization: Bearer` header everywhere. For
  GET calls with their own `id` it is mandatory: a key in `?id=` would take the place of the campaign ID.
  In POST you can leave the key in `?id=` and pass the resource ID in the body.
- **Common errors.** Any call on this page can return `key`, `ban`, `unpaid`
  (the subscription has expired) and `db` (temporary error, retry the request). The tables below do not
  repeat them; the full list is in the [conventions](authentication.md#errors).
- **Flags.** `1`, `true`, `yes`, `on` mean on, any other value means off.
- **Soft errors.** If your tracker did not respond, `status` stays `ok`, but the response has an
  `error` field. Check both fields in the flow calls.

<a id="recipe"></a>

## Launch a campaign in four calls

The bot with ID `7` is already [connected](bots.md#bots-add) and is an administrator of the channel.

1. Find out the chat ID; it is `chat` for the next call:

   ```bash
   curl -H "Authorization: Bearer 3f9a1c…b07e" \
        "https://my.altercpa.top/api/bots/chats.json?id=7"
   ```

2. Create the campaign. The response contains its `id` and `code`:

   ```bash
   curl -X POST "https://my.altercpa.top/api/camp/add.json" \
        -H "Authorization: Bearer 3f9a1c…b07e" \
        -H "Content-Type: application/json" \
        -d '{"bot": 7, "chat": -1001234567890, "name": "Summer campaign",
             "text": "Hi! Use the button below to open the channel.",
             "button": "Open the channel", "link": "https://t.me/mychannel"}'
   ```

3. Check that nothing in it is broken:

   ```bash
   curl -H "Authorization: Bearer 3f9a1c…b07e" \
        "https://my.altercpa.top/api/camp/checks.json"
   ```

   For a campaign you have just created, `no_start` is normal: nobody has started it yet.

4. Take the ad link and put it into your tracker:

   ```bash
   curl -H "Authorization: Bearer 3f9a1c…b07e" \
        "https://my.altercpa.top/api/camp/link.json?id=12"
   ```

The example sets no postbacks, so the
[global ones](profile.md#profile-postbacks) will fire.

<a id="methods"></a>

## All calls

| Call | What it does |
|---|---|
| [`GET camp/list`](#camp-list), [`GET camp/get`](#camp-get) | Campaigns with counters: all or one |
| [`POST camp/add`](#camp-add), [`POST camp/edit`](#camp-edit) | Create, edit |
| [`GET camp/checks`](#camp-checks) | Find broken campaigns |
| [`GET camp/link`](#camp-link) | Ad link |
| [`POST camp/pause`](#camp-pause), [`POST camp/del`](#camp-del) | Pause and resume, delete |
| [`POST camp/mode`](#camp-mode) | Single message or screens |
| [`POST camp/flow`](#camp-flow), [`POST camp/flowsync`](#camp-flowsync), [`GET camp/flowstats`](#camp-flowstats) | AlterCPA Lite flow: create, restore, statistics |
| [`GET camp/broadcast`](#camp-broadcast), [`POST camp/broadcast`](#camp-broadcast-set), [`POST camp/btest`](#camp-btest) | Triggered broadcasts (described on the broadcasts page) |
| [`GET screen/list`](#screen-list), [`POST screen/add`](#screen-add), [`POST screen/edit`](#screen-edit), [`POST screen/copy`](#screen-copy), [`POST screen/del`](#screen-del), [`POST screen/reorder`](#screen-reorder), [`POST screen/test`](#screen-test) | Welcome screens |
| [`POST button/add`](#button-add), [`POST button/edit`](#button-edit), [`POST button/del`](#button-del), [`POST button/reorder`](#button-reorder) | Screen buttons |
| [`POST camp/cas`](#camp-cas) | Anti-spam guard |
| [`POST camp/clean`](#camp-clean), [`GET camp/clean`](#camp-clean-status) | Group cleanup: start it, follow its progress |
| [`POST media/upload`](#media-upload) | Upload a photo or video |

---

<a id="camp-list"></a>

## List campaigns

`GET /api/camp/list.json`

Returns all the account's campaigns except deleted ones, newest first. There are no parameters and no
pagination: the whole list comes at once.

```json
{
  "status": "ok",
  "data": [
    {
      "id": 12,
      "code": "a1b2c3d4",
      "bot": 7,
      "bot_username": "YourBot",
      "chat": -1001234567890,
      "chat_type": 0,
      "chat_title": "My Channel",
      "chat_about": "Exclusive content for subscribers",
      "chat_link": "https://t.me/mychannel",
      "name": "Summer campaign",
      "text": "Subscribe to *My Channel* — exclusives inside!",
      "media": "",
      "media_type": 0,
      "button": "Get access",
      "link": "https://example.com/lander?click={click}",
      "mode": 0,
      "cas_ban": 0,
      "auto_accept": 0,
      "pb_wait": "",
      "pb_hold": "",
      "pb_approve": "",
      "pb_cancel": "",
      "pb_trash": "",
      "unsub_window": 2592000,
      "track_organic": 1,
      "notify_level": 1,
      "flow_id": 0,
      "flow_url": "",
      "status": 0,
      "created": 1746860400,
      "counters": {
        "wait": 152,
        "hold": 12,
        "approve": 98,
        "cancel": 8,
        "trash": 4,
        "org_join": 15,
        "org_leave": 3
      }
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `bot` / `bot_username` | Bot ID in AlterCPA TOP / its Telegram username without the `@` |
| `code` | 8-character campaign code, part of the deep link |
| `chat_type` | `0` channel, `1` group |
| `chat_about` | Channel or group description from Telegram (read-only) |
| `chat_link` | Public chat link (`t.me/<username>` or an invite), `""` if unknown (read-only) |
| `text`, `media`, `button`, `link` | The single-message welcome. It is kept in screens mode too |
| `media_type` | `0` no media, `1` photo, `2` video |
| `mode` | Welcome type: `0` single message, `1` screens (see [`camp/mode`](#camp-mode)) |
| `cas_ban` | `1` — kick joiners listed in the CAS, LOLS and AlterCPA Ban spam lists (see [Anti-spam guard](#camp-cas)) |
| `auto_accept` | `1` — automatically accept incoming join requests (see [Create campaign](#camp-add)) |
| `pb_wait` … `pb_trash` | The campaign's postback templates. If **all five** are empty, the [global ones](profile.md#profile-postbacks) are used. If at least one is set, the global ones are not used at all, and an event with an empty template is not sent |
| `unsub_window` | How many seconds after the join to send `cancel` and `trash` postbacks; `0` — always |
| `track_organic` | `1` — record organic joins and leaves, `0` — don't |
| `notify_level` | Lead notifications: `0` off, `1` approve, `2` approve + wait, `3` all statuses |
| `flow_id` / `flow_url` | Tracker flow bound to the campaign (`0` and `""` until a flow is created). The address is refreshed from the tracker with a delay of up to 10 minutes |
| `created` | Unix creation time (integer seconds) |
| `counters` | All-time totals, with a delay of up to 5 minutes: `wait` — all starts, whatever status the lead is in now; `hold`, `approve`, `cancel`, `trash` — leads currently in that status; `org_*` — organic joins and leaves. For figures over a period use the [statistics calls](leads-stats.md) |

| `status` | Meaning |
|---|---|
| `0` | Active |
| `1` | Paused: no new leads, those already recorded keep updating |
| `3` | Sleeping: the plan has expired. Wakes up after renewal, within the campaign limit |
| `4` | Under review: the campaign does not work and joins are not tracked. Edit the texts or write to @altercpachat |

A campaign can switch to status `4` after any save of its texts: its own, a screen's or a button's.
The call itself still answers `ok`, so after writing check `status` with
[`camp/get`](#camp-get).

---

<a id="camp-get"></a>

## Get one campaign

`GET /api/camp/get.json`

Returns one campaign. The fields are the same as in the [list](#camp-list), except that `data` is an object, not an
array.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Campaign ID |

```bash
curl -H "Authorization: Bearer 3f9a1c…b07e" \
     "https://my.altercpa.top/api/camp/get.json?id=12"
```

```json
{ "status": "ok", "data": { "id": 12, "code": "a1b2c3d4", "status": 0, … } }
```

| Error | Meaning |
|---|---|
| `func` | `id` is missing or equals `0` |
| `access` | The campaign was not found or is not yours |

---

<a id="camp-add"></a>

## Create campaign

`POST /api/camp/add.json`

Creates a campaign for your bot and a chat where it is an administrator. Take the chat ID from
[`bots/chats`](bots.md#bots-chats). The campaign is active right away. All non-deleted campaigns count
towards the plan limit, including paused ones.

| Parameter | Required | Description |
|---|---|---|
| `bot` | ✓ | Bot ID |
| `chat` | ✓ | Chat ID (a signed number, from [`bots/chats`](bots.md#bots-chats)) |
| `name` | | A name for you, subscribers don't see it; up to 128 characters |
| `text` | | Welcome text: Telegram Markdown and [macros](https://docs.altercpa.top/en/trackers/#macro-reference); up to 4096 characters, 1024 with media |
| `media` | | The `media` value from [`media/upload`](#media-upload) |
| `media_type` | | `1` photo, `2` video. Without it the media is not sent |
| `button` | | Button caption, up to 128 characters |
| `link` | | Button address, up to 2048 characters; macros are allowed. Starts with `https://`, `http://`, `tg://`, `t.me/`, `telegram.me/` or `@`. The button appears only if both `button` and `link` are set |
| `pb_wait` | | Postback template for the **Start** event (`wait`): empty or an `http://` / `https://` URL, up to 2048 characters |
| `pb_hold` | | Postback template for the **Request** event (`hold`) |
| `pb_approve` | | Postback template for the **Approve** event (`approve`) |
| `pb_cancel` | | Postback template for the **Cancel** event (`cancel`) |
| `pb_trash` | | Postback template for the **Trash** event (`trash`) |
| `unsub_window` | | How many seconds after the join to send `cancel` and `trash` postbacks. `0` by default — always |
| `track_organic` | | Record organic joins and leaves. **On** by default; pass `0` to turn it off |
| `auto_accept` | | Automatically accept join requests. **Off** by default; available on any plan |
| `notify_level` | | Lead notification level: `0` off (default), `1` approve, `2` approve + wait, `3` all statuses |

The API checks text length and codes on save: a text without media longer than 4096 characters gives
`long`, one with media longer than 1024 gives `caption` (Markdown markup and link addresses do not count
towards the length), and a `media_type` or `notify_level` value that is not in the table gives `func`.

```json
{ "status": "ok", "id": 12, "code": "a1b2c3d4" }
```

We take the chat's title, description and link (`chat_title`, `chat_about`, `chat_link`) from Telegram.
If it did not respond, the fields are filled in later.

| Error | Meaning |
|---|---|
| `func` | `bot` or `chat` equals `0`, or `name`, `button`, `link`, `pb_*`, `media`, `media_type` or `notify_level` breaks the limits in the table |
| `caption` | `text` is longer than 1024 characters and media is attached |
| `long` | `text` without media is longer than 4096 characters |
| `access` | The bot was not found, is not yours or is disconnected |
| `nochat` | The bot is not an administrator of `chat` |
| `held` | Your campaign for this chat is under review — write to @altercpachat |
| `media` | The file is no longer there — upload it again |
| `busy` | More than 20 calls per minute |
| `limit` | The plan's campaign limit has been reached — [upgrade your plan](https://docs.altercpa.top/en/guide/billing/) |

---

<a id="camp-edit"></a>

## Edit campaign

`POST /api/camp/edit.json`

Changes only the fields you pass. An empty string clears a field, a missing field is left as
is. The limits are the same as in [Create campaign](#camp-add).

A campaign's chat cannot be changed; [`transfer/move`](transfer.md) moves the campaign to another
bot. Pausing, the welcome mode and the anti-spam guard have their own
calls: [`camp/pause`](#camp-pause), [`camp/mode`](#camp-mode), [`camp/cas`](#camp-cas).

You can send the current `media` value from the campaign data back: the picture does not change.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Campaign ID |
| `name` | | New campaign name |
| `text` | | New welcome message text |
| `media` | | New value from [`media/upload`](#media-upload); `""` removes the current media |
| `media_type` | | `1` photo, `2` video; pass it together with a new `media` |
| `button` | | New button caption |
| `link` | | New button address |
| `pb_wait` | | New **wait** postback URL template |
| `pb_hold` | | New **hold** postback URL template |
| `pb_approve` | | New **approve** postback URL template |
| `pb_cancel` | | New **cancel** postback URL template |
| `pb_trash` | | New **trash** postback URL template |
| `unsub_window` | | New unsubscribe window in seconds |
| `track_organic` | | `1` — record organic traffic, `0` — don't |
| `auto_accept` | | `1` — accept join requests automatically, `0` — don't |
| `notify_level` | | New lead notification level (0–3) |

```bash
curl -X POST "https://my.altercpa.top/api/camp/edit.json" \
     -H "Authorization: Bearer 3f9a1c…b07e" \
     -H "Content-Type: application/json" \
     -d '{"id": 12, "text": "Hi! Press the button below.", "unsub_window": 86400}'
```

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | `id` equals `0`, or `name`, `button`, `link`, `pb_*`, `media`, `media_type` or `notify_level` breaks the limits |
| `caption` | The result would be media with a text longer than 1024 characters. If the campaign is already like that, you can still change the other fields |
| `long` | The result would be a text without media longer than 4096 characters. If the campaign is already like that, you can still change the other fields |
| `media` | The new file is no longer there — upload it again |
| `access` | The campaign was not found or is not yours |

---

<a id="camp-checks"></a>

## Pre-flight checks

`GET /api/camp/checks.json`

Returns warnings about active and paused campaigns. No parameters. A campaign with no
warnings is left out of the response, and so are sleeping campaigns and those under review. Warnings
block nothing.

We check the bot's rights with Telegram: at most 10 requests per call, and the answer is remembered for 10 minutes. If
you have many campaigns, `bot_admin` may appear for some of them only on the next call.

```json
{
  "status": "ok",
  "data": [{ "id": 12, "warnings": ["bot_admin", "no_route"] }]
}
```

| Warning | Meaning |
|---|---|
| `bot_off` | The bot is disconnected, under review or its token was revoked |
| `bot_admin` | The bot is not an administrator of the chat |
| `chat_moved` | The group became a supergroup and got a new ID |
| `welcome_empty` | The welcome has neither text nor media |
| `button_dropped` | The button caption or link is missing, or the link is invalid: the button is not sent |
| `button_bad_url` | Telegram rejects the button link together with the whole message |
| `no_route` | The subscriber has nowhere to go: there is no button, link or @username |
| `markdown` | Unclosed Markdown: the text is sent without formatting |
| `link_underscore` | Markdown removes underscores from a link or @username |
| `no_postback` | There are neither campaign postbacks nor global ones |
| `no_start` | An active campaign where nobody has pressed Start yet |

Skip codes you don't know: the list may grow.

| Error | Meaning |
|---|---|
| `busy` | More than 30 calls per minute |

---

<a id="camp-link"></a>

## Get deep link

`GET /api/camp/link.json`

Returns the campaign's deep link, the one your tracker sends traffic to. It takes the subscriber
to the bot, and we match them to the click.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Campaign ID |

```json
{
  "status": "ok",
  "code": "a1b2c3d4",
  "url": "https://t.me/YourBot?start=a1b2c3d4-{click}",
  "tracker_connected": true
}
```

`{click}` comes exactly like this: it is the place for the click ID. AlterCPA Lite fills it in itself; in
another tracker, replace `{click}` with that tracker's macro. To test without a tracker, open the link without
the `-{click}` tail.

`tracker_connected` shows whether AlterCPA Lite is connected, that is, whether you can call
[`camp/flow`](#camp-flow).

| Error | Meaning |
|---|---|
| `func` | `id` equals `0` |
| `access` | The campaign was not found or is not yours |

---

<a id="camp-pause"></a>

## Pause or resume

`POST /api/camp/pause.json`

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Campaign ID |
| `pause` | | `1` — pause; `0` or no parameter — resume |

```json
{ "status": "ok", "camp_status": 1 }
```

`camp_status` is the new status: `1` paused, `0` active. Repeating the call with the same `pause` is
not an error.

| Error | Meaning |
|---|---|
| `func` | `id` equals `0` |
| `access` | The campaign was not found or is not yours, is sleeping or under review |

---

<a id="camp-del"></a>

## Delete campaign

`POST /api/camp/del.json`

Deletes the campaign: it disappears from the list, the deep link stops working, and its slot in the plan limit
is freed. Leads and statistics are kept. A campaign cannot be restored through the API; if you may
still need it, [pause it](#camp-pause) instead.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Campaign ID |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | `id` equals `0` |
| `access` | The campaign was not found or is not yours |

---

<a id="camp-mode"></a>

## Switch welcome mode

`POST /api/camp/mode.json`

Switches the welcome between a single message and [screens](#screen-list). If there are no screens
yet, turning them on creates an entry screen with the single message's text, media and button. The
message itself stays in place, so you can return to it at any time.

Turning screens on requires them in your plan; you can turn them off on any plan.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Campaign ID |
| `mode` | ✓ | `1` — screens, `0` — single message |

```json
{ "status": "ok", "mode": 1 }
```

| Error | Meaning |
|---|---|
| `func` | `id` equals `0`, or `mode` is missing |
| `access` | The campaign was not found or is not yours |
| `held` | The campaign is under review (`status` `4`) |
| `screens` | Your plan does not include screens (only when turning on) — [upgrade your plan](https://docs.altercpa.top/en/guide/billing/) |

---

<a id="camp-flow"></a>

## Create tracker flow

`POST /api/camp/flow.json`

Creates a flow in the [connected](profile.md#profile-tracker-set) AlterCPA Lite that
leads to the campaign's deep link, and returns its address. The flow gets the campaign's name, or its code
if there is no name. If the flow already exists, the saved address is returned and no second one appears.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Campaign ID |

```json
{ "status": "ok", "url": "https://track.example/abcd1234" }
```

If the tracker did not create the flow, you get a soft error:

```json
{ "status": "ok", "error": "create" }
```

| Error | Meaning |
|---|---|
| `func` | `id` equals `0` |
| `access` | The campaign was not found or is not yours, or no tracker is connected |
| `create` | The tracker could not create the flow (soft error, `status` = `ok`) |
| `busy` | More than 30 calls per minute |

---

<a id="camp-flowsync"></a>

## Re-sync tracker flow

`POST /api/camp/flowsync.json`

Use it if the flow was deleted or changed in the tracker itself. If the flow is there, we refresh the address,
switch path links that lead to another bot with this campaign's code to the current bot, and
return `recreated: false`. If the tracker answers that the flow is gone, we create it again:
`recreated: true` and a new `url`, which you need to put into your ads. If the tracker is unreachable,
we create nothing, to avoid duplicates.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Campaign ID |

```json
{ "status": "ok", "url": "https://track.example/abcd1234", "recreated": false }
```

Soft errors come with `status: ok` and an `error` field:

```json
{ "status": "ok", "error": "sync" }
```

| Error | Meaning |
|---|---|
| `func` | `id` equals `0` |
| `access` | The campaign was not found or is not yours, or no tracker is connected |
| `noflow` | The campaign has no flow yet — create one with [`camp/flow`](#camp-flow) first (soft error, `status` = `ok`) |
| `sync` | The tracker is unreachable: recreation was skipped or a path link was not replaced (soft error, `status` = `ok`) |
| `create` | The flow was deleted in the tracker, but it could not be recreated (soft error, `status` = `ok`) |
| `busy` | More than 30 calls per minute |

---

<a id="camp-flowstats"></a>

## Flow statistics

`GET /api/camp/flowstats.json`

Returns the flow's daily statistics from AlterCPA Lite for the last `days` days, including
today. The period boundaries are in UTC. Days for which the tracker returned nothing are absent from the
response. The same period is refreshed at most once a minute.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Campaign ID |
| `days` | | Number of days; `7` by default, `90` maximum |

```json
{
  "status": "ok",
  "rows": [
    {
      "date": "2026-06-20",
      "clicks": 540,
      "unique": 512,
      "wait": 12,
      "hold": 30,
      "approve": 98,
      "cancel": 8,
      "trash": 4,
      "cr": 28.91,
      "ar": 66.22,
      "exit_pct": 10.91
    }
  ]
}
```

If the campaign has no flow yet, `rows` is empty. If the tracker did not respond, you get the soft error
`{"status":"ok","error":"stats"}`.

| Field | Meaning |
|---|---|
| `clicks` / `unique` | Total clicks / unique clicks |
| `wait` … `trash` | Leads in this status according to the tracker |
| `cr` | CR%: valid leads (all except `trash`) / unique clicks, calculated by the tracker |
| `ar` | AR%: `approve` / valid leads, calculated by the tracker |
| `exit_pct` | (cancel + trash) / (approve + cancel + trash), % |

| Error | Meaning |
|---|---|
| `func` | `id` equals `0` |
| `access` | The campaign was not found or is not yours, or no tracker is connected |
| `stats` | The tracker could not return statistics (soft error, `status` = `ok`) |
| `busy` | More than 30 requests to the tracker per minute |

---

<a id="camp-broadcast"></a>

## Triggered broadcasts: get

`GET /api/camp/broadcast.json`

Five messages that the bot sends by itself after a lead's status changes. Fields and errors:
[Broadcasts → get the campaign's blocks](broadcasts.md#camp-broadcast).

---

<a id="camp-broadcast-set"></a>

## Triggered broadcasts: save

`POST /api/camp/broadcast.json`

Saves the message for one status. Parameters and errors:
[Broadcasts → save one block](broadcasts.md#camp-broadcast-set).

---

<a id="camp-btest"></a>

## Test broadcast

`POST /api/camp/btest.json`

Sends the saved message to you in Telegram. Parameters and errors:
[Broadcasts → send a block to yourself](broadcasts.md#camp-btest).

---

<a id="screen-list"></a>

## Welcome screens: list

`GET /api/screen/list.json`

Returns the campaign's screens with their buttons, the entry screen first. A screen is text, media and up to 8 buttons:
a button opens a link or another screen. A campaign has up to 10 screens. Subscribers see them when the
campaign's `mode` is `1`; while the mode is off, you can build the screens without affecting anyone.

The list and the [screen test](#screen-test) are available on any plan, changes only if your plan
includes screens.

A two-screen scenario is built like this: add the entry screen, add the second one, link them with a
button, turn the mode on.

```bash
API="https://my.altercpa.top/api"
KEY="Authorization: Bearer 3f9a1c…b07e"

curl -H "$KEY" "$API/screen/add.json" -d camp=12 --data-urlencode "text=Hi! Ready to join?"
curl -H "$KEY" "$API/screen/add.json" -d camp=12 --data-urlencode "text=Inside: breakdowns and answers."
curl -H "$KEY" "$API/button/add.json" -d screen=30 -d kind=1 -d target=31 \
     --data-urlencode "label=Learn more"
curl -H "$KEY" "$API/camp/mode.json" -d id=12 -d mode=1
```

`30` and `31` are `data.id` from the responses to the first two calls.

| Parameter | Required | Description |
|---|---|---|
| `camp` | ✓ | Campaign ID |

```json
{
  "status": "ok",
  "data": [
    {
      "id": 30,
      "campaign": 12,
      "order": 0,
      "name": "Start",
      "text": "Hi! Ready to join?",
      "media": "",
      "media_type": 0,
      "columns": 1,
      "created": 1746860400,
      "buttons": [
        { "id": 51, "order": 0, "label": "Learn more", "kind": 1, "link": "", "target": 31 },
        { "id": 52, "order": 1, "label": "Open the site", "kind": 0, "link": "https://example.com/lander", "target": 0 }
      ]
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `order` | Position of the screen or button; deletions leave gaps in the numbering. The screen with the lowest `order` is the entry screen |
| `name` | A name for you, subscribers don't see it |
| `columns` | How many buttons to put in a row |
| `buttons[].kind` | `0` opens the link `link`, `1` leads to the screen `target` |
| `buttons[].target` | ID of a screen in the same campaign (always `0` when `kind` = `0`) |

| Error | Meaning |
|---|---|
| `func` | `camp` equals `0` |
| `access` | The campaign was not found or is not yours |

---

<a id="screen-add"></a>

## Add screen

`POST /api/screen/add.json`

Adds a screen to the end of the list, up to 10 screens per campaign. The first screen you add becomes the
entry screen. Buttons are added separately, with [`button/add`](#button-add).

| Parameter | Required | Description |
|---|---|---|
| `camp` | ✓ | Campaign ID |
| `name` | | A name for you, up to 128 characters |
| `text` | | Text: Telegram Markdown and [macros](https://docs.altercpa.top/en/trackers/#macro-reference); up to 4096 characters, 1024 with media |
| `media` | | The `media` value from [`media/upload`](#media-upload) |
| `media_type` | | `1` photo, `2` video. Without it the media is not sent |
| `columns` | | Buttons per row, from 1 to 8 (1 by default); a value outside the range is replaced with the nearest one |

A screen with neither text nor media is not shown to subscribers.

```json
{
  "status": "ok",
  "data": {
    "id": 32,
    "campaign": 12,
    "order": 2,
    "name": "Bonus",
    "text": "A bonus for new subscribers",
    "media": "",
    "media_type": 0,
    "columns": 1,
    "buttons": [],
    "created": 1750000000
  }
}
```

| Error | Meaning |
|---|---|
| `func` | `camp` equals `0`, `name` is longer than 128 characters, `media_type` is neither `1` nor `2`, or `media` is not from your uploads |
| `caption` | `text` is longer than 1024 characters and media is attached |
| `long` | `text` without media is longer than 4096 characters |
| `media` | The file is no longer there — upload it again |
| `access` | The campaign was not found or is not yours |
| `screens` | Your plan does not include screens — [upgrade your plan](https://docs.altercpa.top/en/guide/billing/) |
| `limit` | The campaign's screen limit has been reached |

---

<a id="screen-edit"></a>

## Edit screen

`POST /api/screen/edit.json`

Changes only the fields you pass. You can send the current `media` value back: the picture does not
change. Buttons are changed by [`button/edit`](#button-edit).

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Screen ID |
| `name` | | New screen name |
| `text` | | New screen text |
| `media` | | New value from [`media/upload`](#media-upload); `""` removes the media |
| `media_type` | | `1` photo, `2` video; pass it together with a new `media` |
| `columns` | | Buttons per row, from 1 to 8 |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | `id` equals `0`, `name` is longer than 128 characters, `media_type` is neither `1` nor `2`, or `media` is not from your uploads |
| `caption` | The result would be media with a text longer than 1024 characters. If the screen is already like that, you can still change the other fields |
| `long` | The result would be a text without media longer than 4096 characters. If the screen is already like that, you can still change the other fields |
| `media` | The new file is no longer there — upload it again |
| `access` | The screen was not found or is not yours |
| `screens` | Your plan does not include screens |

---

<a id="screen-copy"></a>

## Copy screen

`POST /api/screen/copy.json`

Copies a screen with its text, media and buttons to the end of the same campaign. Navigation buttons in the copy lead
to the same screens as in the original.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Source screen ID |

```json
{
  "status": "ok",
  "data": {
    "id": 33,
    "campaign": 12,
    "order": 3,
    "name": "Start",
    "text": "Hi! Ready to join?",
    "media": "",
    "media_type": 0,
    "columns": 1,
    "buttons": [
      { "id": 60, "order": 0, "label": "Learn more", "kind": 1, "link": "", "target": 31 },
      { "id": 61, "order": 1, "label": "Open the site", "kind": 0, "link": "https://example.com/lander", "target": 0 }
    ],
    "created": 1750000000
  }
}
```

In rare cases only the copy's ID comes instead of `data`: `{"status":"ok","id":33}`. The copy has still been
created; read it with [`screen/list`](#screen-list).

| Error | Meaning |
|---|---|
| `func` | `id` equals `0`, or the media could not be copied |
| `access` | The screen was not found or is not yours |
| `screens` | Your plan does not include screens |
| `limit` | The campaign's screen limit has been reached |

---

<a id="screen-del"></a>

## Delete screen

`POST /api/screen/del.json`

Deletes a screen together with its buttons. If you delete the entry screen, the next one becomes the entry screen.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Screen ID |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | `id` equals `0` |
| `access` | The screen was not found or is not yours |
| `screens` | Your plan does not include screens |
| `last` | This is the campaign's only screen. To stop using screens, set [`mode`](#camp-mode) back to `0` |
| `linked` | A button on another screen leads to this one — change or delete that button first |

---

<a id="screen-reorder"></a>

## Reorder screens

`POST /api/screen/reorder.json`

Puts the screens in the order of the list; the first one becomes the entry screen. Pass **all** of the campaign's
screens: any you leave out keep their old position, and the order gets mixed up. IDs that are not yours
are ignored.

| Parameter | Required | Description |
|---|---|---|
| `camp` | ✓ | Campaign ID |
| `order` | ✓ | Screen IDs in the desired order: a comma-separated string, for example `"5,3,7"`, or a JSON array |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | `camp` equals `0`, or the `order` list is empty |
| `access` | The campaign was not found or is not yours |
| `screens` | Your plan does not include screens |

---

<a id="screen-test"></a>

## Test screen

`POST /api/screen/test.json`

Sends the screen to you in Telegram from @altercpatopbot: text and buttons, without media. Navigation buttons do
not work in this message. `ok` means that the message has been queued for sending.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Screen ID |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | `id` equals `0` |
| `access` | The screen was not found or is not yours |
| `busy` | More than 10 calls per minute |

---

<a id="button-add"></a>

## Add button

`POST /api/button/add.json`

Adds a button to the end of the screen's button list, up to 8 per screen. A button needs either `link` or
`target`, depending on its `kind`.

| Parameter | Required | Description |
|---|---|---|
| `screen` | ✓ | Screen ID |
| `label` | ✓ | Button caption, from 1 to 128 characters |
| `kind` | | `0` link (default), `1` go to another screen |
| `link` | | Required when `kind` = `0`: an address up to 2048 characters, like the [campaign](#camp-add) `link`, macros allowed. Ignored when `kind` = `1` |
| `target` | | Required when `kind` = `1`: ID of another screen in the same campaign. Ignored when `kind` = `0` |

```json
{
  "status": "ok",
  "data": { "id": 62, "order": 2, "label": "Learn more", "kind": 1, "link": "", "target": 31 }
}
```

| Error | Meaning |
|---|---|
| `func` | `screen` equals `0`, `label` is empty or longer than 128 characters, `link` is empty or invalid, `target` is not another screen of this campaign |
| `access` | The screen was not found or is not yours |
| `screens` | Your plan does not include screens |
| `limit` | The screen already has the maximum number of buttons |

---

<a id="button-edit"></a>

## Edit button

`POST /api/button/edit.json`

Replaces the whole button, not only the fields you pass: without `kind` it becomes a link button.
The rules are the same as when [adding](#button-add) one.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Button ID |
| `label` | ✓ | Button caption, from 1 to 128 characters |
| `kind` | | `0` link (default), `1` go to another screen |
| `link` | | Required when `kind` = `0`; cleared when `kind` = `1` |
| `target` | | Required when `kind` = `1`; reset to `0` when `kind` = `0` |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | `id` equals `0`, `label` is empty or longer than 128 characters, `link` is empty or invalid, `target` is not another screen of this campaign |
| `access` | The button was not found or is not yours |
| `screens` | Your plan does not include screens |

---

<a id="button-del"></a>

## Delete button

`POST /api/button/del.json`

Deletes a button from its screen.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Button ID |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | `id` equals `0` |
| `access` | The button was not found or is not yours |
| `screens` | Your plan does not include screens |

---

<a id="button-reorder"></a>

## Reorder buttons

`POST /api/button/reorder.json`

Puts the screen's buttons in the order of the list. Pass all of the screen's buttons; IDs that are not yours
are ignored.

| Parameter | Required | Description |
|---|---|---|
| `screen` | ✓ | Screen ID |
| `order` | ✓ | Button IDs in the desired order: a comma-separated string or a JSON array |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | `screen` equals `0`, or the `order` list is empty |
| `access` | The screen was not found or is not yours |
| `screens` | Your plan does not include screens |

---

<a id="camp-cas"></a>

## Anti-spam guard

`POST /api/camp/cas.json`

Turns the anti-spam guard on or off: the bot kicks joiners listed in the CAS, LOLS and AlterCPA Ban
spam lists and declines their join requests. The lead of such a subscriber gets the `trash` status,
and no postback is sent. The guard does not touch people who are already in the chat; for them there is
the [cleanup](#camp-clean).

The bot needs the right to ban members. You can turn the guard on with a plan that includes screens, and off on
any plan.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Campaign ID |
| `cas_ban` | ✓ | `1` — turn on, `0` — turn off |

```json
{ "status": "ok", "cas_ban": 1 }
```

| Error | Meaning |
|---|---|
| `func` | `id` equals `0`, or `cas_ban` is missing |
| `access` | The campaign was not found or is not yours |
| `screens` | Your plan does not include the guard (only when turning on) — [upgrade your plan](https://docs.altercpa.top/en/guide/billing/) |

---

<a id="camp-clean"></a>

## Start group cleanup

`POST /api/camp/clean.json`

Checks the chat's members and kicks those found in the spam lists, as well as deleted accounts. The leads of
those kicked get the `trash` status without a postback. There is no trial mode and no undo: kicks start
immediately.

Telegram does not give the bot a member list, so only people we have seen are checked: the campaign's leads
in the `approve` status and members whose join was recorded in the last 30 days. The bot
needs the right to ban members. Cleanup is available on plans that include screens.

The call returns immediately; follow the progress with [`GET camp/clean`](#camp-clean-status). Cleaning a
large group can take more than an hour.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Campaign ID |

```json
{ "status": "ok", "clean_id": 5, "total": 842, "state": 0 }
```

If there is nobody to check, the job finishes immediately: `{"status":"ok","clean_id":5,"total":0,"state":1}`.

| `state` | Meaning |
|---|---|
| `0` | Running |
| `1` | Finished |

| Error | Meaning |
|---|---|
| `screens` | Your plan does not include cleanup — [upgrade your plan](https://docs.altercpa.top/en/guide/billing/) |
| `func` | `id` equals `0` |
| `access` | The campaign was not found or is not yours |
| `running` | A cleanup of this campaign is already running |
| `held` | The campaign or its bot is under review |
| `nochat` | The bot is no longer an administrator of the campaign's chat |
| `busy` | More than 20 calls per minute |

---

<a id="camp-clean-status"></a>

## Cleanup status

`GET /api/camp/clean.json`

Returns the progress of the latest cleanup. Available on any plan. Poll it every few seconds
until `state` becomes `1`.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | Campaign ID |

If a cleanup has never been started:

```json
{ "status": "ok", "exists": false }
```

If it has:

```json
{
  "status": "ok",
  "exists": true,
  "state": 0,
  "total": 842,
  "checked": 310,
  "kicked_cas": 4,
  "kicked_dead": 12,
  "failed": 1,
  "started": 1750000000,
  "finished": 0
}
```

| Field | Meaning |
|---|---|
| `state` | `0` running, `1` finished |
| `total` / `checked` | How many members are being checked / already checked |
| `kicked_cas` | Kicked because of the spam lists, all three |
| `kicked_dead` | Deleted accounts kicked |
| `failed` | Could not be checked or kicked; a common cause is that the bot has no right to ban |
| `started` / `finished` | Unix start and finish time (`finished` = `0` while the cleanup is running) |

| Error | Meaning |
|---|---|
| `func` | `id` equals `0` |
| `access` | The campaign was not found or is not yours |

---

<a id="media-upload"></a>

## Upload media

`POST /api/media/upload.json`

Uploads a photo or video for a welcome, screen or broadcast. Send the file in the `file` field of a
`multipart/form-data` request:

```bash
curl -H "Authorization: Bearer 3f9a1c…b07e" \
     -F "file=@welcome.jpg" \
     "https://my.altercpa.top/api/media/upload.json"
```

- **Formats:** photo — `jpg`, `jpeg`, `png`, `webp`, `gif`; video — `mp4`, `mov`, `webm`. The type
  is determined by the file name extension.
- **Size:** the whole request up to 20 MiB. Telegram accepts photos up to 10 MB; compress larger ones,
  otherwise they will not be delivered.
- **Rate:** 20 uploads per hour per account, failed ones count too.

```json
{ "status": "ok", "media": "42/5d41402abc4b2a76b9719d911017c592.jpg", "media_type": 1 }
```

Pass both fields, `media` and `media_type` (`1` photo, `2` video), to
[`camp/add`](#camp-add), [`camp/edit`](#camp-edit), [`screen/add`](#screen-add),
[`screen/edit`](#screen-edit) or the [broadcast](broadcasts.md) calls.

You can attach one value from the response in several places, but don't put it off: an upload is
kept for 48 hours, after which you get the `media` error and have to upload the file again. This does not affect
campaigns and screens that are already saved. In their data `media` looks different; for other
campaigns and screens, use the value from the upload response, not the one from the saved campaign or screen.

| Error | Meaning |
|---|---|
| `func` | The request has no `file` field, or the file could not be saved |
| `type` | The format is not in the list above |
| `size` | The request is larger than 20 MiB, or it is not `multipart/form-data` |
| `busy` | More than 20 uploads per hour |
