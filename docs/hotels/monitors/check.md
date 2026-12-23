# Check now

> Canonical, always current: [ktemia.com/docs/api/hotels/monitors/check/](https://www.ktemia.com/docs/api/hotels/monitors/check/). This repository is generated from it.


Re-price a monitored hotel stay on demand in Python, JavaScript, Go, Ruby, Java, and PHP, and add the result to its history. cURL included.

Base URL: https://api.ktemia.com
Authentication: send header `X-API-Key` on every request.

`POST /hotels/monitors/{monitorId}/check`

Price the stay this second and add it to the series.

Prices the monitor’s stay right now and records it, then answers with the monitor as it stands after that check. Use it when somebody is looking at the page and the last scheduled check is hours old.

It costs one request, like any other search, and takes as long as a search does. The schedule is untouched: this is a data point you asked for, not a replacement for the next one.

## A target reached here still sends the email

If this check comes in at or below `targetPrice`, the alert is sent, exactly as it would be from a scheduled check. A price the owner asked to hear about is worth hearing about however it was found.

A check that could not price the stay is recorded as a failed check *and* answered as a failure, with `502` and the upstream code: you asked for a price and there is not one. The monitor keeps running.

## A finished monitor is not refused

Finishing stops the schedule, not this call. A monitor whose stay has begun is `status: finished` and will never be re-priced on its own, but it can still be checked by hand, and doing so spends a request like any other check.

There is rarely a point. The stay it follows has already started, so a check on it normally takes the failed path above - a failed row in the history and a `502` - having spent the request to find that out. After check-in the useful call is [Price history](https://www.ktemia.com/docs/api/hotels/monitors/history/), which still answers until `keptUntil`.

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

## Example: A price asked for by hand

`POST /hotels/monitors/mon_jUwJSI9bHM7V/check` → 200

Request:

```json
null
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
    "current": 298,
    "first": 313,
    "change": -15,
    "lowest": 298,
    "lowestAt": "2026-12-16T13:21:09.359923+00:00",
    "highest": 313,
    "highestAt": "2026-12-16T13:20:46.787087+00:00",
    "byProvider": [
      {
        "provider": "Super.com",
        "price": 298,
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
  "checks": 2,
  "lastCheckedAt": "2026-12-16T13:21:09.359923+00:00",
  "lastStatus": "ok",
  "createdAt": "2026-12-16T13:20:46.818849+00:00",
  "keptUntil": "2027-02-24T00:00:00+00:00"
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/hotels/monitors/check/)._

Docs: https://www.ktemia.com/docs/api/hotels/monitors/check/
