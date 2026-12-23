# Track a price

> Canonical, always current: [ktemia.com/docs/api/hotels/monitors/create/](https://www.ktemia.com/docs/api/hotels/monitors/create/). This repository is generated from it.


Hotel price monitoring API in Python, JavaScript, Go, Ruby, Java, and PHP. Follow one property for one stay, re-priced on a schedule, with a history to chart or export. cURL included.

Base URL: https://api.ktemia.com
Authentication: send header `X-API-Key` on every request.

`POST /hotels/monitors`

Start following one property’s price for one stay.

A monitor follows one property for one stay and re-prices it on a schedule, so you get a series rather than a quote. Ktemia runs the checks; you read the history when you want it.

The stay is priced once immediately, so the monitor starts with a data point and a wrong `hotelId` is refused here rather than quietly never producing a price. That first check costs one request, like any other search.

## What a check costs

Every check spends one request from the same monthly quota as a search. A monitor at `checksPerDay: 4` spends about 120 requests a month on its own, so the allowance, not the monitor count, is usually what runs out first.

Plans cap both how many monitors you may keep and how often each may run: Free follows 1 property once a day, Pro 20 once a day, Growth 120 up to twice a day, and Business 1,000 up to four times a day. Asking for more than the plan allows answers `403 CHECKS_TOO_OFTEN` or `403 MONITOR_LIMIT_REACHED`, each naming the plan and its limit. [Pricing](https://www.ktemia.com/pricing/) lists the allowances.

Four a day is the ceiling on every plan. Checks run six hours apart because a stay’s price does not move faster than that, and asking more often spends the quota without adding information.

## The stay cannot change

`checkin`, `checkout`, `adults`, `rooms`, `childAges`, and `country` are fixed when the monitor is made. A different stay is a different series, so it is a different monitor - changing the dates underneath a history would leave a chart comparing two different things.

Everything about *how* it is watched can be changed later with [Update a monitor](https://www.ktemia.com/docs/api/hotels/monitors/update/): pause it, rename it, re-schedule it, or set a target price.

So a monitor answers "is *this stay* getting cheaper", and it ends when the stay begins. For a rolling figure instead - what a property costs per night lately, with no end - call [Single hotel search](https://www.ktemia.com/docs/api/hotels/price/) on your own schedule with the dates you want that day, and keep the series yourself. It is the same call a monitor makes and costs the same one request, so the only thing you give up is us storing it.

## When it ends

A monitor stops on its own once the stay begins: the schedule sets `status: finished`, because there is no price left to follow. A finished monitor stops spending both quota and a slot on your plan, so you can start another without deleting it.

It is check-in that ends it, not check-out, and the next scheduled check is what notices. So a monitor can still read `active` for a few hours after its check-in date, until that check comes round and finishes it instead of pricing. Finishing costs nothing: the run stops before asking for a price.

A stay starting today is allowed, and gives exactly one data point - the check taken when it was created - because the next run finds the stay already begun.

`keptUntil` is when it and its history are deleted, 30 days after check-in. Long enough to read and export the series after the trip, then gone without being asked. Delete it sooner with [Delete a monitor](https://www.ktemia.com/docs/api/hotels/monitors/delete/).

## Body parameters

- `hotelId` (string, required): The `hotelId` of a property from [Search hotels and locations](https://www.ktemia.com/docs/api/hotels/locations/). Priced once immediately, so a wrong id is refused here rather than never producing a price.
- `checkin` (string, required): Check-in date, YYYY-MM-DD.
- `checkout` (string, required): Check-out date, YYYY-MM-DD. At most 30 nights after check-in.
- `adults` (integer, optional): Adults, 1–16. Defaults to 2.
- `rooms` (integer, optional): Rooms, 1–8. Defaults to 1.
- `childAges` (array of integers, optional): Age of each child, 0–17. At most 8.
- `country` (string, optional): ISO 3166-1 alpha-2 market. Fixed for the monitor’s life, so the series stays comparable with itself. Omit it for US.
  - `US` - Prices in USD.
  - `GB` - Prices in GBP.
  - `DE` - Prices in EUR.
  - `FR` - Prices in EUR.
  - `ES` - Prices in EUR.
  - `IT` - Prices in EUR.
  - `NL` - Prices in EUR.
  - `BE` - Prices in EUR.
  - `AT` - Prices in EUR.
  - `CH` - Prices in CHF.
  - `IE` - Prices in EUR.
  - `PT` - Prices in EUR.
  - `GR` - Prices in EUR.
  - `PL` - Prices in PLN.
  - `CZ` - Prices in CZK.
  - `RO` - Prices in EUR.
  - `SE` - Prices in SEK.
  - `NO` - Prices in NOK.
  - `DK` - Prices in DKK.
  - `FI` - Prices in EUR.
  - `TR` - Prices in TRY.
  - `AE` - Prices in AED.
  - `SA` - Prices in SAR.
  - `IL` - Prices in ILS.
  - `IN` - Prices in INR.
  - `JP` - Prices in JPY.
  - `KR` - Prices in KRW.
  - `HK` - Prices in HKD.
  - `TW` - Prices in TWD.
  - `SG` - Prices in SGD.
  - `MY` - Prices in MYR.
  - `TH` - Prices in THB.
  - `ID` - Prices in IDR.
  - `PH` - Prices in PHP.
  - `VN` - Prices in VND.
  - `AU` - Prices in AUD.
  - `NZ` - Prices in NZD.
  - `CA` - Prices in CAD.
  - `MX` - Prices in MXN.
  - `BR` - Prices in BRL.
  - `AR` - Prices in ARS.
  - `CL` - Prices in CLP.
  - `CO` - Prices in COP.
  - `PE` - Prices in PEN.
  - `UY` - Prices in USD.
  - `PY` - Prices in USD.
  - `BO` - Prices in USD.
  - `EC` - Prices in USD.
  - `VE` - Prices in USD.
  - `CR` - Prices in USD.
  - `PA` - Prices in USD.
  - `GT` - Prices in USD.
  - `HN` - Prices in USD.
  - `NI` - Prices in USD.
  - `SV` - Prices in USD.
  - `DO` - Prices in USD.
  - `PR` - Prices in USD.
  - `ZA` - Prices in ZAR.
  - `UA` - Prices in UAH.
- `label` (string, optional): Your own name for this monitor. Up to 80 characters.
- `checksPerDay` (integer, optional): How often to re-price the stay. Capped by your plan.
  - `1` - Once a day. The default, and all the Free and Pro plans allow.
  - `2` - Twice a day. Growth and above.
  - `4` - Every six hours. Business. Also the ceiling on every plan.
- `targetPrice` (number, optional): Be told when a check comes in at or below this. Must be above 0.
- `reportChannel` (string, optional): `dashboard` (the default) or `email`.
- `reportCadence` (string, optional): `none` (the default), `weekly`, or `monthly`.

## Response fields

- `monitorId` (string, required): Id of this monitor. Every other monitor call takes it in the path.
- `status` (string, required): What the schedule is doing with it.
  - `active` - Being checked on its schedule.
  - `paused` - Kept, with its history, but not checked.
  - `finished` - The stay has started, so there is no price left to follow. Set by the schedule, not by you.
- `label` (string, optional): Your own name for it, or `null`.
- `hotel` (object, optional): The property, as it was named when the monitor was made, so a list reads without a lookup per row.
  - `hotelId` (string, optional): The property id being followed.
  - `name` (string, optional): Property name.
  - `city` (string, optional): City it is in.
  - `image` (string, optional): A photo of the property.
- `stay` (object, optional): The stay being followed. It cannot be changed: a different stay is a different series, so it is a different monitor.
  - `checkin` (string, optional): Check-in date.
  - `checkout` (string, optional): Check-out date.
  - `nights` (integer, optional): Nights in the stay.
  - `adults` (integer, optional): Adults.
  - `rooms` (integer, optional): Rooms.
  - `childAges` (array of integers, optional): Ages of any children.
  - `country` (string, optional): Market the prices are read in. `null` means US.
- `schedule` (object, optional): When it is checked.
  - `checksPerDay` (integer, optional): 1, 2, or 4.
  - `hours` (array of integers, optional): UTC hours it runs at, spread evenly over the four job slots.
- `report` (object, optional): How the owner hears about it.
  - `channel` (string, optional): `dashboard` or `email`.
  - `cadence` (string, optional): `none`, `weekly`, or `monthly`.
  - `lastSentAt` (string, optional): When the last digest went out, or `null`.
- `targetPrice` (number, optional): Price to be told about, or `null`. The owner is emailed when a check comes in at or below it.
- `price` (object, optional): What the price has done so far.
  - `currency` (string, optional): ISO 4217 code every figure below is in. Fixed for the monitor’s life.
  - `current` (number, optional): Price at the most recent successful check.
  - `first` (number, optional): Price at the first check, which is what `change` is measured from.
  - `change` (number, optional): Current minus first. Negative means the stay has got cheaper.
  - `lowest` (number, optional): Cheapest price seen so far.
  - `lowestAt` (string, optional): When `lowest` was seen.
  - `highest` (number, optional): Dearest price seen so far.
  - `highestAt` (string, optional): When `highest` was seen.
  - `byProvider` (array of objects, optional): What each seller charged at the most recent check, cheapest first. `current` is the first entry. Empty on a monitor whose last check failed.
    - `provider` (string, optional): Seller name.
    - `price` (number, optional): What that seller charged.
    - `logo` (string, optional): The seller’s logo, or `null`.
- `checks` (integer, optional): How many checks have been recorded, successful or not.
- `lastCheckedAt` (string, optional): When it was last checked.
- `lastStatus` (string, optional): `ok` when the last check priced the stay, `failed` when it could not.
- `createdAt` (string, optional): When the monitor was made.
- `keptUntil` (string, optional): When the monitor and its history are deleted: 30 days after check-in. A finished trip is kept long enough to be read and exported, then goes without being asked.

## Example: Follow a London stay

`POST /hotels/monitors` → 200

Request:

```json
{
  "hotelId": "1072956080",
  "checkin": "2027-01-25",
  "checkout": "2027-01-27",
  "checksPerDay": 1,
  "targetPrice": 250,
  "reportCadence": "weekly"
}
```

Response:

```json
{
  "monitorId": "mon_jUwJSI9bHM7V",
  "status": "active",
  "label": null,
  "hotel": {
    "hotelId": "1072956080",
    "name": "Hyatt Regency London Olympia",
    "city": "London",
    "image": "https://content.r9cdn.net/rimg/himg/7c/fd/79/ice-1072956080-d1db61-741009.jpg?…"
  },
  "stay": {
    "checkin": "2027-01-25",
    "checkout": "2027-01-27",
    "nights": 2,
    "adults": 2,
    "rooms": 1,
    "childAges": [],
    "country": null
  },
  "schedule": {
    "checksPerDay": 1,
    "hours": [
      12
    ]
  },
  "report": {
    "channel": "dashboard",
    "cadence": "weekly",
    "lastSentAt": null
  },
  "targetPrice": 250,
  "price": {
    "currency": "USD",
    "current": 313,
    "first": 313,
    "change": 0,
    "lowest": 313,
    "lowestAt": "2026-12-16T13:20:46.787087+00:00",
    "highest": 313,
    "highestAt": "2026-12-16T13:20:46.787087+00:00",
    "byProvider": [
      {
        "provider": "Super.com",
        "price": 313,
        "logo": "https://content.r9cdn.net/rimg/provider-logos/hotels/h/SNAPTRAVEL.png?…"
      },
      {
        "provider": "Expedia",
        "price": 354,
        "logo": "https://content.r9cdn.net/rimg/provider-logos/hotels/h/EXPEDIAHOTEL.png?…"
      },
      {
        "provider": "Hotels.com",
        "price": 354,
        "logo": "https://content.r9cdn.net/rimg/provider-logos/hotels/h/HOTELSDOTCOM.png?…"
      }
    ]
  },
  "checks": 1,
  "lastCheckedAt": "2026-12-16T13:20:46.787087+00:00",
  "lastStatus": "ok",
  "createdAt": "2026-12-16T13:20:46.818849+00:00",
  "keptUntil": "2027-02-24T00:00:00+00:00"
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/hotels/monitors/create/)._

Docs: https://www.ktemia.com/docs/api/hotels/monitors/create/
