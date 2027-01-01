# AI operators

An AI operator answers subscribers in the [CRM](https://docs.altercpa.top/en/crm/) by itself, on your own OpenAI or z.ai key. The API covers its
whole life: create it, write its instructions, save a provider key, fill the knowledge base, turn it on, turn it off and
delete it. You pay the provider directly for the model's work.

<a id="recipe"></a>

## Typical task: launch an AI operator

You need a [team](crm.md#crm-team) with a bot that has the [CRM turned on](crm.md#crm-bot). In the examples
`3f9a1c…b07e` is your API key, the team is `3` and the bot is `42`.

```bash
TOP="https://my.altercpa.top/api"
AUTH="Authorization: Bearer 3f9a1c…b07e"
JSON="Content-Type: application/json"
```

**1. Create the operator.** It starts turned off, with one ready-made step, `start`.

```bash
curl -H "$AUTH" -H "$JSON" -d '{"name":"Helper","team":3}' "$TOP/crm/ai/operator.json"
# {"id":12,"status":"ok"}
```

**2. Choose the bot.** A save requires every field.

```bash
curl -H "$AUTH" -H "$JSON" "$TOP/crm/ai/operator.json" -d '{
  "operator": 12, "name": "Helper", "team": 3, "start": 0, "priority": 0, "mark": true,
  "check_prompt": "", "bots": [42], "limit_dialog": 0, "limit_day": 0
}'
# {"state":"off","status":"ok"}
```

**3. Save the provider key.** This starts the check of the instructions.

```bash
curl -H "$AUTH" -H "$JSON" "$TOP/crm/ai/provider.json" \
     -d '{"operator":12,"slot":1,"type":1,"level":2,"api_key":"sk-…9fQa"}'
# {"model":"gpt-6.1-terra","status":"ok","tail":"9fQa"}
```

**4. Wait for the check.** Read the operator every few seconds until `mod.state` is `1`.
See [Waiting for checks](#polling) for details.

```bash
curl -H "$AUTH" "$TOP/crm/ai/operator.json?operator=12"
# {"status":"ok","data":{…,"mod":{"state":1,"flags":0,"error":0},…}}
```

**5. Turn it on.** The operator takes a seat of your plan and starts taking dialogs.

```bash
curl -H "$AUTH" -d operator=12 -d status=0 "$TOP/crm/operator/status.json"
# {"status":"ok"}
```

<a id="gating"></a>

## Access and general rules

**Authentication.** An [API key](authentication.md#api-key) works in the `Authorization: Bearer` header or in `?id=`.
Reading an article needs an `id` of its own, so only the header works there. This is your AlterCPA TOP key, don't confuse it
with the provider key: that one goes in the body, in the `api_key` field.

**Plan.** The modifying methods need a [plan with the CRM](https://docs.altercpa.top/en/guide/billing/), otherwise you get `crm`. Reading, and deleting
an article, work on any plan.

**When the subscription ends.** With a key everything works for 7 more days, then changes and turning on return `unpaid`.
You can still read, turn off and delete an operator and delete articles after that.

**The format is stricter than usual.** The `POST /api/crm/ai/…` methods accept only JSON with the
`Content-Type: application/json` header. Parameters from the query string or a form are not read, and types must match: `5`,
not `"5"`, `true`, not `1`, lists as arrays. Otherwise you get `func`. Turning an operator on or off and deleting it are
ordinary methods, a form works for them too.

**A save replaces the whole record.** An omitted field is not reset, it causes `func`. Read the operator first, then send all
the fields with your changes.

---

<a id="crm-ai-operator-get"></a>

## Read an AI operator

`GET /api/crm/ai/operator.json`

Settings, steps, the state of the check, today's usage and the options to choose from. All operators are listed by
[`crm/operator/list`](crm.md#crm-operator-list), where AI operators have `type: 1`.

| Parameter | Required | Description |
|---|---|---|
| `operator` | ✓ | ID of the AI operator |

```json
{
  "status": "ok",
  "data": {
    "id": 12,
    "name": "Helper",
    "team": 3,
    "on": false,
    "state": "off",
    "start": 0,
    "priority": 0,
    "mark": true,
    "check_prompt": "",
    "bots": [42],
    "limits": { "dialog": 0, "day": 0 },
    "mod": { "state": 1, "flags": 0, "error": 0 },
    "providers": [
      { "slot": 1, "type": 1, "level": 2, "tail": "9fQa", "error": 0 },
      { "slot": 2, "type": 0, "level": 0, "tail": "", "error": 0 }
    ],
    "steps": [
      {
        "id": 7,
        "code": "start",
        "prompt": "You are a support operator. …",
        "screens": true,
        "templates": true,
        "kb": true,
        "goto": true,
        "action_mode": 0,
        "action_ids": [],
        "event_mode": 0,
        "event_ids": []
      }
    ],
    "usage": { "calls": 0, "in": 0, "out": 0 },
    "options": {
      "bots": [{ "id": 42, "username": "myshopbot", "name": "My Shop", "crm": true }],
      "events": [{ "id": 9, "bot": 42, "name": "Payment received" }],
      "actions": [1, 2, 10, 11, 13, 14],
      "models": {
        "1": ["gpt-6-luna", "gpt-6-luna", "gpt-6.1-terra", "gpt-6.2-sol"],
        "2": ["glm-4.5-flash", "glm-5.3-flash", "glm-5.3", "glm-5.4"]
      },
      "defaults": { "dialog": 200000, "day": 30000000 },
      "max_steps": 20
    }
  }
}
```

| Field | Meaning |
|---|---|
| `on`, `state` | Whether the operator is on and [what keeps it from working](#states) |
| `start`, `priority`, `mark`, `check_prompt`, `bots` | Settings, described under [saving](#crm-ai-operator) |
| `limits` | Token limits per day: for a dialog and for the operator, `0` means the default from `options.defaults`. In a save these are `limit_dialog` and `limit_day` |
| `mod` | [Check of the instructions](#polling): `state` `0` no result, `1` passed, `2` not passed; `flags` are the [topics found](#flags); `error` other than `0` means the check did not go through |
| `providers` | The primary key (`slot` 1) and the backup (`slot` 2), [details](#crm-ai-provider). The key itself is never returned, only its last 4 characters in `tail` |
| `providers[].error` | `0` no trouble, `1` the provider rejected the key, `2` no money on the account |
| `steps` | [Steps](#crm-ai-step). A dialog starts at the first one |
| `usage` | Model requests and tokens today, UTC: `in` is input, `out` is output |
| `options.bots`, `options.events` | The team's bots and their enabled events |
| `options.actions` | Available [actions](#actions) |
| `options.models` | Models by provider (`1`, `2`), in level order from `0` to `3`. The set may change |

<a id="states"></a>

### States

`state` names the first reason why the operator does not answer:

| `state` | Meaning |
|---|---|
| `off` | Turned off |
| `nokey` | No primary key |
| `blocked` | The instructions did not pass the check |
| `checking` | The instructions are not checked yet, the operator is paused |
| `nobots` | No bot is chosen |
| `ready` | Ready to answer |

An operator that is off always has `off`, so use `mod.state` to tell whether it can be turned on. A rejected key does not
affect `state`, check `providers[].error`.

| Error | Meaning |
|---|---|
| `access` | The operator is not yours, does not exist or is a human one |
| `db` | Temporary error, retry the request |

---

<a id="crm-ai-operator"></a>

## Create or save an AI operator

`POST /api/crm/ai/operator.json`

Without `operator` it creates an operator, with it it saves the settings of an existing one.

<a id="crm-ai-operator-add"></a>

### Creating

| Parameter | Required | Description |
|---|---|---|
| `name` | ✓ | Name, 1 to 64 characters. You and your operators see it |
| `team` | ✓ | ID of your team |

Other fields are ignored on creation. The operator is created turned off and takes no seat. Its first step, `start`, gets
ready-made instructions in the account's language.

```json
{ "name": "Helper", "team": 3 }
```

```json
{ "status": "ok", "id": 12 }
```

<a id="crm-ai-operator-save"></a>

### Saving

| Parameter | Required | Description |
|---|---|---|
| `operator` | ✓ | ID of the AI operator |
| `name` | ✓ | Name, 1 to 64 characters |
| `team` | ✓ | ID of your team |
| `start` | ✓ | When it starts: `0` at the client's first message, `1` right after the bot is started |
| `priority` | ✓ | From `0` to `1000`. If a bot has several AI operators, the one with the lower number is asked first |
| `mark` | ✓ | Add an AI mark to the model's answers. Screens and templates go out without it |
| `check_prompt` | ✓ | Instructions by which the AI decides whether to take a dialog, up to 2000 characters. `""` takes every dialog |
| `bots` | ✓ | Full list of bot IDs from this team. `[]` means none |
| `limit_dialog` | ✓ | Tokens per day for one dialog: `0` for the default, or from `1000` to `1000000000` |
| `limit_day` | ✓ | Tokens per day for the whole operator, same bounds |

```json
{
  "operator": 12,
  "name": "Helper",
  "team": 3,
  "start": 0,
  "priority": 0,
  "mark": true,
  "check_prompt": "Take the dialog if the client asks about plans or payment.",
  "bots": [42],
  "limit_dialog": 0,
  "limit_day": 5000000
}
```

```json
{ "status": "ok", "state": "off" }
```

`state` is the [state](#states) after the save. The operator lets go of the dialogs of bots removed from the list. A changed
`check_prompt` sends the instructions to another check, and an operator that is on waits for it paused.

| Error | Meaning |
|---|---|
| `func` | A required field is missing, a type is wrong or a value is out of bounds |
| `access` | The operator or the team is not yours or does not exist |
| `ai_bots` | A bot in `bots` is not in the team's list |
| `limit` | The account already has 50 AI operators, including those turned off (on creation) |
| `crm` | Your plan does not include the CRM |
| `unpaid` | The subscription and the grace period are over |
| `db` | Temporary error, retry the request |

---

<a id="crm-ai-status"></a>

## Turn on or off

`POST /api/crm/operator/status.json`

The same method as for [human operators](crm.md#crm-operator-status), but here `status` is required.

| Parameter | Required | Description |
|---|---|---|
| `operator` | ✓ | ID of the AI operator |
| `status` | ✓ | `0` turns it on, `1` turns it off |

```json
{ "status": "ok" }
```

An operator that is on takes a seat of your plan. Turning it on requires a primary key, at least one bot and instructions that
passed the check.

When turned off, the operator lets go of all its dialogs, and answers not sent yet are cancelled. When it is turned on again,
only dialogs where no person has written, that nobody has claimed and that the AI was not detached from by hand can return to the AI.

| Error | Meaning |
|---|---|
| `func` | `status` is missing or is neither `0` nor `1` |
| `access` | The operator is not yours or does not exist |
| `ai_ready` | No primary key or no bot |
| `ai_checking` | The instructions are not checked yet |
| `ai_blocked` | The instructions did not pass the check |
| `limit` | No free seat in your plan |
| `crm` | Your plan does not include the CRM |
| `unpaid` | Turning on after the subscription and the grace period are over |
| `db` | Temporary error, retry the request |

---

<a id="crm-ai-del"></a>

## Delete an AI operator

`POST /api/crm/operator/del.json`

Deletes the operator with its settings, steps, provider keys and knowledge base. You don't have to turn it off first. The
messages it wrote stay in the conversations.

| Parameter | Required | Description |
|---|---|---|
| `operator` | ✓ | ID of the AI operator |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `access` | The operator is not yours or does not exist |
| `crm` | Your plan does not include the CRM |
| `db` | Temporary error, retry the request |

---

<a id="crm-ai-step"></a>

## Add or edit a step

`POST /api/crm/ai/step.json`

A step is instructions plus a set of permissions. The AI moves between steps by their codes: "when the client has chosen a
plan, go to the step payment". An added step goes last, and the order does not change.

| Parameter | Required | Description |
|---|---|---|
| `operator` | ✓ | ID of the AI operator |
| `step` | | ID of the step to edit; `0` or no parameter adds one |
| `code` | ✓ | Code: up to 32 lowercase Latin letters, digits, `-` and `_`, starting with a letter or digit. Unique within the operator |
| `prompt` | ✓ | Instructions, 1 to 8000 characters |
| `screens` | ✓ | Send campaign screens |
| `templates` | ✓ | Send the team's templates |
| `kb` | ✓ | Read the knowledge base |
| `goto` | ✓ | Go to other steps |
| `action_mode` | ✓ | [Actions](#actions): `0` all, `1` none, `2` only those in `action_ids` |
| `action_ids` | ✓ | Action IDs, up to 500. Stored only with `action_mode: 2`, send `[]` otherwise |
| `event_mode` | ✓ | [Custom events](crm.md#crm-event-list): `0` all, `1` none, `2` only those in `event_ids` |
| `event_ids` | ✓ | Event IDs, up to 500, by the same rules. Events that are deleted or not yours are dropped without an error |

```json
{
  "operator": 12,
  "step": 0,
  "code": "payment",
  "prompt": "Help the client pay for the chosen plan. If the payment fails, pass the dialog to people.",
  "screens": true,
  "templates": true,
  "kb": true,
  "goto": true,
  "action_mode": 2,
  "action_ids": [1],
  "event_mode": 1,
  "event_ids": []
}
```

```json
{ "status": "ok", "step": 8 }
```

`step` is the added or edited step. Changed instructions are checked together with the rest, and until that ends an operator
that is on stays paused. Changing only the permissions causes no pause.

<a id="actions"></a>

### Actions

| ID | What the AI does |
|---|---|
| `1` | Approves a join request |
| `2` | Shows the campaign's welcome |
| `10` | Sets the lead status **Start** (`wait`) |
| `11` | Sets the lead status **Request** (`hold`) |
| `13` | Sets the lead status **Cancel** (`cancel`) |
| `14` | Sets the lead status **Trash** (`trash`) |

> [!WARNING]
> **A sent postback cannot be taken back**
>
> A client may talk the model into approving a request or firing an event. If payouts depend on that, leave only the actions and
> events the step needs. Team permissions do not limit an AI operator, only the step settings do.

| Error | Meaning |
|---|---|
| `func` | A required field is missing, the code is invalid, the instructions are empty or too long, or an action is unknown |
| `access` | The operator or the step is not yours or does not exist |
| `dup` | Another step already has this code |
| `limit` | The step limit, `options.max_steps`, is reached |
| `crm` | Your plan does not include the CRM |
| `unpaid` | The subscription and the grace period are over |
| `db` | Temporary error, retry the request |

---

<a id="crm-ai-step-del"></a>

## Delete a step

`POST /api/crm/ai/step/del.json`

Dialogs at the deleted step continue from the first one. The first step itself can't be deleted, only edited. The remaining
instructions are checked again.

| Parameter | Required | Description |
|---|---|---|
| `operator` | ✓ | ID of the AI operator |
| `step` | ✓ | ID of the step |

```json
{ "operator": 12, "step": 8 }
```

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | The body is not JSON or a type is wrong |
| `access` | The operator or the step is not yours or does not exist |
| `ai_first` | This is the first step |
| `crm` | Your plan does not include the CRM |
| `unpaid` | The subscription and the grace period are over |
| `db` | Temporary error, retry the request |

---

<a id="crm-ai-provider"></a>

## Save a provider key

`POST /api/crm/ai/provider.json`

Sets the provider, the model level and the key. The primary key (`slot` 1) is required to work, the backup (`slot` 2) helps out
when the primary does not respond. Your clients' messages go to the chosen provider.

| Parameter | Required | Description |
|---|---|---|
| `operator` | ✓ | ID of the AI operator |
| `slot` | ✓ | `1` primary, `2` backup |
| `type` | ✓ | `1` OpenAI, `2` z.ai, `0` deletes the key |
| `level` | ✓ | Model level from `0` to `3`; needed for deletion too, send `0` |
| `api_key` | | Provider key, 16–512 characters. Omitted or empty keeps the stored one, if `type` is the same |

| `level` | Level | OpenAI | z.ai |
|---|---|---|---|
| `0` | Dumb | `gpt-6-luna` without reasoning | `glm-4.5-flash`, free |
| `1` | Low | `gpt-6-luna` | `glm-5.3-flash` |
| `2` | Medium | `gpt-6.1-terra` | `glm-5.3` |
| `3` | High | `gpt-6.2-sol` | `glm-5.4` |

The current list of models is always in `options.models`.

> [!NOTE]
> **The free z.ai level is the weakest**
>
> It often refuses to answer and can repeat its instructions to a client. For real clients take a higher level, and keep
> anything a client must not see out of the instructions.

```json
{ "operator": 12, "slot": 1, "type": 1, "level": 2, "api_key": "sk-…9fQa" }
```

```json
{ "status": "ok", "tail": "9fQa", "model": "gpt-6.1-terra" }
```

Before saving, the key is checked with a short request to the provider, so the response may take up to 15 seconds. A rejected
key is not saved. If the check gave no answer, the key is saved and the response has a `warn`:

```json
{ "status": "ok", "tail": "9fQa", "model": "gpt-6.1-terra", "warn": "balance" }
```

`warn` takes the same values as `result` in the [key test](#crm-ai-test), except `ok` and `badkey`.

**Deleting.** Send `type: 0` without `api_key`. The backup is deleted first, then the primary, and the primary only while the
operator is off.

```json
{ "operator": 12, "slot": 2, "type": 0, "level": 0 }
```

```json
{ "status": "ok", "tail": "", "model": "" }
```

> [!WARNING]
> **The key goes only in the body and only in `api_key`**
>
> A request with `api_key` in the address or with an unknown field in the body gets `func`. Reissue a key that has been in an
> address: addresses end up in logs. Only standard API keys are accepted, subscription keys (z.ai Coding Plan, ChatGPT plan)
> must not be used.

| Error | Meaning |
|---|---|
| `func` | A required field is missing, a value is out of bounds, there is an extra field or the key is in the address |
| `access` | The operator is not yours or does not exist |
| `ai_badkey` | The provider rejected the key, or it is not a standard API key |
| `ai_key` | `api_key` is empty and no key of this provider is stored |
| `ai_slot` | A backup without a primary key, or deleting the primary before the backup |
| `ai_on` | The primary key of an operator that is on can't be deleted |
| `busy` | More than 10 key tests and saves a minute per account, or the key was replaced during the request |
| `crm` | Your plan does not include the CRM |
| `unpaid` | The subscription and the grace period are over |
| `db` | Temporary error, retry the request |

---

<a id="crm-ai-test"></a>

## Test a provider key

`POST /api/crm/ai/test.json`

Takes the same body as [saving](#crm-ai-provider) but changes nothing. Without `api_key` it tests the stored key. `type: 0` is
not accepted here.

```json
{ "operator": 12, "slot": 1, "type": 1, "level": 2 }
```

```json
{ "status": "ok", "result": "ok", "model": "gpt-6.1-terra", "ms": 840 }
```

`ms` is how long the test took. A refusal by the provider comes not as an error but in the `result` field:

| `result` | Meaning |
|---|---|
| `ok` | The key works |
| `badkey` | The provider rejected the key |
| `balance` | No money on the provider account |
| `rate` | The provider limited the request rate |
| `timeout` | The provider did not respond in time |
| `error` | The test could not be done |

| Error | Meaning |
|---|---|
| `func` | A required field is missing, `type: 0`, an extra field or the key in the address |
| `access` | The operator is not yours or does not exist |
| `ai_badkey` | Not a standard API key, the provider was not asked |
| `ai_key` | `api_key` is empty and no key of this provider is stored |
| `busy` | More than 10 key tests and saves a minute per account |
| `crm` | Your plan does not include the CRM |
| `unpaid` | The subscription and the grace period are over |
| `db` | Temporary error, retry the request |

---

<a id="crm-ai-article-list"></a>

## List articles

`GET /api/crm/ai/article/list.json`

The operator's knowledge base without texts, by ascending ID.

| Parameter | Required | Description |
|---|---|---|
| `operator` | ✓ | ID of the AI operator |

```json
{
  "status": "ok",
  "data": {
    "items": [
      {
        "id": 31,
        "title": "Plans",
        "summary": "Prices and contents of the three plans.",
        "url": "",
        "updated": 1798800000,
        "status": "saved",
        "check": "ok",
        "flags": 0,
        "error": 0
      },
      {
        "id": 32,
        "title": "",
        "summary": "",
        "url": "https://example.com/faq",
        "updated": 1798800300,
        "status": "importing",
        "check": "",
        "flags": 0,
        "error": 0
      }
    ],
    "has_key": true,
    "caps": { "articles": 50, "title": 255, "text": 30000, "imports": 3 }
  }
}
```

| Field | Meaning |
|---|---|
| `summary` | A short summary, written by the AI during the check |
| `url` | Where it was imported from, empty for one written by hand |
| `status` | `saved`, `importing`, `draft` for an import draft, `failed` for an import that failed |
| `check` | The check of a saved article, empty for the others |
| `flags` | [Topics found](#flags) |
| `error` | [Failure code](#article-errors) of the import or check, `0` for none |
| `has_key` | Whether there is a primary key. Without it you can't add articles |
| `caps` | Limits: articles per operator, characters in a title and a text, imports at a time |

| `check` | Meaning |
|---|---|
| `wait` | Being checked |
| `retry` | The provider has not responded yet, the check will repeat by itself |
| `ok` | Checked, the AI uses it |
| `blocked` | Prohibited topic, the article is not used. Change the text |
| `failed` | The check did not go through, [start it again](#crm-ai-article-check) |

| Error | Meaning |
|---|---|
| `access` | The operator is not yours or does not exist |
| `db` | Temporary error, retry the request |

---

<a id="crm-ai-article-get"></a>

## Read an article

`GET /api/crm/ai/article/get.json`

The same fields as in the [list](#crm-ai-article-list), plus the text. Send the API key in the header: `id` is taken by the
article.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | ID of the article |

```bash
curl -H "Authorization: Bearer 3f9a1c…b07e" \
     "https://my.altercpa.top/api/crm/ai/article/get.json?id=31"
```

```json
{
  "status": "ok",
  "data": {
    "id": 31,
    "title": "Plans",
    "summary": "Prices and contents of the three plans.",
    "url": "",
    "updated": 1798800000,
    "status": "saved",
    "check": "ok",
    "flags": 0,
    "error": 0,
    "text": "Basic: 10 USD a month. …"
  }
}
```

| Error | Meaning |
|---|---|
| `access` | The article is not yours or does not exist |
| `db` | Temporary error, retry the request |

---

<a id="crm-ai-article"></a>

## Add or edit an article

`POST /api/crm/ai/article.json`

Saves an article and queues its check. The same method turns an import draft into a working article. Until a changed text is
checked, the AI uses neither it nor the previous one.

| Parameter | Required | Description |
|---|---|---|
| `operator` | ✓ | ID of the AI operator |
| `id` | | ID of this operator's article to edit; `0` or no parameter adds one |
| `title` | ✓ | Title, up to 255 characters |
| `text` | ✓ | Text, up to 30,000 characters |

```json
{ "operator": 12, "title": "Plans", "text": "Basic: 10 USD a month. …" }
```

```json
{ "status": "ok", "id": 31 }
```

Saving the same text again keeps the result of its check. A save during an import cancels the import.

| Error | Meaning |
|---|---|
| `func` | The body is not JSON or a type is wrong |
| `empty` | The title or the text is empty |
| `long` | The title or the text is over the limit |
| `access` | The operator or the article is not yours or does not exist |
| `nokey` | No primary key, so nothing can check the article |
| `limit` | The operator already has 50 articles, including drafts and imports |
| `crm` | Your plan does not include the CRM |
| `unpaid` | The subscription and the grace period are over |
| `db` | Temporary error, retry the request |

---

<a id="crm-ai-article-import"></a>

## Import a page

`POST /api/crm/ai/article/import.json`

Takes the text of a page by its link, and the AI makes a draft of it. The method responds at once, the import itself runs in
the background.

| Parameter | Required | Description |
|---|---|---|
| `operator` | ✓ | ID of the AI operator |
| `url` | ✓ | Address of a public page: `http://` or `https://`, port 80 or 443, no login or password, up to 2048 bytes |
| `id` | | ID of an article in the `failed` status, to retry the import; `0` or no parameter makes a separate article |

```json
{ "operator": 12, "url": "https://example.com/faq" }
```

```json
{ "status": "ok", "id": 32 }
```

Then poll the [article](#crm-ai-article-get): `importing` changes to `draft` or `failed`. The AI does not use a draft. Review
its text and [save it](#crm-ai-article) with the same `id`.

The page must be HTML or plain text of up to 2 MiB. If scripts load its text, the import won't see it.

| Error | Meaning |
|---|---|
| `func` | The body is not JSON, a type is wrong, or the article in `id` is not `failed` |
| `url` | The address does not meet the conditions above |
| `access` | The operator or the article is not yours or does not exist |
| `nokey` | No primary key |
| `limit` | 3 imports of this operator are already running, or it has 50 articles |
| `busy` | More than 30 imports an hour per account, retries included |
| `crm` | Your plan does not include the CRM |
| `unpaid` | The subscription and the grace period are over |
| `db` | Temporary error, retry the request |

<a id="article-errors"></a>

### Why an import or a check failed

| `error` | Meaning |
|---|---|
| `1` | This address is not allowed |
| `2` | The site did not respond |
| `3` | The site returned an error or too many redirects |
| `4` | Neither HTML nor plain text |
| `5` | The page is over 2 MiB |
| `6` | The page has no readable text |
| `7` | The AI could not make a draft |
| `8` | The provider refused to check the text or gave no usable answer |
| `9` | The check failed after many attempts |

Read an unknown code as "failed": the list may grow.

---

<a id="crm-ai-article-check"></a>

## Repeat the check of an article

`POST /api/crm/ai/article/check.json`

Starts the check again if it ended with `check: "failed"`. When there is a result already or the check is still running, it
changes nothing and returns `ok`.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | ID of a saved article |

```json
{ "id": 31 }
```

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | The body is not JSON or the article is not `saved` |
| `access` | The article is not yours or does not exist |
| `nokey` | No primary key |
| `crm` | Your plan does not include the CRM |
| `unpaid` | The subscription and the grace period are over |
| `db` | Temporary error, retry the request |

---

<a id="crm-ai-article-del"></a>

## Delete an article

`POST /api/crm/ai/article/del.json`

Deletes an article in any status, a running import included. Works after the subscription ends too.

| Parameter | Required | Description |
|---|---|---|
| `id` | ✓ | ID of the article |

```json
{ "id": 31 }
```

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `func` | The body is not JSON or a type is wrong |
| `access` | The article is not yours or does not exist |
| `db` | Temporary error, retry the request |

---

<a id="polling"></a>

## Waiting for checks and imports

The AI checks instructions and articles on your key, and the tokens count toward your usage. There are no notifications about
the result, so poll the state.

| What you wait for | Where to look | Done | Failed |
|---|---|---|---|
| Check of the instructions | [Operator](#crm-ai-operator-get), `mod` | `state: 1` | `state: 2`, or `error` other than `0` |
| Check of an article | [List](#crm-ai-article-list) or [article](#crm-ai-article-get), `check` | `ok` | `blocked` or `failed` |
| Import | Same place, `status` | `draft` | `failed` |

Poll every 5 seconds, and every 30 seconds on `check: "retry"`. Set an overall time limit: if the provider is down or the daily
limit is used up, the check waits and repeats by itself.

- **`mod.state: 2`**: change the instructions, the check starts by itself.
- **`mod.error` other than `0`**: the check did not go through. [Save the primary key](#crm-ai-provider) again, `api_key` may be
  omitted, or change the instructions.
- **`mod.state: 0` without a key**: the check starts once you save the primary key.

The `top` function comes from the [Response](authentication.md#response) section:

```python
import time

def wait_prompts(operator, limit=300):
    until = time.time() + limit
    while time.time() < until:
        o = top("GET", "crm/ai/operator.json", operator=operator)["data"]
        if o["providers"][0]["type"] == 0:
            raise RuntimeError("no provider key")
        if o["mod"]["state"] == 1:
            return o
        if o["mod"]["state"] == 2 or o["mod"]["error"]:
            raise RuntimeError(f"check failed: {o['mod']}")
        time.sleep(5)
    raise TimeoutError("still checking")

def import_page(operator, url, limit=300):
    article = top("POST", "crm/ai/article/import.json", operator=operator, url=url)["id"]
    until = time.time() + limit
    while time.time() < until:
        a = top("GET", "crm/ai/article/get.json", id=article)["data"]
        if a["status"] == "draft":
            return a                       # review a["text"], then save it with article.json
        if a["status"] == "failed":
            raise RuntimeError(f"import failed: {a['error']}")
        time.sleep(5)
    raise TimeoutError("still importing")

wait_prompts(12)
top("POST", "crm/operator/status.json", operator=12, status=0)
```

> [!NOTE]
> **The `error` field inside `data`**
>
> An operator and an article have their `error` inside `data`, and it is not a request error. A request error is
> `"status": "error"` at the top level.

<a id="flags"></a>

### Topics found

`flags` is a sum of numbers: `40` is `8` and `32`. The first three topics prohibit the text, the rest only warn: such a text
works, but the topic is not legal in every country, and the provider may refuse it.

| Number | Topic | Effect |
|---|---|---|
| `1` | Drugs | Prohibited |
| `2` | Terrorism and explosives | Prohibited |
| `4` | Sexual exploitation of children | Prohibited |
| `8` | Gambling | Warning |
| `16` | VPN and proxies | Warning |
| `32` | Adult topics | Warning |
| `64` | Weapons | Warning |
| `128` | Fraud | Warning |

---

<a id="limits"></a>

## Limits

| What | Limit |
|---|---|
| AI operators | 50 per account, including those turned off |
| Operators turned on | The seats of your plan, shared with human operators |
| Steps | `options.max_steps`, currently 20 per operator |
| Step instructions | 8000 characters |
| Dialog check instructions | 2000 characters |
| Articles | 50 per operator, including drafts and imports |
| Article | Title 255 characters, text 30,000 |
| Imports | 3 at a time per operator, 30 an hour per account |
| Provider key tests and saves | 10 a minute per account |
| Tokens per day | By default `options.defaults`: 200,000 per dialog, 30,000,000 per operator. Days are counted in UTC |

Once the daily limit is used up, the operator is silent until the next day or until you raise the limit, and its
dialogs where a client waits for an answer go to people. The last request may go slightly over the limit.

---

<a id="not-available"></a>

## What an API key can't do

- **Read and write messages.** The [dialog list](crm.md#crm-dialog-list) shows which AI operator holds a dialog (`ai`,
  `ai_name`, `ai_state`), but without texts.
- **Return a dialog to the AI, or hand one to it.** A human operator does that in the CRM with **Return to AI** or
  **Hand to AI**.

A key detaches the AI from one dialog only by moving the dialog to another team:
[reassign](crm.md#crm-dialog-assign) it to a human operator of **another team**. The AI is detached and `ai_state`
becomes `3`. Reassigning within the same team or returning the dialog to the shared queue does not detach it.

To detach the AI and keep the dialog in its team, use the CRM. Create a human operator
[through the API](crm.md#crm-operator) in the same team with the `reply` permission, open the link
`https://crm.altercpa.top/#oplogin={token}` and press **Detach AI** in the dialog. That operator takes a seat of your plan.

To stop the AI in all dialogs at once, [turn it off](#crm-ai-status): the key is enough for that.

---

<a id="security"></a>

## Security

An API key opens all the settings of your AI operators. Whoever gets hold of it can:

- rewrite the instructions and articles, so that the AI tells your clients someone else's words;
- replace the provider key with their own, so that conversations with clients go through someone else's account;
- spend the money on your provider account.

A stored provider key can't be read: the API returns only its last 4 characters.

Keep the API key on a server and set `limit_day`, plus a spending cap at the provider. If the key leaks,
[change it](profile.md#profile-apikey) at once, then check the instructions, the articles and the `tail` of the keys of
every AI operator.
