# Profile & tracker

Account data and the settings shared by all campaigns: the API key, global postbacks, notifications, language and the
AlterCPA Lite connection. Every call works without an active subscription too. The request format and common errors are
described in [Authentication & conventions](authentication.md).

**Typical task:** before a launch, find out whether the plan is active and whether there are campaign slots left, then set
the global postback for joins.

```bash
AUTH="Authorization: Bearer 3f9a1c…b07e"

# active, tariff.campaigns and usage.campaigns
curl -H "$AUTH" "https://my.altercpa.top/api/profile/info.json"

# the other four templates stay unchanged
curl -H "$AUTH" "https://my.altercpa.top/api/profile/postbacks.json" \
     --data-urlencode "approve=https://track.example/postback?click={click}&status=approve"
```

---

<a id="profile-info"></a>

## Profile data

`GET /api/profile/info.json`

Returns the whole account: key, subscription end, plan with its limits, slots in use, global postbacks and notifications.
No parameters.

```json
{
  "status": "ok",
  "id": 42,
  "login": "johndoe",
  "name": "John Doe",
  "lang": "en",
  "api_key": "3f9a1c…b07e",
  "created": 1751328000,
  "paid_until": 1782950400,
  "active": true,
  "tariff": {
    "id": 2,
    "code": "cat",
    "name": "Kitty",
    "campaigns": 15,
    "broadcasts": true,
    "broadcasts_day": 1350,
    "screens": true,
    "crm": false,
    "operators": 0
  },
  "usage": {
    "campaigns": 3
  },
  "postbacks": {
    "wait": "",
    "hold": "",
    "approve": "https://track.example/postbacks/TOKEN?click={click}&uid={lead}&name={username}&status=approve",
    "cancel": "https://track.example/postbacks/TOKEN?click={click}&uid={lead}&name={username}&status=cancel",
    "trash": "https://track.example/postbacks/TOKEN?click={click}&uid={lead}&name={username}&status=trash"
  },
  "notify": {
    "tariff": true,
    "leads": true
  }
}
```

