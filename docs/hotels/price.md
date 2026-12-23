# Price one property

> Canonical, always current: [ktemia.com/docs/api/hotels/price/](https://www.ktemia.com/docs/api/hotels/price/). This repository is generated from it.


Hotel price API in Python, JavaScript, Go, Ruby, Java, and PHP. Price one property for one stay without running a search, with every seller listed. cURL included.

Base URL: https://api.ktemia.com
Authentication: send header `X-API-Key` on every request.

`GET /hotels/price`

What one property costs for one stay, from its hotelId, without a search.

Search, results, and details answer "what can I book in this city". This call answers "what does *this* property cost", which is a different question and takes one call instead of three. Send a `hotelId` and two dates. It usually answers in 10–20 seconds, the same work a search does, because the price still has to be read from the sellers.

It takes an id, not a name. If all you have is "Hyatt Regency London Olympia", [Search hotels and locations](https://www.ktemia.com/docs/api/hotels/locations/) turns it into a `hotelId` first - that is the call that searches, and it is one request.

Use it when the property is already chosen: a hotel you are comparing over time, one a traveller has picked, or one you are re-pricing on a schedule. To have Ktemia re-price it on a schedule rather than calling this yourself, see [Track a price](https://www.ktemia.com/docs/api/hotels/monitors/create/).

## The whole flow for one property

Find the property by name with [Search hotels and locations](https://www.ktemia.com/docs/api/hotels/locations/) and keep `hotelId` from the row whose `locationType` is `hotel`. That id is the whole handle: this call, [Track price](https://www.ktemia.com/docs/api/hotels/monitors/create/), and [Hotel reviews](https://www.ktemia.com/docs/api/hotels/reviews/) all take it on its own, and it never expires the way a search token does.

That is the catch worth knowing, because the hotel calls split into two kinds and the split is not obvious from their names. [Search](https://www.ktemia.com/docs/api/hotels/search/), [Results](https://www.ktemia.com/docs/api/hotels/results/), and [Details](https://www.ktemia.com/docs/api/hotels/details/) belong to a search: they need a `token`, which expires, and they answer about a city. This call, tracking, and reviews need only a `hotelId`, which does not expire, and answer about one property. Mixing them up is the usual first mistake.

With the id you can price the stay here and now. To follow it over time, [Track price](https://www.ktemia.com/docs/api/hotels/monitors/create/) runs this same call on a schedule and keeps the [history](https://www.ktemia.com/docs/api/hotels/monitors/history/) - or call this yourself on your own cron and keep your own series, which costs the same quota and is the better choice if you already have a scheduler.

The one thing a `hotelId` alone cannot get you is a booking link, which belongs to a search. [Every seller, not just the cheapest](#options) below has the detour.

## Nothing available is not an error

A stay nobody is selling answers `200` with `available: false` and `price: null`. That is a real answer about a real property - it is sold out, or too far ahead to be loaded - and a series following it should record the gap rather than treat it as a failure.

A `hotelId` upstream does not know answers `404 PROPERTY_NOT_FOUND`. One that is not a property id at all answers `400 INVALID_HOTEL_ID`. Dates in the past, or a stay over 30 nights, are rejected before any seller is asked.

## Every seller, not just the cheapest

`price` and `provider` are the cheapest option, and `options` is all of them, cheapest first, each with its own `price`, `totalPrice`, and `logo`. The captured example on this page priced 7 sellers for one London stay: $308 at the cheapest and $425 at the dearest, for the same two nights in the same room class.

That spread is the reason to read `options` rather than only the headline. `providerCode` is the seller’s own code and is stable where the display name is translated, so it is the safer key to store.

There is no booking link here. Links are resolved at the moment of the click and belong to a search, so [Retrieve hotel details](https://www.ktemia.com/docs/api/hotels/details/) is the call that produces one - and it takes a `token` from a [city search](https://www.ktemia.com/docs/api/hotels/search/), not a bare `hotelId`. Getting a link for a property you found by name therefore means running the city search once and matching your `hotelId` against `hotels[].id` in the results; the ids are the same, so the match is exact. Pricing and tracking need no such detour.

## Country and currency

`country` picks the market, and prices come back in that country’s native currency. There is no `currency` parameter: the country decides it, exactly as on [Search hotels](https://www.ktemia.com/docs/api/hotels/search/). Omit it and the market is the US.

Two markets can quote the same stay differently, so a series that compares prices over time must keep one market for its whole life. That is why a monitor fixes `country` when it is created and will not let it be changed.

## Query parameters

- `hotelId` (string, required): The `hotelId` of a property from [Search hotels and locations](https://www.ktemia.com/docs/api/hotels/locations/). This is the property id, not the `locationId` of its city.
- `checkin` (string, required): Check-in date, YYYY-MM-DD. Cannot be in the past.
- `checkout` (string, required): Check-out date, YYYY-MM-DD. At least one night after check-in, at most 30 nights later.
- `adults` (integer, optional): Adults, 1–16. Defaults to 2.
- `rooms` (integer, optional): Rooms, 1–8. Defaults to 1.
- `childAges` (string, optional): Comma-separated ages of children, 0–17, for example `4,7`. At most 8.
- `country` (string, optional): ISO 3166-1 alpha-2 market. Prices come back in that country’s native currency. Omit it for US.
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

## Response fields

- `hotelId` (string, required): The property you asked about.
- `property` (object, optional): The property: name, stars, guest score, and where it is.
  - `name` (string, optional): Property name.
  - `description` (string, optional): Short description when the property publishes one.
  - `propertyType` (object, optional): What kind of stay this is.
    - `code` (string, optional): Type code, for example `hotel`.
    - `name` (string, optional): Display name, for example `Hotel`.
  - `rental` (object, optional): Bedrooms, beds, baths, guests, and size of a home. `null` for hotels, and for homes that publish none of these.
    - `bedrooms` (integer, optional): Bedrooms. `null` when the listing does not say.
    - `beds` (integer, optional): Beds. `null` when the listing does not say.
    - `baths` (integer, optional): Bathrooms. `null` when the listing does not say.
    - `maxGuests` (integer, optional): Most guests the home sleeps. `null` when the listing does not say.
    - `size` (object, optional): Floor area. `null` when the listing does not give one.
      - `value` (integer, optional): Area, for example `54`.
      - `unit` (string, optional): `sqm` or `sqft`, as the listing publishes it.
  - `stars` (number, optional): Star rating. `0` means the property is unrated.
  - `usesStarRating` (boolean, optional): True when `stars` is a star class.
  - `phone` (string, optional): Phone number when the property publishes one.
  - `website` (string, optional): The property’s own website. `null` when none is published.
  - `brand` (string, optional): Chain or collection, for example `Small Luxury`. `null` for independents.
  - `rating` (object, optional): Guest score.
    - `score` (number, optional): Guest score on a 0–10 scale.
    - `label` (string, optional): Short label for the score, for example `Very good`.
    - `reviewCount` (integer, optional): How many reviews the score is based on.
  - `amenities` (array of objects, optional): Amenities, each with `code` and `name`. The `code` is what `amenities` on a new search accepts.
  - `badges` (array of objects, optional): Highlights. Each has `type` and `label`.
  - `highlight` (string, optional): One line on what guests and the area are known for, for example `Near boardwalk, helpful staff`.
- `stay` (object, optional): The stay as priced, with `nights` worked out for you.
  - `checkin` (string, optional): Check-in date.
  - `checkout` (string, optional): Check-out date.
  - `nights` (integer, optional): Nights between the two dates.
  - `adults` (integer, optional): Adults priced.
  - `rooms` (integer, optional): Rooms priced.
  - `childAges` (array of integers, optional): Ages of children priced.
- `available` (boolean, required): False when nobody is selling this stay. `price` is then `null` and the call is still a `200`.
- `price` (object, optional): Cheapest option **before taxes**. `null` when nothing is available.
  - `amount` (number, optional): Numeric amount in the country’s native currency.
  - `currency` (string, optional): ISO 4217 code of that country’s native currency.
  - `formatted` (string, optional): Same amount, already formatted for display.
- `totalPrice` (object, optional): The same option **including taxes**.
  - `amount` (number, optional): Numeric amount in the country’s native currency.
  - `currency` (string, optional): ISO 4217 code of that country’s native currency.
  - `formatted` (string, optional): Same amount, already formatted for display.
- `provider` (string, optional): Who sells the cheapest option.
- `usualPrice` (object, optional): A recent higher price for the same stay, when one is published. The figure a discount is measured against.
  - `amount` (number, optional): Numeric amount in the country’s native currency.
  - `currency` (string, optional): ISO 4217 code of that country’s native currency.
  - `formatted` (string, optional): Same amount, already formatted for display.
- `rateType` (string, optional): Rate label on the cheapest option.
- `optionCount` (integer, optional): How many sellers priced this stay.
- `options` (array of objects, optional): Every seller for this stay, cheapest first, each with its own price and mark. There is no booking link here: [Retrieve hotel details](https://www.ktemia.com/docs/api/hotels/details/) is the call that produces one.
  - `provider` (string, optional): Seller name, for example `Booking.com`.
  - `providerCode` (string, optional): The seller’s own code, stable across calls where the display name is translated.
  - `logo` (string, optional): The seller’s logo, 166×62 on a transparent background. `null` when the seller has no mark.
  - `price` (object, optional): Stay price **before taxes**, which is what the options are ordered by.
    - `amount` (number, optional): Numeric amount in the country’s native currency.
    - `currency` (string, optional): ISO 4217 code of that country’s native currency.
    - `formatted` (string, optional): Same amount, already formatted for display.
  - `totalPrice` (object, optional): Stay price **including taxes**.
    - `amount` (number, optional): Numeric amount in the country’s native currency.
    - `currency` (string, optional): ISO 4217 code of that country’s native currency.
    - `formatted` (string, optional): Same amount, already formatted for display.
  - `rateType` (string, optional): Rate label from the seller.
  - `freebies` (array of strings, optional): Included extras.
  - `taxEstimated` (boolean, optional): True when the tax portion is the seller’s estimate.
  - `instantBooking` (boolean, optional): True when the seller can confirm immediately.
  - `privateDeal` (boolean, optional): True when the rate is a private or member deal.
- `checkedAt` (string, optional): When this price was read, as an ISO timestamp.

## Example: A London stay

`GET /hotels/price` → 200

Request:

```json
{
  "hotelId": "1072956080",
  "checkin": "2027-01-25",
  "checkout": "2027-01-27"
}
```

Response:

```json
{
  "hotelId": "1072956080",
  "property": {
    "name": "Hyatt Regency London Olympia",
    "stars": 5,
    "usesStarRating": true,
    "propertyType": {
      "code": "hotel",
      "name": "Hotel"
    },
    "rating": {
      "score": 8.7,
      "label": "Very good",
      "reviewCount": 40
    },
    "location": {
      "city": "London",
      "neighborhood": "Hammersmith and Fulham",
      "distance": "0.0 mi",
      "distanceFrom": "from Hyatt Regency London Olympia, London, England, United Kingdom",
      "lat": 51.497593,
      "lng": -0.210346
    },
    "image": "https://content.r9cdn.net/rimg/himg/7c/fd/79/ice-1072956080-d1db61-741009.jpg?…"
  },
  "stay": {
    "checkin": "2027-01-25",
    "checkout": "2027-01-27",
    "nights": 2,
    "adults": 2,
    "rooms": 1,
    "childAges": []
  },
  "available": true,
  "price": {
    "amount": 313,
    "currency": "USD",
    "formatted": "$313"
  },
  "totalPrice": {
    "amount": 376,
    "currency": "USD",
    "formatted": "$376"
  },
  "provider": "Super.com",
  "rateType": "bestAvailable",
  "freebies": null,
  "optionCount": 7,
  "options": [
    {
      "provider": "Super.com",
      "providerCode": "SNAPTRAVEL",
      "logo": "https://content.r9cdn.net/rimg/provider-logos/hotels/h/SNAPTRAVEL.png?…",
      "price": {
        "amount": 313,
        "currency": "USD",
        "formatted": "$313"
      },
      "totalPrice": {
        "amount": 376,
        "currency": "USD",
        "formatted": "$376"
      },
      "rateType": "bestAvailable",
      "freebies": null,
      "taxEstimated": false,
      "instantBooking": true,
      "privateDeal": false
    },
    {
      "provider": "Expedia",
      "providerCode": "EXPEDIAHOTEL",
      "logo": "https://content.r9cdn.net/rimg/provider-logos/hotels/h/EXPEDIAHOTEL.png?…",
      "price": {
        "amount": 354,
        "currency": "USD",
        "formatted": "$354"
      },
      "totalPrice": {
        "amount": 425,
        "currency": "USD",
        "formatted": "$425"
      },
      "rateType": "bestAvailable",
      "freebies": null,
      "taxEstimated": false,
      "instantBooking": true,
      "privateDeal": false
    },
    {
      "provider": "Hotels.com",
      "providerCode": "HOTELSDOTCOM",
      "logo": "https://content.r9cdn.net/rimg/provider-logos/hotels/h/HOTELSDOTCOM.png?…",
      "price": {
        "amount": 354,
        "currency": "USD",
        "formatted": "$354"
      },
      "totalPrice": {
        "amount": 425,
        "currency": "USD",
        "formatted": "$425"
      },
      "rateType": "bestAvailable",
      "freebies": null,
      "taxEstimated": false,
      "instantBooking": true,
      "privateDeal": false
    }
  ],
  "usualPrice": {
    "amount": 419,
    "currency": "USD",
    "formatted": "$419"
  },
  "checkedAt": "2026-12-16T13:20:23.662639+00:00"
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/hotels/price/)._

Docs: https://www.ktemia.com/docs/api/hotels/price/
