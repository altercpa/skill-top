# Authentication & conventions

The rules shared by every API section: how to pass the key, send parameters, parse the response and understand an error.
Read this page before your first request; the other pages do not repeat these rules.

<a id="auth"></a>

## Authentication

Every request is authenticated with an API key. The key gives access to the account's data, bots and billing: keep it on
your server, never put it in page code and never publish it.

<a id="api-key"></a>

### API key (scripts, recommended)

The key is in your [Profile](https://docs.altercpa.top/en/guide/profile/#api-key) and is written as `{user_id}-{user_api}`: the account ID,
a hyphen and 40 hexadecimal characters, for example `42-3f9a1c…b07e`. There are two ways to pass it.

**The `Authorization` header** works for every call. It takes only the key itself, without `42-`:

```bash
curl -H "Authorization: Bearer 3f9a1c…b07e" \
     "https://my.altercpa.top/api/camp/get.json?id=5"
```

**The `id` parameter** in the query string takes the whole key:

```bash
curl "https://my.altercpa.top/api/profile/info.json?id=42-3f9a1c…b07e"
```

Many calls take an `id` of their own: a bot, campaign or broadcast. So whether the parameter works depends on the method:

- **POST**: the key goes in the query string, the object's `id` in the body. They do not interfere.
- **GET** with its own `id`: both values cannot fit in one parameter, so use the header.

```bash
curl "https://my.altercpa.top/api/camp/pause.json?id=42-3f9a1c…b07e" \
     -d id=5 -d pause=1
```

If the `id` in the query string looks like a key (a number, a hyphen, anything after it), only it is checked and the
header is ignored. The account ID must match the key's owner, otherwise `key` is returned. An ordinary numeric `id`
does not affect authentication.

The key never expires. You can change it in your Profile or with
[`profile/apikey`](profile.md#profile-apikey); the old key stops working immediately.

---

<a id="conventions"></a>

## Conventions

<a id="request"></a>

### Request

- **GET reads, POST changes.** There are two exceptions: [`transfer/token`](transfer.md#transfer-token) creates the
  token on the first call, and [`pay/check`](billing.md#pay-check) can credit a payment.
- **The POST body** is JSON (`Content-Type: application/json`) or a form (`application/x-www-form-urlencoded`), up to
  1 MiB. Files are uploaded as `multipart/form-data` and have their own limits.
- When names match, the value in the body takes precedence over the one in the query string.
- **Booleans**: `true`, `1`, `yes` and `on` mean yes, anything else means no. The `leads` and `keep_postbacks` switches of
  a [transfer](transfer.md#how-it-works) are stricter: an unrecognised value is `func`.
- **ID lists**: a JSON array or a comma-separated string, up to 500 values; the rest are dropped.
- **Paths** end in `.json`, exports in `.csv`. `pay/resume`, `pay/cancel` and `pay/check` have no extension.

> [!WARNING]
> **Check the `Content-Type` header**
>
> The API answers malformed JSON with `func` and does nothing. JSON sent without the `Content-Type: application/json`
> header is treated as a request with no parameters: usually that is `func`, but a call where every field is optional
> answers `ok` and changes nothing.

<a id="response"></a>

### Response

The response comes with **HTTP 200** and `Content-Type: application/json` on both success and error. Look at the `status`
field.

Most often the fields are at the top level:

```json
{ "status": "ok", "api_key": "3f9a1c…b07e" }
```

Lists and some objects come inside `data`:

```json
{ "status": "ok", "data": [ … ] }
```

Each call's example shows its response format. An error always looks the same:

```json
{ "status": "error", "error": "func" }
```

- **A failure on the tracker side** comes as `"status": "ok"` with an `error` field. This is how
  [connecting a tracker](profile.md#profile-tracker-set) and the [flow](campaigns.md#camp-flow) calls respond.
- **Time** is in Unix seconds; `0` means "not set".
- **Telegram chat and user IDs** do not fit in 32 bits; for groups and channels they are negative.
- **CSV** is served as `text/csv`. An unknown path and a wrong method get a plain-text `404` or `405`.

A response check that covers both kinds of error:

```python
import requests

def top(method, path, **params):
    r = requests.request(
        method, f"https://my.altercpa.top/api/{path}",
        headers={"Authorization": "Bearer 3f9a1c…b07e"},
        params=params if method == "GET" else None,
        json=params if method == "POST" else None,
        timeout=40)
    r.raise_for_status()
    body = r.json()
    if body.get("error"):
        raise RuntimeError(f"{path}: {body['error']}")
    return body

print(top("GET", "bots/list.json")["data"])
```

---

<a id="errors"></a>

## System errors

Codes shared by all sections. `key`, `ban` and `db` are possible in any call, the others where they apply.

| Error | Meaning |
|---|---|
| `key` | The key is missing, invalid or has already been changed |
| `ban` | The account is blocked or deleted |
| `unpaid` | The subscription has ended and the grace period is over |
| `access` | The key is valid, but the object is not yours or does not exist |
| `func` | A required parameter is missing or invalid |
| `limit` | A plan limit or a maximum count has been reached |
| `busy` | Requests are too frequent, or the same operation is already running. Wait a minute, or up to an hour for file uploads |
| `held` | The bot or campaign is under review, the action is unavailable |
| `db` | Temporary error, retry the request. If it persists, contact support |

Codes of individual calls (`exists`, `token`, `webhook`, `price` and others) are described next to them.

**Grace period.** The web dashboard closes as soon as the subscription ends, while the API keeps working with your key for
7 more days and then answers `unpaid`. Without a subscription you still have the profile, billing, CRM management, the
transfer token and recipient lookup, so you can always check the status and renew the plan. What happens to bots and
campaigns is described in [Billing & tariffs](https://docs.altercpa.top/en/guide/billing/#what-happens-when-your-plan-expires).
