# Tariffs & billing

Calls for renewing and changing the plan: the list with term calculation, payment creation, checking and history. They
keep working after the subscription ends. You pay on the AffiCat Pay page; the plan rules are described in
[Billing & tariffs](https://docs.altercpa.top/en/guide/billing/).

**Typical task:** renew the plan and wait for the payment to be credited.

```bash
AUTH="Authorization: Bearer 3f9a1c…b07e"

# 1. Choose a plan and note its id
curl -H "$AUTH" "https://my.altercpa.top/api/tariff/list.json"

# 2. Create a payment and open the url from the response in a browser
curl -H "$AUTH" "https://my.altercpa.top/api/tariff/buy.json" -d tariff=2

# 3. After paying, ask every few seconds until paid becomes true
curl -H "$AUTH" "https://my.altercpa.top/api/pay/check?uid=55"
```

The payment ID is called `pay_id` in responses, `uid` in parameters and `id` in the [history](#pay-list): it is the same
number. Common errors are described in [Authentication & conventions](authentication.md#errors).

---

<a id="tariff-list"></a>

## List tariffs

`GET /api/tariff/list.json`

Returns the plans available for purchase and calculates for each one how long the subscription would last if you paid for
it now. No parameters.

The example is shortened. The account in it has 6 days of the **Kitty** plan left:

```json
{
  "status": "ok",
  "data": [
    {
      "id": 1,
      "code": "kitten",
      "name": "Kitten",
      "campaigns": 1,
      "price_usd": 0,
      "price_rub": 0,
      "days": 30,
      "broadcasts": false,
      "broadcasts_day": 0,
      "screens": false,
      "crm": false,
      "operators": 0,
      "until": 1748692800,
      "get_days": 30,
      "credit_days": 0
    },
    {
      "id": 2,
      "code": "cat",
      "name": "Kitty",
      "campaigns": 15,
      "price_usd": 24,
      "price_rub": 2400,
      "days": 30,
      "broadcasts": true,
      "broadcasts_day": 1350,
      "screens": true,
      "crm": false,
      "operators": 0,
      "until": 1749211200,
      "get_days": 36,
      "credit_days": 6
    },
    {
      "id": 5,
      "code": "cattery",
      "name": "Cattery",
      "campaigns": 100,
      "price_usd": 135,
      "price_rub": 13500,
      "days": 30,
      "broadcasts": true,
      "broadcasts_day": 13500,
      "screens": true,
      "crm": true,
      "operators": 15,
      "until": 1748784960,
      "get_days": 31,
      "credit_days": 1
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `id` | Plan ID, taken by the [purchase](#tariff-buy) call |
| `code` | Plan code |
| `name` | Name in the [account's language](profile.md#profile-lang) |
| `campaigns` | Campaign limit, `-1` for unlimited |
| `price_usd`, `price_rub` | Price in US dollars and in roubles. The currency is chosen on the payment page |
| `days` | Plan term in days |
| `broadcasts` | Whether broadcasts are available |
| `broadcasts_day` | Daily limit on manual broadcasts. With `broadcasts: true`, a value of `0` means "unlimited" |
| `screens` | Whether message screens and audience protection are available |
| `crm`, `operators` | Whether the CRM is available and how many operator seats it has |
| `until` | When the subscription would end if you bought the plan now |
| `get_days` | How many full days that makes, including the credited remainder |
| `credit_days` | How many of those full days are credited for the remainder of the current subscription |

For the free plan, `until` shows the calculated date even if [you cannot take it now](#tariff-buy).

| Error | Meaning |
|---|---|
| `db` | Temporary error, retry the request |

---

<a id="tariff-buy"></a>

## Buy a tariff

`POST /api/tariff/buy.json`

Creates a payment and returns a link to the payment page. The free plan is activated immediately.

| Parameter | Required | Description |
|---|---|---|
| `tariff` | ✓ | Numeric `id` from the [tariff list](#tariff-list), not the code |

Paid plan:

```json
{
  "status": "ok",
  "pay_id": 55,
  "url": "https://pay.affi.cat/pay/abc123"
}
```

Free plan:

```json
{
  "status": "ok",
  "pay_id": 56,
  "free": true,
  "paid": true
}
```

Open `url` as is, do not build it yourself. The subscription is extended when AffiCat confirms the payment. The service bot
sends a message about it, and a script can see it through [pay/check](#pay-check). Every call creates a separate payment; to
return to an unpaid one, use [pay/resume](#pay-resume).

**How the term is calculated:**

- the same paid plan: the new term is added to the current end date;
- a different paid plan: the term runs from today, and the remainder is converted into days of the new plan by price;
- the remainder of a free plan is not carried over;
- the free plan always counts from today. While a paid plan has more than 5 days left, the API answers `active` so that you
  do not lose the time you paid for.

| Error | Meaning |
|---|---|
| `func` | `tariff` is missing or no such plan is on sale |
| `busy` | More than 20 payments per minute, together with [pay/resume](#pay-resume) |
| `active` | The free plan is unavailable: the paid one has more than 5 days left |
| `quarantine` | The free plan is unavailable while the account is under review. You can buy a paid one |
| `pay` | AffiCat did not create the invoice. The payment stays in the history with status `2`; repeat the purchase |
| `db` | Temporary error. Check the [history](#pay-list) before retrying the request |

---

<a id="pay-resume"></a>

## Resume payment

`POST /api/pay/resume`

Returns the payment link for a payment that is awaiting payment, so that you do not create a second one.

| Parameter | Required | Description |
|---|---|---|
| `uid` | ✓ | `pay_id` of your pending payment |

```json
{
  "status": "ok",
  "pay_id": 55,
  "url": "https://pay.affi.cat/pay/abc123"
}
```

AffiCat keeps an unpaid invoice for 7 days; after that, resuming issues a new one with the same `pay_id`. The `created`
date in the history changes to the current one.

| Error | Meaning |
|---|---|
| `func` | `uid` is missing, or the payment is for the free plan |
| `busy` | More than 20 payments per minute, together with [tariff/buy](#tariff-buy) |
| `access` | The payment was not found or is not yours |
| `status` | The payment is no longer pending: it is paid, cancelled or refunded |
| `price` | The plan's price has changed or the plan is no longer on sale. [Create a payment](#tariff-buy) again |
| `pay` | AffiCat did not return the invoice, retry the request |
| `db` | Temporary error, retry the request |

---

<a id="pay-cancel"></a>

## Cancel payment

`POST /api/pay/cancel`

Cancels a payment that is awaiting payment: it gets status `2` in the history. We ask AffiCat first, and if the money has
already arrived, the payment is credited rather than cancelled.

| Parameter | Required | Description |
|---|---|---|
| `uid` | ✓ | `pay_id` of your pending payment |

The payment is cancelled:

```json
{
  "status": "ok",
  "pay_id": 55
}
```

The payment turned out to be paid and was credited:

```json
{
  "status": "ok",
  "pay_id": 55,
  "paid": true
}
```

> [!WARNING]
> **Do not pay a cancelled invoice**
>
> The payment page may stay open, but such a payment does not extend the subscription. If the money has been sent anyway,
> contact support.

| Error | Meaning |
|---|---|
| `func` | `uid` is missing |
| `access` | The payment was not found, is not yours or is no longer pending |
| `busy` | More than 20 cancellations per minute |
| `pay` | The invoice is paid but not credited. Contact support |
| `db` | Temporary error, retry the request |

---

<a id="pay-check"></a>

## Check payment status

`GET /api/pay/check`

Checks whether a payment has been made. If AffiCat has already received the money but the subscription has not been
extended yet, this call extends it. It is safe to repeat: a payment is never credited twice.

| Parameter | Required | Description |
|---|---|---|
| `uid` | ✓ | `pay_id` of your payment |

```json
{
  "status": "ok",
  "paid": true
}
```

`paid: false` means that the money has not arrived yet or the payment was [refunded](#pay-list). One request every 4-5
seconds is enough.

| Error | Meaning |
|---|---|
| `func` | `uid` is missing |
| `access` | The payment was not found or is not yours |
| `busy` | More than 60 checks per minute. Checks of a paid or refunded payment do not count |
| `pay` | AffiCat did not respond, retry later. If the error persists and the money has been charged, contact support |
| `db` | Temporary error, retry the request |

---

<a id="pay-list"></a>

## Payment history

`GET /api/pay/list.json`

Returns your payments, newest first, including free plan activations.

| Parameter | Required | Description |
|---|---|---|
| `limit` | | How many records to return: `50` by default, at most `200` |
| `offset` | | How many records to skip, `0` by default |

```json
{
  "status": "ok",
  "data": [
    {
      "id": 55,
      "tariff": 2,
      "usd": 24,
      "rub": 2400,
      "status": 1,
      "created": 1746111600,
      "paid": 1746111720
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `id` | Payment ID, the same as `pay_id` and `uid` |
| `tariff` | Plan `id` |
| `usd`, `rub` | The invoice price in both currencies, not the amount charged. Both are `0` if the plan was activated for free |
| `status` | Status, see below |
| `created` | When the invoice was created or last resumed |
| `paid` | When the payment was credited, `0` if it was not |

| `status` | Meaning |
|---|---|
| `0` | Awaiting payment. It is not cancelled automatically, only when you [cancel it](#pay-cancel) |
| `1` | Paid |
| `2` | Cancelled, or the invoice could not be created |
| `3` | Refunded |

| Error | Meaning |
|---|---|
| `db` | Temporary error, retry the request |
