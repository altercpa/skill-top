# Leads, journal & stats

Reading data: leads as a list and as CSV, joins and leaves in a chat, ready-made statistics and the
postback log. You can also send a test postback to your tracker from here.

<a id="recipe"></a>

## Typical task: export yesterday's leads

Day boundaries are in UTC. Both bounds are included in the selection, so the end of the day is 23:59:59.

```bash
API=https://my.altercpa.top/api
AUTH="Authorization: Bearer 3f9a1c…b07e"
FROM=$(( $(date -u +%s) / 86400 * 86400 - 86400 ))
TO=$(( FROM + 86399 ))

# How many leads and in which statuses
curl -G -H "$AUTH" -d from=$FROM -d to=$TO "$API/leads/summary.json"

# A file with all of them; add -d status=2 to get only the approved ones
curl -G -H "$AUTH" -d from=$FROM -d to=$TO -o leads.csv "$API/leads/export.csv"
```

The dates refer to when the lead was **created**, while the status is the current one. Someone who
started the bot yesterday and joined today appears in yesterday's export with the status `approve`.

<a id="rules"></a>

## General rules

- **Subscription.** Every call requires an active subscription (the free plan counts too),
  otherwise `unpaid`.
- **Errors.** Besides those listed in the tables, any call can return `key`, `ban`, `unpaid` and `db`
  ([system errors](authentication.md#errors)).
- **Statistics limit.** All `stats/*` calls together get 60 requests per minute per account, beyond
  that `busy`.
- **Time** is in Unix seconds, `0` means not set. `from` and `to` are included in the selection.
- **Codes are numbers only.** `status=approve` or a code that isn't in the table gives `func`; an
  empty `status=` does not filter. The same goes for `action`.
- **Pages.** `limit` is 50 by default, 200 at most; `offset` is how many records to skip.
  The response has no total count: keep reading while full pages arrive. Set `to` so that new
  records don't shift the pages.

---

<a id="lead-statuses"></a>

## Lead statuses

| Code | Status | In CSV and postbacks | Meaning |
|---|---|---|---|
| `0` | Start | `wait` | Pressed Start in the bot but has not joined yet |
| `1` | Request | `hold` | Sent a join request that is awaiting a decision |
| `2` | Approve | `approve` | Joined the chat, or the request was approved |
| `3` | Cancel | `cancel` | Left on their own |
| `4` | Trash | `trash` | Removed or banned |

When a status changes and when a postback is sent is covered in
[Lead lifecycle](https://docs.altercpa.top/en/guide/leads/).

---

<a id="leads-list"></a>

## Leads list

`GET /api/leads/list.json`

Your leads, newest first. All filters are optional and combine.

| Parameter | Description |
|---|---|
| `campaign` | Filter by campaign ID (`0` or absent: all campaigns) |
| `status` | [Lead status](#lead-statuses) code, `0`–`4`; without the parameter, all statuses |
| `from` / `to` | Lead creation time |
| `q` | Subscriber: a number is an exact Telegram ID, anything else is part of a username (a leading `@` is ignored) |
| `limit` | Page size (default 50, maximum 200) |
| `offset` | How many records to skip |

```json
{
  "status": "ok",
  "data": [
    {
      "id": 1001,
      "campaign": 12,
      "bot": 7,
      "click": "abc456xyz",
      "subscriber": 9876543210,
      "username": "alice",
      "status": 2,
      "start_time": 1747735200,
      "join_time": 1747735260,
      "leave_time": 0,
      "created": 1747735200
    }
  ]
}
```

If nothing is found, `data` is an empty array.

| Field | Meaning |
|---|---|
| `campaign` / `bot` | Campaign and bot IDs |
| `click` | Click id from the deep link; empty if the lead came through a campaign link without a click |
| `subscriber` / `username` | The subscriber's Telegram ID and username; the username may be empty |
| `start_time` | The last press of Start: starting again updates the time |
| `join_time` | The last join; `0` means they have not joined yet |
| `leave_time` | The last leave or removal; it stays after a rejoin, so use `status` for the current state |
| `created` | When the lead was created, i.e. the first start. `from`, `to` and the sort order use it |

Someone who opens the bot without a campaign code does not become a lead and is not in the list.

---

<a id="leads-summary"></a>

## Per-status counts

`GET /api/leads/summary.json`

How many leads are in each status under the same filters as the [list](#leads-list). The `status`
parameter is ignored: the response always contains the breakdown by all statuses.

| Parameter | Description |
|---|---|
| `campaign` | Filter by campaign ID |
| `from` / `to` | Lead creation time |
| `q` | Subscriber: a number is an exact Telegram ID, anything else is part of a username |

```json
{
  "status": "ok",
  "total": 540,
  "counts": {
    "0": 50,
    "1": 12,
    "2": 420,
    "3": 35,
    "4": 23
  }
}
```

`total` and `counts` are at the top level of the response, without `data`. The keys of `counts` are
status codes as strings. A status with no leads is missing from the response: treat it as zero.

---

<a id="leads-export"></a>

## Lead export to CSV

`GET /api/leads/export.csv`

The same leads as a file. The filters are those of the [leads list](#leads-list): `campaign`,
`status`, `from`, `to`, `q`, but without `limit` and `offset`.

The file holds at most **100,000 rows**, the newest ones; nothing tells you that it was cut. If you
get exactly that many rows, export in parts by narrowing `from` and `to`.

The response is `text/csv; charset=utf-8` with a UTF-8 BOM, comma-separated, with the file name
`leads-YYYYMMDD.csv`. Columns:

```
created,status,subscriber,username,campaign,bot,click,started,joined,left
```

- `status` is a word, not a code: `wait`, `hold`, `approve`, `cancel`, `trash`.
- `created`, `started`, `joined`, `left` are times in UTC, `YYYY-MM-DD HH:MM:SS`; empty if the event
  did not happen.
- `campaign` is the campaign name, or its code if it has no name; if you no longer have the campaign, `#<id>`.
- `bot` is the bot's username without `@`, or `#<id>`.

To keep a spreadsheet from running someone else's text as a formula, in `username`, `campaign`,
`bot` and `click` an apostrophe `'` is placed before `=`, `+`, `-`, `@`, a tab or a line break: at
the start of the value and after a `;` inside it. Strip it if you match clicks against your tracker.

An error before the export starts arrives as ordinary JSON, so check the `Content-Type` of the
response. If something fails midway, the file simply breaks off.

---

<a id="journal-list"></a>

## Chat activity journal

`GET /api/journal/list.json`

All joins, leaves and requests of one chat, newest first, including **organic** ones: people who
didn't come through your campaign. Organic activity creates no leads and sends no postbacks; if
tracking it is turned off in the campaign, it does not get into the journal.

Records are kept for a limited time, currently **30 days**. If you need a longer history, export the
journal regularly.

| Parameter | Required | Description |
|---|---|---|
| `bot` | ✓ | ID of your bot |
| `chat` | ✓ | Telegram chat ID, including the minus sign: `-1001234567890` |
| `action` | | Action code from the table below; without the parameter, all |
| `paid` | | `1`: only with a lead, any other value: only organic; without the parameter, all |
| `from` / `to` | | Event time |
| `limit` | | Page size (default 50, maximum 200) |
| `offset` | | How many records to skip |

```json
{
  "status": "ok",
  "data": [
    {
      "id": 5001,
      "chat": -1001234567890,
      "subscriber": 9876543210,
      "username": "alice",
      "action": 0,
      "lead": 1001,
      "time": 1747735260
    }
  ]
}
```

`lead` is the ID of the linked lead, or `0` for organic activity. If nothing is found, `data` is an empty array.

| `action` | In CSV | Meaning |
|---|---|---|
| `0` | `join` | Joined |
| `1` | `leave` | Left on their own |
| `2` | `ban` | Removed or banned |
| `3` | `request` | Sent a join request |

| Error | Meaning |
|---|---|
| `func` | `bot` or `chat` is missing, or `action` is not in the code table |
| `access` | The bot is not yours |

---

<a id="journal-export"></a>

## Journal export to CSV

`GET /api/journal/list.csv`

The same journal as a file. The parameters are those of the [activity journal](#journal-list), but
without `limit` and `offset`: `bot` and `chat` are required, `action`, `paid`, `from` and `to` are optional.

The format, the 100,000-row cap and the behaviour on failure are the same as in the
[lead export](#leads-export). The file name is `activity-YYYYMMDD.csv`. Columns:

```
time,subscriber,username,action,type
```

- `time` is the time in UTC, `YYYY-MM-DD HH:MM:SS`.
- `action` is a word: `join`, `leave`, `ban`, `request`.
- `type` is `paid` if the record is linked to a lead, otherwise `organic`.

| Error | Meaning |
|---|---|
| `func` | `bot` or `chat` is missing, or `action` is not in the code table |
| `access` | The bot is not yours |

---

<a id="stats-summary"></a>

## Summary statistics

`GET /api/stats/summary.json`

Counters and conversion over a period for the whole account or one campaign.

| Parameter | Description |
|---|---|
| `campaign` | Campaign ID; without the parameter, the whole account |
| `from` / `to` | Period; by default the last 30 days, including today |

How the figures are counted in all `stats/*` calls:

- **Leads** are taken by creation date and **current** status. Each lead is counted once, so the
  five statuses add up to the number of starts, and the figures for past days change as leads
  join and leave.
- **The period** is rounded to whole UTC days: `from` down, `to` to the end of the day, but no later
  than the current moment. The bounds go no further back than 400 days: earlier ones are moved up.
- **Organic and chat activity** come from the [journal](#journal-list), so for days older than its
  retention period they are zero.
- **Delay.** `summary`, `series` and `campaigns` are refreshed every 5 minutes; `report` is
  computed on every request.

```json
{
  "status": "ok",
  "totals": {
    "wait": 50,
    "hold": 12,
    "approve": 420,
    "cancel": 35,
    "trash": 23,
    "org_join": 150,
    "org_leave": 42
  },
  "starts": 540,
  "confirms": 420,
  "unsubs": 35,
  "lefts": 23,
  "cr": 0.7777777777777778
}
```

The fields are at the top level of the response, without `data`.

| Field | Meaning |
|---|---|
| `totals` | Leads by [status](#lead-statuses) and organic activity: `org_join` is joins, `org_leave` is leaves together with bans |
| `starts` | All starts: the sum of the five statuses |
| `confirms` / `unsubs` / `lefts` | The same as `approve`, `cancel` and `trash` |
| `cr` | Conversion `approve / starts`: a fraction from 0 to 1, not rounded |

With the `campaign` filter, organic activity is counted for the campaign's chat. If several campaigns
are set up for one chat, each shows all of it, so don't add up `org_*` across campaigns.

| Error | Meaning |
|---|---|
| `access` | The campaign is not yours or does not exist |
| `busy` | More than 60 statistics requests per minute |

---

<a id="stats-series"></a>

## Daily time series

`GET /api/stats/series.json`

The same counters by day, for charts. The counting rules are in
[summary statistics](#stats-summary).

| Parameter | Description |
|---|---|
| `campaign` | Campaign ID; without the parameter, the whole account |
| `from` / `to` | Period; by default the last 30 days |

```json
{
  "status": "ok",
  "series": [
    { "date": "2026-05-20", "wait": 5, "hold": 1, "approve": 19, "cancel": 2, "trash": 0, "org_join": 8, "org_leave": 3 },
    { "date": "2026-05-21", "wait": 4, "hold": 0, "approve": 15, "cancel": 1, "trash": 1, "org_join": 5, "org_leave": 2 }
  ],
  "group": "day"
}
```

Days go in order, oldest first. A day with no leads and no organic activity is **skipped**: fill in
the zeros yourself for a continuous chart. Leads are placed on the day they were created, organic
activity on the day of the event. `group` is always `"day"`.

| Error | Meaning |
|---|---|
| `access` | The campaign is not yours or does not exist |
| `busy` | More than 60 statistics requests per minute |

---

<a id="stats-campaigns"></a>

## Top campaigns

`GET /api/stats/campaigns.json`

The campaigns with the most approved leads over a period: sorted by `approve`, then by `starts` when
equal, then by ID. Only non-deleted campaigns with at least one lead in the period are included.
The counting rules are in [summary statistics](#stats-summary).

| Parameter | Description |
|---|---|
| `from` / `to` | Period; by default the last 30 days |
| `limit` | How many campaigns to return, `1`–`50`; by default and for any other value, 5 |

```json
{
  "status": "ok",
  "data": [
    {
      "id": 12,
      "name": "Spring promo",
      "code": "abc123",
      "chat_title": "My Channel",
      "wait": 50,
      "hold": 12,
      "approve": 420,
      "cancel": 35,
      "trash": 23,
      "starts": 540,
      "cr": 0.7777777777777778
    }
  ]
}
```

`starts` is the sum of the five statuses, `cr` is the fraction `approve / starts` from 0 to 1. There
is no organic activity here. If you need all campaigns at once, including deleted ones, use the
[grouped report](#stats-report) with `group=campaign`.

| Error | Meaning |
|---|---|
| `busy` | More than 60 statistics requests per minute |
| `db` | Temporary error, retry the request |

---

<a id="stats-report"></a>

## Grouped report

`GET /api/stats/report.json`

The table from the **Statistics** page: leads by status and chat activity by day, campaign or bot.
Deleted campaigns are included too. The counting rules are in [summary statistics](#stats-summary).

| Parameter | Description |
|---|---|
| `group` | Grouping: `date`, `campaign` or `bot`. By default and for an unknown value, `date` |
| `traffic` | Whose activity to count: `all` (default), `organic` or `campaign` (leads only). Affects **only** `joins`, `leaves` and `bans` |
| `from` / `to` | Period; by default the last 30 days |
| `bots` | Comma-separated bot IDs, up to 500 |
| `campaigns` | Comma-separated campaign IDs, up to 500 |

IDs in `bots` and `campaigns` that aren't yours give no error, they just add nothing. A value that is
not an ID (`0` included) gives `func`; an empty list does not filter.

```json
{
  "status": "ok",
  "group": "date",
  "traffic": "all",
  "rows": [
    {
      "key": "2026-06-20",
      "label": "2026-06-20",
      "total": 540,
      "valid": 517,
      "wait": 50,
      "hold": 12,
      "approve": 420,
      "cancel": 35,
      "trash": 23,
      "cr": 0.7777777777777778,
      "validity": 0.9574074074074074,
      "joins": 95,
      "leaves": 18,
      "bans": 4
    }
  ],
  "totals": {
    "key": "",
    "label": "",
    "total": 540,
    "valid": 517,
    "wait": 50,
    "hold": 12,
    "approve": 420,
    "cancel": 35,
    "trash": 23,
    "cr": 0.7777777777777778,
    "validity": 0.9574074074074074,
    "joins": 95,
    "leaves": 18,
    "bans": 4
  }
}
```

| Field | Meaning |
|---|---|
| `key` | Group key: a date (`YYYY-MM-DD`) or a campaign/bot ID as a string |
| `label` | Label: the date, the campaign name (its code if it has no name) or the bot's `@username`; if there is none, `#<id>` |
| `code` | Campaign code; present only with `group=campaign` |
| `total` | All leads: the sum of the five statuses |
| `valid` | All leads except `trash` |
| `wait`…`trash` | Counters by lead status |
| `cr` | `approve / total`, a fraction from 0 to 1 |
| `validity` | `valid / total`, a fraction from 0 to 1 |
| `joins` / `leaves` / `bans` | Activity in your campaigns' chats: joins, voluntary leaves, removals and bans |

Days go newest first, campaigns and bots by `total` descending, then `approve`. `totals` is the total
across all rows, with `cr` and `validity` computed from the overall sums. If several campaigns are set
up for one chat, with `group=campaign` all of its activity is shown on the campaign with the lowest ID.

| Error | Meaning |
|---|---|
| `func` | `bots` or `campaigns` contains a value that is not an ID |
| `busy` | More than 60 statistics requests per minute |
| `db` | Temporary error, retry the request |

---

<a id="stats-report-csv"></a>

## Grouped report as CSV

`GET /api/stats/report.csv`

The [grouped report](#stats-report) as a file, with the same parameters. The response is
`text/csv; charset=utf-8` with a UTF-8 BOM, the file name is `stats-YYYYMMDD.csv`. Columns:

```
date,total,valid,wait,hold,approve,cancel,trash,cr,validity,joins,leaves,bans
```

- The first column is named after the grouping: `date`, `campaign` or `bot`. With `group=campaign` it
  is followed by `code`.
- `cr` and `validity` are fractions with four decimal places.
- The last row is the total, with `total` in its first column.
- Labels are protected with an apostrophe as in the [lead export](#leads-export), so a bot always
  looks like `'@YourBot`.

| Error | Meaning |
|---|---|
| `func` | `bots` or `campaigns` contains a value that is not an ID |
| `busy` | More than 60 statistics requests per minute |
| `db` | Temporary error, retry the request |

---

<a id="postback-list"></a>

## Postback log

`GET /api/postback/list.json`

What went to your tracker and what it answered, newest first: postbacks for lead statuses and CRM
operator events. Start with this call when a conversion is missing from the tracker: `lead=1001`
shows all postbacks of one lead.

A postback that is still being retried appears after the last attempt, usually within 6 minutes.
There is no record at all if the postback was not sent: no URL is set for the status, or the
unsubscribe came later than the [unsubscribe window](https://docs.altercpa.top/en/guide/campaigns/).

| Parameter | Required | Description |
|---|---|---|
| `lead` | | Only this lead |
| `campaign` | | Only leads of this campaign |
| `limit` | | Page size (default 50, maximum 200) |
| `offset` | | How many records to skip |

```json
{
  "status": "ok",
  "days": 30,
  "data": [
    {
      "id": 5012,
      "time": 1747735262,
      "event": 2,
      "lead": 1001,
      "campaign": 12,
      "subscriber": 9876543210,
      "username": "alice",
      "result": "failed",
      "code": 200,
      "attempts": 1,
      "reason": "bad-click",
      "url": "https://track.example.com/postbacks/***?click=abc456xyz&status=approve"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `days` | How many days records are kept; sits next to `data` |
| `time` | Time of the last attempt |
| `event` | [Lead status](#lead-statuses) code, or `10` for a CRM operator event |
| `campaign`, `subscriber`, `username` | Whose lead it is; `0` and empty if you no longer have the lead |
| `result` | `sent`: the tracker accepted it, `failed`: it did not |
| `code` | HTTP status of the last attempt; `0` means there was no response |
| `attempts` | How many attempts were made, at most 3. `1` on a failed record means the answer was final |
| `reason` | Reason for the failure, see below |
| `url` | The address sent; keys and anything that may be secret are replaced with `***` |

`code: 200` together with `failed` is not a mistake in the log: the tracker responded but refused. In
that case `reason` holds its error code, for example `bad-click`. If the tracker sent no code,
`reason` is empty. The other reasons:

| `reason` | Meaning |
|---|---|
| `network` | No response: a 3-second timeout, DNS, TLS or a refused connection |
| `blocked` | The address is not public |
| `url` | Invalid address |
| `long` | The address is longer than 2048 characters, the request was not sent |

---

<a id="postback-test"></a>

## Test a postback

`POST /api/postback/test.json`

Sends one real request to a **saved** postback URL and returns the tracker's answer right away. The
click id is made up and starts with `toptest`, and `{lead}` gets the same value; `{subscriber}` and
`{username}` are empty. The tracker may record a test lead from this request. The test is not
retried and does not get into the log.

```bash
curl -H "Authorization: Bearer 3f9a1c…b07e" -d event=approve -d campaign=12 \
     "https://my.altercpa.top/api/postback/test.json"
```

| Parameter | Required | Description |
|---|---|---|
| `event` | ✓ | `wait`, `hold`, `approve`, `cancel` or `trash` |
| `campaign` | | Campaign ID. If it has at least one URL of its own, only its URLs are used, otherwise the global ones. `0` or no parameter means the global ones |

```json
{
  "status": "ok",
  "result": "failed",
  "code": 200,
  "reason": "bad-click",
  "url": "https://track.example.com/postbacks/***?click=toptest4f2a9c1b7d3e&status=approve",
  "click": "toptest4f2a9c1b7d3e",
  "source": "global"
}
```

`result`, `code`, `reason` and `url` are the same as in the [log](#postback-list). `status: ok` only
means that the test ran: whether the tracker accepted it is in `result`. The reasons `bad-click`,
`no-id` and `bad-id` are normal for a test: the request arrived, and the tracker doesn't know the
made-up click. `source` is whose URL was used: `campaign` or `global`.

| Error | Meaning |
|---|---|
| `func` | Unknown `event` |
| `access` | The campaign is not yours, is deleted or does not exist |
| `empty` | No URL is set for this event |
| `noclick` | The URL has no `{click}` macro, so the request is not sent |
| `busy` | More than 5 tests per minute |
| `db` | Temporary error, retry the request |
