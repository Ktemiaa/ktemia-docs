# Price history

> Canonical, always current: [ktemia.com/docs/api/hotels/monitors/history/](https://www.ktemia.com/docs/api/hotels/monitors/history/). This repository is generated from it.


Hotel price history API in Python, JavaScript, Go, Ruby, Java, and PHP. Every recorded price for one stay, as JSON or CSV, ready to chart. cURL included.

Base URL: https://api.ktemia.com
Authentication: send header `X-API-Key` on every request.

`GET /hotels/monitors/{monitorId}/history`

Every price recorded for a monitor, oldest first, or as CSV.

Every price recorded for a monitor, oldest first - the series itself, which is the thing a monitor exists to produce. Narrow it with `since` and `until`.

The captured example on this page has two checks twenty-three seconds apart, which happened to catch the stay moving from $313 to $298. A monitor on its schedule produces the same shape, a day or six hours apart.

## A failed check is still a data point

A check that could not price the stay is recorded with `status: "failed"` and an `errorCode`, rather than left out. A gap in a chart that says `QUOTA_EXCEEDED` is an answer; a gap with nothing in it is a mystery.

`price` is `null` on those rows, so chart them as a break in the line rather than a zero.

## CSV

`format=csv` answers with the same series as a spreadsheet, with a `Content-Disposition` filename built from the monitor. That is what a weekly or monthly export is, and it is the quickest way to hand a price history to somebody who does not want an API.

Every row carries the stay and the property as well as the price, so one file still makes sense once it is out of its request.

## Query parameters

- `since` (string, optional): Only checks at or after this ISO timestamp.
- `until` (string, optional): Only checks at or before this ISO timestamp.
- `format` (string, optional): Shape of the answer.
  - `json` - The default.
  - `csv` - The same series as a spreadsheet, with a `Content-Disposition` filename. What a weekly export is.

## Response fields

- `monitorId` (string, required): The monitor you asked about.
- `hotel` (object, optional): The property, with its `hotelId` and `name`.
- `stay` (object, optional): The stay, with its `checkin` and `checkout`.
- `currency` (string, optional): Currency every price in the series is in.
- `checks` (array of objects, required): Every recorded check, oldest first. A failed check is kept, so a gap in the chart says why it is there.
  - `checkedAt` (string, required): When the check ran, as an ISO timestamp.
  - `status` (string, required): `ok` when the stay was priced, `failed` when it could not be.
  - `price` (number, optional): Cheapest price before taxes. `null` on a failed check.
  - `totalPrice` (number, optional): The same option including taxes.
  - `currency` (string, optional): ISO 4217 code for this check.
  - `provider` (string, optional): Who sold the cheapest option at this check.
  - `optionCount` (integer, optional): How many sellers priced the stay.
  - `usualPrice` (number, optional): A recent higher price for the same stay, when one was published.
  - `errorCode` (string, optional): Why a failed check failed, for example `QUOTA_EXCEEDED`. `null` on a successful one.

## Example: The series so far

`GET /hotels/monitors/mon_jUwJSI9bHM7V/history` → 200

Request:

```json
null
```

Response:

```json
{
  "monitorId": "mon_jUwJSI9bHM7V",
  "hotel": {
    "hotelId": "1072956080",
    "name": "Hyatt Regency London Olympia"
  },
  "stay": {
    "checkin": "2027-01-25",
    "checkout": "2027-01-27"
  },
  "currency": "USD",
  "checks": [
    {
      "checkedAt": "2026-12-16T13:20:46.787087+00:00",
      "status": "ok",
      "price": 313,
      "totalPrice": 376,
      "currency": "USD",
      "provider": "Super.com",
      "optionCount": 7,
      "usualPrice": 419,
      "errorCode": null
    },
    {
      "checkedAt": "2026-12-16T13:21:09.359923+00:00",
      "status": "ok",
      "price": 298,
      "totalPrice": 357,
      "currency": "USD",
      "provider": "Super.com",
      "optionCount": 7,
      "usualPrice": 419,
      "errorCode": null
    }
  ]
}
```

Docs: https://www.ktemia.com/docs/api/hotels/monitors/history/
