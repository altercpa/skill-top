# User API

The AlterCPA TOP API lets your scripts manage bots, campaigns and broadcasts, and read leads and statistics.
The web dashboard runs on the same API, so your key sees the same data and settings you do. The API is included in
every plan and needs no separate activation.

**Base URL:** `https://my.altercpa.top/api`

<a id="quick-start"></a>

## Quick start

Copy the key from your [Profile](https://docs.altercpa.top/en/guide/profile/#api-key). It consists of the account ID and the key itself:
`42-3f9a1c…b07e`. The `Authorization` header takes only the part after the hyphen.

```bash
TOP="https://my.altercpa.top/api"
AUTH="Authorization: Bearer 3f9a1c…b07e"
```

**1. Check the key.** The response contains your account, plan and subscription end date.

```bash
curl -H "$AUTH" "$TOP/profile/info.json"
```

```json
{ "status": "ok", "id": 42, "name": "John Doe", "active": true, … }
```

**2. Get the list of campaigns** and take the `id` of the one you need.

```bash
curl -H "$AUTH" "$TOP/camp/list.json"
```

```json
{ "status": "ok", "data": [ { "id": 5, "name": "Channel, July", … } ] }
```

**3. Export its approved leads to CSV.** `status=2` keeps only leads in the **Approve** status (`approve`).

```bash
curl -H "$AUTH" -o leads.csv "$TOP/leads/export.csv?campaign=5&status=2"
```

Judge success by the `status` field in the response body, not by the HTTP code: errors also come with code 200. The key
can also be passed as the parameter `?id=42-3f9a1c…b07e`, but that name clashes with the `id` of a bot or campaign.
[Authentication & conventions](authentication.md#api-key) explains when to use which method.

<a id="sections"></a>

## Sections

| Section | What you can do |
|---|---|
| [Authentication & conventions](authentication.md) | Pass the key, parse the response, handle common errors |
| [Profile & tracker](profile.md) | Read the plan and its limits, change the key, set global postbacks, notifications and language, connect AlterCPA Lite |
| [Bots](bots.md) | Connect and disconnect a bot, find its chats, choose the default campaign, change the description and avatar |
| [Campaigns, screens & media](campaigns.md) | Create a campaign and get its deep link, pause it, build screens, upload media, turn on audience protection |
| [Broadcasts](broadcasts.md) | Configure triggered messages, create and start a manual broadcast |
| [CRM: teams & operators](crm.md) | Manage teams, operators, templates and events, view CRM statistics |
| [AI operators](ai.md) | Create an AI operator, set its steps and provider key, fill the knowledge base, turn it on and off |
| [Leads, journal & stats](leads-stats.md) | Get leads, the join and leave journal, reports and the postback log, export CSV |
| [Transfer](transfer.md) | Transfer a bot or campaign to another account, move a campaign to another bot of yours |
| [Tariffs & billing](billing.md) | Compare plans, create, check and cancel a payment, get the payment history |
