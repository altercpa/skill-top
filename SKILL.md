---
name: altercpa-top-api
description: "AlterCPA TOP is a Telegram join-tracking service (bots, campaigns, postbacks to trackers). Use this skill for the TOP user API (my.altercpa.top/api) - bots, campaigns, welcome screens and media, campaign checks, broadcasts, CRM teams and operators, leads export, stats, transfer, billing, API key, global postbacks, postback log and test."
---

# AlterCPA TOP API

TOP links Telegram bots to your channels and groups. A *campaign* is a bot plus a chat: it greets whoever opens its
deep link, tracks each lead (`0` wait, `1` hold, `2` approve, `3` cancel, `4` trash) and fires postbacks to a tracker.

## Basics

- Base URL `https://my.altercpa.top/api`. GET reads, POST writes, except `GET pay/check` (confirms a payment) and the
  first `GET transfer/token` (creates the token). Append `.json` to calls below, except `.csv` ones and
  `pay/{resume,cancel,check}`. See `references/authentication.md`.
- Auth: `?id={user_id}-{user_api}` (query string, also for POST) or `Authorization: Bearer {user_api}`.
  GET calls that take an `id` parameter need the Bearer header; POST calls may send the resource `id` in the body.
- Always HTTP 200 + JSON; check `status`. Success is flat `{"status":"ok",...}` or has `"data":[...]`; error is
  `{"status":"error","error":"<code>"}`. Times are Unix seconds, `0` = unset.
- Any call may fail with `key access ban func db unpaid limit`. `unpaid` = no active subscription (a free-plan period counts) once the grace period (7 days by
  default) is over (not needed by profile, billing, CRM, transfer token/resolve).
- Some writes need tariff features (errors `broadcasts`, `screens` incl. anti-spam guard and cleanup, `crm`); switching off is always allowed.

## Endpoints

Per call: `references/<page>.md`. `{a,b}` expands to calls; purposes follow the same order, split by `/`.

| Call | Purpose |
|---|---|
| **profile.md** |
| GET profile/info | Account card |
| POST profile/postbacks | Global postback templates, one per status |
| POST profile/{apikey,notify,lang} | Rotate API key / notifications `tariff`,`leads` / language `en` or `ru` |
| GET,POST profile/tracker | Status / connect AlterCPA Lite (`domain`,`key`) or disconnect (`domain=""`) |
| **bots.md** |
| GET bots/{list,chats,campaigns} | Bots / free admin chats / bot's campaigns (`id`) |
| POST bots/{add,default,del,photo} | Connect by BotFather `token` / pin default campaign (`id`,`campaign`) / disconnect / avatar (multipart `file`) |
| GET,POST bots/profile | Read / save `name`,`description`,`short_description` |
| **campaigns.md** |
| GET camp/{list,get,link,flowstats,clean} | All / one / deep link / tracker stats / cleanup progress |
| GET camp/checks | Warnings about active and paused campaigns that look broken (bot, chat, welcome, postback) |
| POST camp/{add,edit,del,pause,mode,cas,flow,flowsync,clean} | Create (`bot`,`chat`) / edit / soft-delete / pause (`pause=1`) or resume / welcome mode `0` classic `1` screens / anti-spam guard / create flow / restore it / start cleanup |
| GET,POST camp/broadcast | Triggered blocks / save one (also in broadcasts.md) |
| POST camp/btest | Preview a block to yourself |
| GET screen/list | Screens with buttons (`camp`) |
| POST screen/{add,edit,copy,del,reorder,test} | Add / edit / duplicate / delete / order / preview |
| POST button/{add,edit,del,reorder} | Add / replace / delete / order |
| POST media/upload | Photo/video, returns `media`,`media_type` |
| **broadcasts.md** |
| GET broadcast/{list,quota,get} | Manual broadcasts / daily quota / one |
| POST broadcast/{add,edit,start} | Draft / body, filters, scope / queue audience |
| POST broadcast/{pause,resume,reset,cancel,del,test} | Pause / resume / back to draft / stop / delete / preview |
| **crm.md** |
| GET crm/{bot,team,operator,template,event}/list | Bots / teams / operators+seats / sets+templates / events (`bot`) |
| POST crm/{bot,team,operator,template,set,event} | CRM per bot (`bot`,`crm`) / team / operator (`token` shown once) / template / set / event; `id=0` creates |
| POST crm/{team,operator,template,set,event}/del | Delete (a team must have no operators) |
| POST crm/{team/bots,team/sets,operator/status,operator/reset} | Replace bot allowlist / shared template sets / enable `0` or disable `1` operator / new sign-in token |
| GET crm/{stats,dialog/list} | Stats / open dialogs (`before`+`before_id`,`filter`,`bot`) |
| POST crm/dialog/assign | Reassign / return to pool (`dialog`,`operator`) |
| **leads-stats.md** |
| GET leads/{list,summary,export.csv} | Leads / counts per status / CSV |
| GET journal/{list,list.csv} | Join/leave journal (`bot`,`chat`) / CSV |
| GET stats/{summary,series,campaigns,report,report.csv} | Totals / per day / top campaigns / report by `group` date, campaign or bot / CSV |
| GET postback/list | Postback log: what was sent and how the tracker answered (`lead`,`campaign`) |
| POST postback/test | Send one saved template with a made-up click (`event`, `campaign`, 0 = global). A real request the tracker may record as a test lead: ask the user first |
| **transfer.md** |
| GET transfer/{token,resolve,targets} | Your transfer token / check recipient `token` / your other bots for a campaign |
| POST transfer/{token,bot,camp,move} | Regenerate token / hand over bot / campaign (both `leads`,`keep_postbacks`) / move campaign to your other bot |
| **billing.md** |
| GET tariff/list | Plans, prices, proration |
| POST tariff/buy | Pay for a plan (`tariff` id), returns `url` |
| POST pay/{resume,cancel} | Reopen / cancel a pending payment (`uid`) |
| GET pay/{check,list} | Confirm a payment (`uid`) / history |

