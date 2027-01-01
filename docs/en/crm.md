# CRM: teams & operators

The account owner's methods for the CRM: turn it on for a bot, set up operator teams and give them
sign-in links, manage reply templates and custom events, view statistics and reassign dialogs. The
operators themselves work at crm.altercpa.top; you can't message subscribers through this API. For
how it all works in the web dashboard, see the [CRM section](https://docs.altercpa.top/en/crm/). Operators that answer by
themselves have [their own page](ai.md).

<a id="recipe"></a>

## Typical task: add an operator

Create a team that may view leads and reply. In all examples `3f9a1c…b07e` is your
API key:

```bash
curl -H "Authorization: Bearer 3f9a1c…b07e" \
     -d "name=Support" -d "leads_view=1" -d "reply=1" \
     "https://my.altercpa.top/api/crm/team.json"
# {"status":"ok","id":3}
```

Give the team a bot and turn the CRM on for it:

```bash
curl -H "Authorization: Bearer 3f9a1c…b07e" -d "team=3" -d "bots=42" \
     "https://my.altercpa.top/api/crm/team/bots.json"
curl -H "Authorization: Bearer 3f9a1c…b07e" -d "bot=42" -d "crm=1" \
     "https://my.altercpa.top/api/crm/bot.json"
```

Create an operator and save the `token` from the response, it won't be shown again:

```bash
curl -H "Authorization: Bearer 3f9a1c…b07e" \
     -d "name=Anna" -d "login=anna" -d "team=3" \
     "https://my.altercpa.top/api/crm/operator.json"
# {"status":"ok","id":11,"token":"9f3c…b2a1"}
```

Send the operator the link `https://crm.altercpa.top/#oplogin=9f3c…b2a1`: it signs them in to
their team.

<a id="gating"></a>

## Access, plan and general rules

**Authentication.** An [API key](authentication.md) works in `?id=` or in the
`Authorization: Bearer` header. The create and edit methods have an `id` parameter of their own: if
the key is in `?id=`, put the resource `id` in the request body.

**Plan.** The CRM is included in the [Pride, Cattery and Catlantis plans](https://docs.altercpa.top/en/guide/billing/). Without
it, all modifying methods, the statistics and the dialog list return the `crm` error. The other
lists are open on any plan, and you can always turn the CRM off for a bot.

**When the subscription ends.** The methods on this page check the plan but not the subscription
period, so the settings remain available after it ends. The CRM itself does not work then: operators
can't sign in, and new messages from subscribers don't reach the dialogs.

**Operator seats.** Every active operator takes a seat. A free seat is needed to create an operator
or enable a disabled one, otherwise you get `limit`.

**An edit replaces the whole record.** An omitted field is saved as empty, zero or `false`.
Read the record from the list first, then send all of its fields.

**Format.**

- Parameters are accepted in the query string, form-encoded or as JSON; JSON values take priority.
- A flag is on with `1`, `true`, `yes` or `on`; any other value turns it off.
- The `bots` and `sets` lists are a JSON array or comma-separated IDs, up to 500 (the rest are
  dropped). A repeated ID counts once.
- Names, logins and descriptions hold up to 255 characters, the rest is cut off without an error.
- Time is in Unix seconds, `0` means "not set".

**Errors.** Besides the codes in the method tables, any of them can return `key` and `ban`, and `func`
for JSON with a syntax error: they are described in [system errors](authentication.md#errors).

---

<a id="crm-bot-list"></a>

## Bots with CRM

`GET /api/crm/bot/list.json`

Your bots and the CRM state of each, newest first. Deleted bots are not listed. Works on any plan.

No parameters.

```json
{
  "status": "ok",
  "data": [
    { "id": 42, "username": "myshopbot", "name": "My Shop", "crm": true },
    { "id": 37, "username": "leadsbot", "name": "Leads", "crm": false }
  ]
}
```

`crm` is the position of the switch. After the subscription ends it stays `true`, although the CRM
does not work.

| Error | Meaning |
|---|---|
| `db` | Temporary error, retry the request |

---

<a id="crm-bot"></a>

## Turn the CRM on/off for a bot

`POST /api/crm/bot.json`

Turns the CRM on or off for one bot; the change takes effect immediately. With the CRM on,
subscribers' private messages go to the operators; with it off, the bot answers them with the welcome
message again. Dialogs and history are kept when you turn it off.

Turning it on requires a plan with the CRM, turning it off works on any plan. On plans without the
CRM the web dashboard doesn't show this section, so this method is the only way to turn it off there.

| Parameter | Required | Description |
|---|---|---|
| `bot` | ✓ | ID of your bot, not deleted |
| `crm` | ✓ | `1` to turn on, `0` to turn off. An unrecognised value also turns it off |

```json
{ "status": "ok", "bot": 42, "crm": true }
```

| Error | Meaning |
|---|---|
| `func` | `bot` or `crm` is missing |
| `access` | The bot is not yours or is deleted |
| `crm` | Turning on with a plan without the CRM |
| `db` | Temporary error, retry the request |

---

<a id="crm-team-list"></a>

## List teams

`GET /api/crm/team/list.json`

Your teams, their permissions and bots, by ascending ID. Works on any plan.

| Permission | What it lets the team's operators do |
|---|---|
| `leads_view` | See the subscriber's leads |
| `leads_edit` | Change a lead's status by hand. Setting or removing **Approve** (`approve`) is not possible |
| `confirm` | Approve a join request |
| `events` | Fire custom events |
| `reply` | Reply to subscribers and claim dialogs |

`sticky` is not a permission but a mode: a dialog stays with its first operator until a team-lead or
the owner reassigns it. `bots` holds the IDs of the bots whose dialogs the team sees.

No parameters.

```json
{
  "status": "ok",
  "data": [
    {
      "id": 3,
      "name": "Support",
      "leads_view": true,
      "leads_edit": true,
      "confirm": true,
      "events": false,
      "reply": true,
      "sticky": false,
      "bots": [42, 37],
      "created": 1718900000
    }
  ]
}
```

| Error | Meaning |
|---|---|
| `db` | Temporary error, retry the request |

---

<a id="crm-team"></a>

## Create or edit a team

`POST /api/crm/team.json`

Creates a team or changes its name and permissions. New permissions apply to the operators
immediately. An edit replaces everything: an omitted flag becomes `false` and an omitted name becomes
empty. Bots and template sets don't change; use [team/bots](#crm-team-bots) and
[team/sets](#crm-team-sets) for them.

If you take `reply` away, the dialogs held by the team's operators return to the shared queue.

| Parameter | Required | Description |
|---|---|---|
| `id` | | ID of your team to edit; `0` or no parameter creates a new one |
| `name` | | Team name |
| `leads_view` | | See leads, `false` by default |
| `leads_edit` | | Change a lead's status, `false` by default |
| `confirm` | | Approve join requests, `false` by default |
| `events` | | Fire custom events, `false` by default |
| `reply` | | Reply and claim dialogs, `false` by default |
| `sticky` | | Keep a dialog with its first operator, `false` by default |

```json
{ "status": "ok", "id": 3 }
```

`id` is the created or edited record.

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `access` | The team is not yours or does not exist |
| `db` | Temporary error, retry the request |

---

<a id="crm-team-del"></a>

## Delete a team

`POST /api/crm/team/del.json`

Deletes a team. Template sets and bots remain, only their link to the team disappears. While the team
still has operators, disabled ones included, you get `inuse`: move them to another team or delete
them first.

| Parameter | Required | Description |
|---|---|---|
| `team` | ✓ | ID of your team |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `access` | The team is not yours |
| `inuse` | The team still has operators |
| `db` | Temporary error, retry the request |

---

<a id="crm-team-bots"></a>

## Replace a team's bots

`POST /api/crm/team/bots.json`

Sets the full list of bots whose dialogs the team works with. The previous list is replaced, and an
empty or omitted `bots` leaves the team without bots. Bots that are deleted or not yours are dropped
without an error, so check `bots` in the response: that is what was saved.

If a bot is removed, its dialogs claimed by the team's operators return to the shared queue.

| Parameter | Required | Description |
|---|---|---|
| `team` | ✓ | ID of your team |
| `bots` | | Bot IDs: a JSON array or comma-separated |

```json
{ "status": "ok", "bots": [42, 37] }
```

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `access` | The team is not yours |
| `db` | Temporary error, retry the request |

---

<a id="crm-team-sets"></a>

## Replace a team's sets

`POST /api/crm/team/sets.json`

Sets the full list of [template sets](#crm-set) available to the team. An empty or omitted `sets`
closes all sets to it. Sets that aren't yours are dropped without an error; the response contains what
was saved.

| Parameter | Required | Description |
|---|---|---|
| `team` | ✓ | ID of your team |
| `sets` | | Set IDs: a JSON array or comma-separated |

```json
{ "status": "ok", "sets": [5, 8] }
```

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `access` | The team is not yours |
| `db` | Temporary error, retry the request |

---

<a id="crm-operator-list"></a>

## List operators

`GET /api/crm/operator/list.json`

All operators of the account and the seats taken. Works on any plan. The response has no sign-in
token: it is shown once, on creation or [reset](#crm-operator-reset).

| Field | Meaning |
|---|---|
| `type` | `0` human operator, `1` [AI operator](ai.md) |
| `team` | Team ID, `0` means no team |
| `status` | `0` active, `1` disabled |
| `lead` | Team-lead: reassigns their team's dialogs and sees its statistics |
| `manage` | Team-admin: a team-lead who also manages the operators of their team |
| `seen` | When the operator was last online |
| `ai` of an operator | AI operators only: `state` is the [state](ai.md#states), `error` is key trouble, `flags` are the [topics found](ai.md#flags) |
| `ai` of the response | Whether AI operators are available to the account |
| `seats.used` | How many operators are active |
| `seats.cap` | How many seats the plan gives. After a move to a smaller plan `used` may be higher |

No parameters.

```json
{
  "status": "ok",
  "operators": [
    {
      "id": 11,
      "type": 0,
      "name": "Anna",
      "login": "anna",
      "team": 3,
      "status": 0,
      "lead": true,
      "manage": false,
      "seen": 1718950000,
      "created": 1718900000
    }
  ],
  "seats": { "used": 1, "cap": 15 },
  "ai": true
}
```

| Error | Meaning |
|---|---|
| `db` | Temporary error, retry the request |

---

<a id="crm-operator"></a>

## Create or edit an operator

`POST /api/crm/operator.json`

Creates an operator or changes their name, login, team and role. An edit replaces all of these
fields: if you don't send `team`, the operator is left without a team. For an AI operator this method
and the [access reset](#crm-operator-reset) return `access`: it is set up [separately](ai.md#crm-ai-operator).

**On creation** the response contains a `token` of 64 characters. It is shown only now, and the
sign-in link is built from it: `https://crm.altercpa.top/#oplogin={token}`. The link is reusable and
works until you reset it, or disable or delete the operator. A session lasts 30 days after sign-in.

If the new team doesn't work with a dialog's bot or can't reply, that dialog of the operator returns
to the shared queue.

| Parameter | Required | Description |
|---|---|---|
| `id` | | ID of your operator to edit; `0` or no parameter creates a new one |
| `name` | | Display name |
| `login` | | A label for you: nickname, email. Not used for signing in |
| `team` | | ID of your team. `0` or no parameter means no team, and such an operator can't sign in |
| `lead` | | Team-lead role, `false` by default |
| `manage` | | Team-admin role, `false` by default. Also turns on `lead` |

Creation:

```json
{ "status": "ok", "id": 11, "token": "9f3c…64-character-secret…b2a1" }
```

Edit:

```json
{ "status": "ok", "id": 11 }
```

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `access` | The team or operator is not yours or does not exist |
| `limit` | No free seat (on creation) |
| `db` | Temporary error, retry the request |

---

<a id="crm-operator-status"></a>

## Enable/disable an operator

`POST /api/crm/operator/status.json`

Disables or enables an operator. When disabled, they lose access immediately, their dialogs return to
the shared queue and the seat is freed. Enabling takes a seat again; the previous sign-in link keeps
working.

| Parameter | Required | Description |
|---|---|---|
| `operator` | ✓ | ID of your operator |
| `status` | ✓ | `1` disables. Any other value, or omitting the parameter, enables |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `access` | The operator is not yours |
| `limit` | No free seat (on enabling) |
| `db` | Temporary error, retry the request |

---

<a id="crm-operator-reset"></a>

## Reset operator access

`POST /api/crm/operator/reset.json`

Issues a new sign-in `token`. The previous link stops working and all of the operator's sessions end.
Use it if the link leaked or got lost. The token is shown once; claimed dialogs stay with the
operator, and a disabled operator does not become enabled.

| Parameter | Required | Description |
|---|---|---|
| `operator` | ✓ | ID of your operator |

```json
{ "status": "ok", "token": "1a7e…new-64-character-secret…c4d9" }
```

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `access` | The operator is not yours |
| `db` | Temporary error, retry the request |

---

<a id="crm-operator-del"></a>

## Delete an operator

`POST /api/crm/operator/del.json`

Deletes an operator: their dialogs return to the shared queue, their sessions end and the seat is
freed.

| Parameter | Required | Description |
|---|---|---|
| `operator` | ✓ | ID of your operator |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `access` | The operator is not yours |
| `db` | Temporary error, retry the request |

---

<a id="crm-template-list"></a>

## List templates and sets

`GET /api/crm/template/list.json`

The sets (`sets`) and, as a separate list, all templates (`templates`). Works on any plan.
They are linked by the template's `set` field; a set's `teams` are the teams it is available to.
Templates are ordered by set, `sort` and ID.

- `media_type`: `0` none, `1` photo, `2` video, `3` document.
- `status`: `0` active, `4` under review. Operators don't see a template under review until you
  fix its text.

No parameters.

```json
{
  "status": "ok",
  "sets": [
    { "id": 5, "name": "Greetings", "teams": [3], "created": 1718900000 }
  ],
  "templates": [
    {
      "id": 21,
      "set": 5,
      "name": "Hello",
      "text": "Hello! How can I help?",
      "media": "",
      "media_type": 0,
      "sort": 0,
      "status": 0
    }
  ]
}
```

| Error | Meaning |
|---|---|
| `db` | Temporary error, retry the request |

---

<a id="crm-template"></a>

## Create or edit a template

`POST /api/crm/template.json`

Creates or edits a reply template. Operators see it only if it is in a set and that set is
[available to their team](#crm-team-sets). An edit replaces all fields, so send the whole template,
including `media` and `media_type`.

The text supports `{click}`, `{campaign}`, `{lead}`, `{user}`, `{subscriber}` and
`{username}`; `{status}`, `{chat}` and `{time}` come out empty.

The name and text go through a content check. The response is `ok` either way, but the template may
get `status: 4`; to return it to the operators, fix the text with this same method.

| Parameter | Required | Description |
|---|---|---|
| `id` | | ID of your template to edit; `0` or no parameter creates a new one |
| `set` | | ID of your set. `0` or no parameter means no set, not visible to operators |
| `name` | | Name in the template list |
| `text` | | Reply text. Telegram accepts up to 4096 characters, up to 1024 under a photo or video |
| `media` | | Path from [`media/upload`](campaigns.md#media-upload); empty means no media |
| `media_type` | | Type from the same response: `1` photo, `2` video. Required together with `media` |
| `sort` | | Order within the set, lower comes first; `0` by default |

```json
{ "status": "ok", "id": 21 }
```

`id` is the created or edited record.

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `access` | The set or template is not yours or does not exist |
| `media` | The path is wrong or not yours, `media_type` is not `1`–`3` while `media` is set, or the file no longer exists: upload it again |
| `func` | The file could not be saved: retry the request |
| `db` | Temporary error, retry the request |

---

<a id="crm-template-del"></a>

## Delete a template

`POST /api/crm/template/del.json`

Deletes a template. If you have no such template, the response is still `ok`.

| Parameter | Required | Description |
|---|---|---|
| `template` | ✓ | ID of your template |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `db` | Temporary error, retry the request |

---

<a id="crm-set"></a>

## Create or rename a set

`POST /api/crm/set.json`

Creates a template set or renames it. A new set is not available to anyone: open it to a team with
[team/sets](#crm-team-sets).

| Parameter | Required | Description |
|---|---|---|
| `id` | | ID of your set to rename; `0` or no parameter creates a new one |
| `name` | | Set name |

```json
{ "status": "ok", "id": 5 }
```

`id` is the created or renamed set.

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `access` | The set is not yours or does not exist |
| `db` | Temporary error, retry the request |

---

<a id="crm-set-del"></a>

## Delete a set

`POST /api/crm/set/del.json`

Deletes a set but not its templates: they are left without a set (`set: 0`), and operators no longer
see them until you put them in another one.

| Parameter | Required | Description |
|---|---|---|
| `set` | ✓ | ID of your set |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `access` | The set is not yours |
| `db` | Temporary error, retry the request |

---

<a id="crm-event-list"></a>

## List custom events

`GET /api/crm/event/list.json`

The custom events of one bot: postbacks an operator sends by hand, for example
"Payment received". Ordered by `sort` and ID. Works on any plan.

`status`: `0` enabled, `1` disabled and not visible to operators.

| Parameter | Required | Description |
|---|---|---|
| `bot` | ✓ | ID of your bot |

```json
{
  "status": "ok",
  "data": [
    {
      "id": 7,
      "bot": 42,
      "name": "Payment received",
      "desc": "A manager confirmed the payment",
      "url": "https://track.example.com/postback?click={click}&goal=paid",
      "sort": 0,
      "status": 0,
      "created": 1718900000
    }
  ]
}
```

| Error | Meaning |
|---|---|
| `func` | `bot` is missing |
| `access` | The bot is not yours |
| `db` | Temporary error, retry the request |

---

<a id="crm-event"></a>

## Create or edit an event

`POST /api/crm/event.json`

Creates or edits a custom event. Operators with the `events` permission see it in this bot's dialogs.
An event is sent once per lead.

`url` is filled with `{click}`, `{campaign}`, `{lead}`, `{user}`, `{subscriber}` and
`{username}`; `{status}`, `{chat}` and `{time}` come out empty. If the address is longer than 2048
characters after substitution, it is not sent and appears in the
[postback log](leads-stats.md#postback-list) as an error.

An edit replaces all fields except `bot`. Send a disabled event with `status=1`, otherwise the edit
enables it again.

| Parameter | Required | Description |
|---|---|---|
| `id` | | ID of your event to edit; `0` or no parameter creates a new one |
| `bot` | on creation | ID of your bot. Ignored on edit: the event stays with its bot |
| `name` | | The name the operator sees |
| `desc` | | A note for the operator |
| `url` | ✓ | Postback address: `http://` or `https://`, up to 2048 characters |
| `sort` | | Order in the list, lower comes first; `0` by default |
| `status` | | `1` disables; `0` or no parameter enables |
| `disabled` | | The same as a flag: a true value disables the event |

```json
{ "status": "ok", "id": 7 }
```

`id` is the created or edited record.

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `func` | `url` is empty, longer than 2048 characters or does not start with `http://` or `https://` |
| `access` | The bot (on creation) or event is not yours or does not exist; on creation, also a disconnected bot |
| `db` | Temporary error, retry the request |

---

<a id="crm-event-del"></a>

## Delete an event

`POST /api/crm/event/del.json`

Deletes an event. Postbacks already sent stay in the log. If you have no such event, the response is
still `ok`.

| Parameter | Required | Description |
|---|---|---|
| `event` | ✓ | ID of your event |

```json
{ "status": "ok" }
```

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `db` | Temporary error, retry the request |

---

<a id="crm-stats"></a>

## CRM statistics

`GET /api/crm/stats.json`

Message volume, the queue and operator workload across the whole account. The period affects `volume`
and `operators`, while `queue` and `presence` show the state at the moment of the request.

| Parameter | Required | Description |
|---|---|---|
| `from` | | Start of the period, Unix seconds; 7 days ago by default |
| `to` | | End of the period, Unix seconds; now by default |

```json
{
  "status": "ok",
  "from": 1718300000,
  "to": 1718900000,
  "volume": { "dialogs": 120, "messages_in": 540, "messages_out": 610 },
  "queue": { "open": 8, "unclaimed": 3, "pending": 5, "oldest_unanswered": 1718890000 },
  "presence": { "online": 2 },
  "operators": [
    {
      "id": 11,
      "name": "Anna",
      "messages_sent": 210,
      "dialogs_handled": 64,
      "confirms": 18,
      "leads_edited": 12,
      "events_fired": 9
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `volume.dialogs` | Dialogs started in the period |
| `volume.messages_in`, `volume.messages_out` | Messages from subscribers and from operators, without system notes. Undelivered replies count too |
| `queue.open` | Open dialogs |
| `queue.unclaimed` | Of those, claimed by nobody |
| `queue.pending` | Of those, awaiting a reply, claimed or not. This is the number to watch |
| `queue.oldest_unanswered` | Time of the subscriber's last message in the dialog that has waited longest; `0` if there are none |
| `presence.online` | Active operators who were online in the last 5 minutes |
| `operators[].messages_sent` | Replies sent |
| `operators[].dialogs_handled` | Dialogs in which the operator replied at least once |
| `operators[].confirms` | Join requests approved |
| `operators[].leads_edited` | Manual lead status changes |
| `operators[].events_fired` | Custom events sent |

`operators` includes disabled operators but not deleted ones.

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `db` | Temporary error, retry the request |

---

<a id="crm-dialog-list"></a>

## Dialog oversight

`GET /api/crm/dialog/list.json`

The account's open dialogs, 50 per page, those with the most recent messages first. The response does
not contain message texts.

| Parameter | Required | Description |
|---|---|---|
| `filter` | | `pending`: awaiting a reply, `unclaimed`: claimed by nobody, `assigned`: claimed by an operator. Without the parameter or with another value, all open ones |
| `bot` | | Bot ID: only its dialogs |
| `before` | | `last_id` of the last row of the previous page |
| `before_id` | | `id` of the same row. Send it together with `before` |

```json
{
  "status": "ok",
  "dialogs": [
    {
      "id": 301,
      "bot": 42,
      "subscriber": 123456789,
      "lead": 5001,
      "name": "Ivan",
      "username": "ivan",
      "operator": 11,
      "operator_name": "Anna",
      "ai": 0,
      "ai_name": "",
      "ai_state": 0,
      "unread": 2,
      "pending": 1,
      "last_id": 9870,
      "last_in": 1718895000,
      "last_out": 1718890000,
      "created": 1718800000
    }
  ],
  "more": false
}
```

| Field | Meaning |
|---|---|
| `subscriber` | The subscriber's Telegram ID |
| `lead` | Lead ID, `0` if the dialog is not linked to a lead |
| `operator`, `operator_name` | Who claimed the dialog; `0` and an empty string mean nobody |
| `ai`, `ai_name` | The dialog's AI operator; `0` and an empty string mean none |
| `ai_state` | `0` no AI, `1` the AI holds the dialog, `2` the AI passed it to people, `3` the AI is detached from it |
| `unread` | Unread messages from the subscriber |
| `pending` | `1` if the dialog is awaiting a reply |
| `last_id` | ID of the last message, `0` if there are no messages yet |
| `last_in`, `last_out` | Time of the subscriber's last message and of the last operator reply |
| `created` | When the dialog started |

The `pending` and `unclaimed` filters leave out dialogs held by the AI alone.

While `more` is `true`, request the next page. Both parameters are needed because dialogs without
messages share the same `last_id`, `0`, and with `before` alone some of them would be lost:

```bash
curl -H "Authorization: Bearer 3f9a1c…b07e" \
     "https://my.altercpa.top/api/crm/dialog/list.json?filter=pending&before=9870&before_id=301"
```

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `db` | Temporary error, retry the request |

---

<a id="crm-dialog-assign"></a>

## Reassign a dialog

`POST /api/crm/dialog/assign.json`

Hands a dialog to an operator or returns it to the shared queue, even if it is pinned to someone else.
Operators see the change immediately, and a system note appears in the conversation.

The operator must be human and active, and their team must work with this dialog's bot and have the `reply`
permission.

| Parameter | Required | Description |
|---|---|---|
| `dialog` | ✓ | ID of your dialog |
| `operator` | | ID of your operator; `0` or no parameter returns it to the shared queue |

```json
{ "status": "ok", "operator": 11 }
```

| Error | Meaning |
|---|---|
| `crm` | Your plan does not include the CRM |
| `access` | The dialog is not yours or does not exist, or the operator doesn't meet the conditions above |
| `db` | Temporary error, retry the request |
