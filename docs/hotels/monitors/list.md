# List monitors

> Canonical, always current: [ktemia.com/docs/api/hotels/monitors/list/](https://www.ktemia.com/docs/api/hotels/monitors/list/). This repository is generated from it.


List every hotel price monitor on your account in Python, JavaScript, Go, Ruby, Java, and PHP, with plan allowances and what is left. cURL included.

Base URL: https://api.ktemia.com
Authentication: send header `X-API-Key` on every request.

`GET /hotels/monitors`

Every property this account follows, with what the plan allows.

Every property the account follows, newest first, each with the full monitor including its latest price. No parameters: a monitor belongs to the account, so the key decides what comes back.

## What is left of the plan

`limits.monitors` and `limits.checksPerDay` are what the plan allows. `limits.monitorsUsed` is what is actually in use, and it leaves out finished trips - a list full of stays already taken does not read as a full plan.

Compare `monitorsUsed` against `monitors` to decide whether another can be started. Creating one past the limit answers `403 MONITOR_LIMIT_REACHED` and names both.

## Response fields

- `monitors` (array of objects, required): Every property this account follows, newest first.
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
- `limits` (object, required): What the plan allows, and what is left.
  - `monitors` (integer, optional): How many monitors the plan allows at once.
  - `checksPerDay` (integer, optional): The highest `checksPerDay` the plan allows.
  - `monitorsUsed` (integer, optional): How many of the allowance are in use. Finished trips are not counted, so a list full of stays already taken does not read as a full plan.

## Example: Everything followed

`GET /hotels/monitors` → 200

Request:

```json
null
```

Response:

```json
{
  "monitors": [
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
            "logo": "https://content.r9cdn.net/rimg/provider-logos/hotels/h/SNAPTRAVEL.png?…",
            "price": 313,
            "provider": "Super.com"
          },
          {
            "logo": "https://content.r9cdn.net/rimg/provider-logos/hotels/h/EXPEDIAHOTEL.png?…",
            "price": 354,
            "provider": "Expedia"
          },
          {
            "logo": "https://content.r9cdn.net/rimg/provider-logos/hotels/h/HOTELSDOTCOM.png?…",
            "price": 354,
            "provider": "Hotels.com"
          }
        ]
      },
      "checks": 1,
      "lastCheckedAt": "2026-12-16T13:20:46.787087+00:00",
      "lastStatus": "ok",
      "createdAt": "2026-12-16T13:20:46.818849+00:00",
      "keptUntil": "2027-02-24T00:00:00+00:00"
    }
  ],
  "limits": {
    "monitors": 5000,
    "checksPerDay": 4,
    "monitorsUsed": 1
  }
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/hotels/monitors/list/)._

Docs: https://www.ktemia.com/docs/api/hotels/monitors/list/