## Gotchas

- `id` is also the resource id: on a POST keep `?id={user_id}-{key}` in the query and put the resource `id` in the body;
  on a GET with its own `id` use the Bearer header (an `id` that isn't key-shaped is ignored for auth).
- Soft errors: `status: ok` plus `error` (`connect`, `create`, `sync`, `noflow`, `stats`) on `profile/tracker` POST and
  `camp/flow*`.
- `camp/add`: take `bot`/`chat` from `bots/chats` (it hides chats used by a live campaign; `add` itself doesn't refuse a
  duplicate); both are fixed after creation. Status `4` (campaign) / `5` (bot) = under review; bot `2` = Telegram rejects
  its token, send a new one to `bots/add`.
- Media: `media/upload` (multipart `file`) first, then `media`+`media_type` (`1` photo, `2` video); `""` removes. One
  upload fits several places for 48 hours (use the upload's own `media` value, not one read from a saved campaign or screen);
  repeating the current value is harmless; error `media` = the file is gone, upload it again.
  `crm/template` with `media` needs its `media_type` too.
- Transfer: `leads` defaults to `0` = ALL leads deleted for good; pass `leads=1`. Run `transfer/resolve` first.
  `leads` and `keep_postbacks` take `1`/`true`/`yes`/`on` or `0`/`false`/`no`/`off`, anything else is `func`.
  `keep_postbacks` defaults to `false`: the campaigns' own postback URLs are cleared (with a bot, its custom events also
  lose their URL and are disabled); `true` keeps them, visible to the recipient, tokens included. `bot`/`camp` never carry
  the tracker flow over. The postback log of handed-over leads follows only with `keep_postbacks=true`.
  `media_lost` = the old bot can't hand pictures out, nothing changed; `drop_media=1` goes on without them.
- Full replace (omitted fields are cleared): POST `bots/profile`, `camp/broadcast`, `broadcast/edit`, `button/edit`,
  `crm/team/bots`, `crm/team/sets`, and edits by `crm/{team,operator,template,event}`. Flag must be present: `camp/mode`,
  `camp/cas`, `crm/bot`.
- `func` also means: campaign `name`/`button`, screen `name` or button `label` over 128 characters, a campaign or
  button `link` or a postback URL over 2048, a postback URL (global, campaign, event) that is not `http(s)`, an empty
  button `label` or event `url`, a `media_type` or `notify_level` outside its list, `camp/broadcast` or `camp/btest`
  without `status`, a `status`/`action` filter that is not a numeric code (empty = no filter), and a `bots`/`campaigns`
  value in `stats/report*` that is not an ID.
- Text is 4096, with media 1024. Campaign and screen add/edit return `long` over 4096 without media and `caption` over
  1024 with media attached. `long` covers both limits on `broadcast/edit` and on enabling a triggered block.
- `held` = frozen by moderation (e.g. screens mode, enabling a block, group cleanup, transfer).
- `quarantine` = account under moderation review: no new bot (`bots/add` for one you don't have; reconnecting a listed
  bot works) and no free plan (`tariff/buy`). On `transfer/bot` it is about the recipient: under review or blocked.
- Id lists (`campaigns`, `order`): comma-separated string or JSON array. Empty `campaigns` in `broadcast/edit` = all.
- Broadcasts: `start` tops up unreached leads only; `reset` re-sends to all; cancel a running one before delete.
- Billing: `tariff` is the numeric id; a free plan is refused (`active`) while a paid one has over 5 days; `uid` = `pay_id`.
- `cr` is 0-1 in `stats/*`, a percent in `camp/flowstats`. CSV calls return `text/csv`, not JSON; text cells that could
  run as a spreadsheet formula get a leading `'`.
- `busy` = rate limit: media and bot photo uploads 20/h. Per minute: previews 10 (`screen/test`; `camp/btest` with
  `broadcast/test`); transfer camp/move 10; postback test 5; tracker connect 15; bot connect, bot profile save, campaign create, cleanup
  start, invoices, payment cancel, transfer targets 20; bot profile read, flow create/resync/stats, camp checks 30; stats and payment
  check 60.