| Field | Meaning |
|---|---|
| `login`, `name` | Username and name from Telegram |
| `lang` | Interface language: `ru` or `en` |
| `api_key` | The key without the `{user_id}-` prefix, ready for the `Authorization` header |
| `created` | Registration time |
| `paid_until` | End of the subscription; `0` if no plan has been activated yet |
| `active` | `true` while the subscription is running, including on the free plan. The grace period does not count |
| `tariff.id`, `tariff.code` | Plan ID and code |
| `tariff.name` | Name in the account's language |
| `tariff.campaigns` | Campaign limit, `-1` for unlimited |
| `tariff.broadcasts` | Whether broadcasts are available |
| `tariff.broadcasts_day` | Daily limit on manual broadcasts. With `broadcasts: true`, a value of `0` means "unlimited" |
| `tariff.screens` | Whether message screens and audience protection are available |
| `tariff.crm`, `tariff.operators` | Whether the CRM is available and how many operator seats it has |
| `usage.campaigns` | How many slots are in use. All campaigns except deleted ones count, including paused ones |
| `postbacks` | Global templates. An empty string means there is no global postback for that event |
| `notify` | Notifications, see [Set notifications](#profile-notify) |

| Error | Meaning |
|---|---|
| `db` | Temporary error, retry the request |

---

<a id="profile-apikey"></a>

## Regenerate API key

`POST /api/profile/apikey.json`

Issues a new API key. The old one stops working immediately, and so do any unused login links created in
your Profile. No parameters.

```json
{ "status": "ok", "api_key": "c81d07…5e2f" }
```

`api_key` contains 40 characters without the prefix. It is ready as is for the `Authorization` header; for the `id`
parameter, add the account ID: `42-c81d07…5e2f`. Save it from the response: the next request with the old key returns `key`.

| Error | Meaning |
|---|---|
| `db` | Temporary error, retry the request |

---

<a id="profile-postbacks"></a>

## Set global postbacks

`POST /api/profile/postbacks.json`

Sets the global postback templates. They fire only in campaigns that have no postback URLs of their own:
if a campaign has at least one, the global ones are not used in it at all.
Only the fields you pass are changed; an empty string clears a template, and `null` gets `func`.

| Parameter | Description |
|---|---|
| `wait` | URL for the **Start** event: the subscriber opened the bot from the link |
| `hold` | URL for the **Request** event: a join request was sent |
| `approve` | URL for the **Approve** event: the subscriber joined or their request was accepted |
| `cancel` | URL for the **Cancel** event: the subscriber left on their own within the unsubscribe window |
| `trash` | URL for the **Trash** event: the subscriber was removed or banned within the unsubscribe window |

A URL starts with `http://` or `https://` and is at most 2048 characters long. If even one does not qualify, none are
saved. Macros such as `{click}` are listed in the [macro reference](https://docs.altercpa.top/en/trackers/#macro-reference). In a form, encode the
value (`--data-urlencode` in curl), otherwise an `&` inside the URL cuts it short.

```json
{ "status": "ok" }
```

`ok` is also returned when no field was recognised. You can check what was saved with
[Profile data](#profile-info), and the sending with a [postback test](leads-stats.md#postback-test).

| Error | Meaning |
|---|---|
| `func` | One of the URLs does not start with `http://` or `https://`, or is longer than 2048 characters |
| `db` | Temporary error, retry the request |

---

<a id="profile-notify"></a>

## Set notifications

`POST /api/profile/notify.json`

Turns the notifications sent by the service bot on and off. A field you do not pass is left unchanged.

| Parameter | Description |
|---|---|
| `tariff` | Reminders that the plan is ending. The message about a successful payment is always sent |
| `leads` | Lead notifications from all campaigns. `false` turns them off even if they are on in the campaign itself |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `db` | Temporary error, retry the request |

---

<a id="profile-lang"></a>

## Set language

`POST /api/profile/lang.json`

Changes the language of the web dashboard and the service bot. It also determines the plan names in API responses.

| Parameter | Required | Description |
|---|---|---|
| `lang` | ✓ | `en` or `ru`, in lowercase |

```json
{ "status": "ok", "lang": "ru" }
```

| Error | Meaning |
|---|---|
| `func` | `lang` is not `en` or `ru` |
| `db` | Temporary error, retry the request |

---

<a id="profile-tracker"></a>

## Tracker integration status

`GET /api/profile/tracker.json`

Shows whether an AlterCPA Lite tracker is connected. The tracker key is not returned. This call does not test the
connection to the tracker.

```json
{ "status": "ok", "connected": true, "domain": "track.example" }
```

If no tracker is connected, `connected` is `false` and `domain` is empty.

| Error | Meaning |
|---|---|
| `db` | Temporary error, retry the request |

---

<a id="profile-tracker-set"></a>

## Connect / disconnect the tracker

`POST /api/profile/tracker.json`

Connects AlterCPA Lite or disconnects it. When connecting, we check the key on your tracker and write the five global
postbacks. Setup from the web dashboard is described in [AlterCPA Lite integration](https://docs.altercpa.top/en/trackers/altercpa-lite/).

| Parameter | Required | Description |
|---|---|---|
| `domain` | ✓ | Tracker domain without `https://` or a path, for example `track.example`. The tracker must be reachable over HTTPS |
| `key` | When connecting | API key from the tracker in the form `{user_id}-{user_api}`. This is the AlterCPA Lite key, not the AlterCPA TOP one |

```bash
curl -H "Authorization: Bearer 3f9a1c…b07e" \
     "https://my.altercpa.top/api/profile/tracker.json" \
     -d domain=track.example -d key=7-a90c44…1d3b
```

```json
{
  "status": "ok",
  "connected": true,
  "domain": "track.example",
  "postback_sample": "https://track.example/postbacks/TOKEN?click={click}&uid={lead}&name={username}&status=approve"
}
```

`postback_sample` shows the template written for the **Approve** event.

> [!WARNING]
> **Connecting replaces the global postbacks**
>
> All five templates are overwritten, including those you set by hand. If you need them, save them first from
> [Profile data](#profile-info).

**Disconnecting.** Pass an empty `domain`. A request with no `domain` at all (or with `null`) changes nothing and answers
`func`. The global postbacks stay and keep being sent until you clear them.

```bash
curl -H "Authorization: Bearer 3f9a1c…b07e" \
     "https://my.altercpa.top/api/profile/tracker.json" -d domain=
```

```json
{ "status": "ok", "connected": false }
```

**The tracker did not respond or rejected the key.** The response comes with `"status": "ok"` and an `error` field, and
the settings are not changed:

```json
{ "status": "ok", "error": "connect" }
```

| Error | Meaning |
|---|---|
| `connect` | Comes with `"status": "ok"`: the domain is unreachable, the key is invalid or this is not AlterCPA Lite |
| `func` | `domain` is missing, it contains `/`, `?` or `#` (for example, `https://` was included), or `key` is missing |
| `busy` | More than 15 connection attempts per minute |
| `db` | Temporary error, retry the request |
