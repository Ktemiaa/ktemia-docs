# Search flights

> Canonical, always current: [ktemia.com/docs/api/flights/search/](https://www.ktemia.com/docs/api/flights/search/). This repository is generated from it.


Start a flight search: one-way, round trip, or multi-city. Returns a token, not results. Code in cURL, Python, Node, Go, Java, Ruby, and PHP.

Base URL: https://api.ktemia.com
Authentication: send header `X-API-Key` on every request.

`POST /flights/search`

Start a search. Returns a token, not results.

This call returns a `searchToken`. It does not return flights. A domestic one-way usually answers in 2–5 seconds; a long-haul can take longer.

## Country and currency

Send `country` to pick the market. Prices come back in that country’s native currency. `GB` returns GBP, `DE` returns EUR, `US` returns USD. Omit `country` and the market is the US, so prices are USD.

There is no `currency` field on this call. Sending one is rejected. You cannot ask for US prices in GBP, or UK prices in USD - the country decides the currency.

## One-way, round trip, multi-city

Send `origin`, `destination`, and `departureDate` for a one-way. Add `returnDate` for a round trip. Send `legs` instead for multi-city. Mixing the two forms answers `400 TRIP_CONFLICT`. A `legs` array of length 1 answers `400 TOO_FEW_LEGS` - use the flat form.

Origin and destination are codes, not names. Look them up with [Search airports](https://www.ktemia.com/docs/api/flights/airports/) and send `code`. A code with `allAirports` true (`NYC`, `LON`) covers every airport in that city. Origin and destination on a single leg must differ.

## When there is nothing to page

If there are no flights, the call returns `404 NO_RESULTS` and no token. Schedules are usually published under a year ahead, so a date further out is the usual cause.

## Prices with bags

Send `bags` with how many bags each traveller brings, for example `"bags": {"checked": 1}` for one checked bag each. Every `price` and `totalPrice` in the results then includes those bag fees: `price` per traveller, `totalPrice` for the whole party, both for the whole trip, so a round trip covers both directions.

In a live search on 3 December 2026, Oslo–Barcelona round trip for two adults in the Norwegian market, one seller’s fare on the same Norwegian flights went from 2,053 to 3,451 NOK per person with one checked bag, and `totalPrice` from 4,106 to 6,902 NOK. That 1,398 NOK difference is the same amount `bagFees.checked.firstBag` reports for that seller in details.

Sellers that do not publish their bag fees are left out of a bag search, so it returns fewer results than the same search without bags. The booking link still opens the seller’s page for the fare: travellers add the bags on the seller’s site before paying.

## Flights from one airline

Send `airlines` with 2-letter IATA codes, for example `["UA"]` for United. Every itinerary in the results then uses only those airlines. Find a code with [Search airlines](https://www.ktemia.com/docs/api/flights/airlines/), or pick an airline on [Providers](https://www.ktemia.com/providers/#airlines) to open this page with the filter already in the examples.

## Read more

What a flight search API does, and what it does not: [flight search API](https://www.ktemia.com/blog/flight-search-api/). Moving from another provider: [Kiwi Tequila API](https://www.ktemia.com/blog/kiwi-tequila-api/), [Amadeus API vs Skyscanner API](https://www.ktemia.com/blog/amadeus-api-vs-skyscanner-api/), and why there is no [Google Flights API](https://www.ktemia.com/blog/google-flights-api/). Every flight API you can get a key for, compared: [best flight and travel APIs in 2026](https://www.ktemia.com/blog/best-travel-api/). Claude Code skill: [Ktemiaa/ktemia-skills](https://github.com/Ktemiaa/ktemia-skills).

## Body parameters

- `origin` (string, optional): IATA airport or city code, 3 or 4 letters. Required for a one-way or round trip. Do not send it together with legs. Look the code up with [Search airports](https://www.ktemia.com/docs/api/flights/airports/) and send `code` from that response.
- `destination` (string, optional): IATA airport or city code. Required when origin is set, and it must be different from origin. Look the code up with [Search airports](https://www.ktemia.com/docs/api/flights/airports/) and send `code` from that response.
- `departureDate` (string, optional): Outbound date, YYYY-MM-DD. Required when origin is set. Cannot be in the past. Schedules are usually published under a year ahead.
- `returnDate` (string, optional): Return date, YYYY-MM-DD. Sending it makes the search a round trip. Cannot be before departureDate. Omit it for a one-way.
- `legs` (array of objects, optional): Multi-city trip. Send 2 to 6 legs, in travel order. Do not send origin, destination, departureDate, or returnDate in the same request. One leg is not enough - use the flat fields for a one-way.
  - `origin` (string, required): IATA airport or city code, 3 or 4 letters. Look the code up with [Search airports](https://www.ktemia.com/docs/api/flights/airports/). Airport codes such as JFK and city codes such as NYC are both accepted.
  - `destination` (string, required): IATA airport or city code. Must be different from origin on this same leg. Look the code up with [Search airports](https://www.ktemia.com/docs/api/flights/airports/).
  - `date` (string, required): Departure date for this leg, YYYY-MM-DD. Cannot be in the past, and cannot be earlier than the previous leg.
- `cabin` (string, optional): Which cabin to search. Defaults to economy.
  - `economy` - Default. Results can include every cabin.
  - `premiumEconomy` - Only premium economy fares.
  - `business` - Only business fares.
  - `first` - Only first fares.
- `passengers` (object, optional): How many travellers of each fare type. Defaults to one adult. The counts added together must be at least 1 and at most 9.
  - `adults` (integer, optional): Ages 12 and over. Defaults to 1. Each count is 0–9, and all counts together must be at least 1 and at most 9. Count seniors, students and youths here.
  - `children` (integer, optional): Ages 2–11. Defaults to 0. Count an infant in their own seat here.
  - `infantsOnLap` (integer, optional): Under 2, on an adult’s lap. Defaults to 0. Cannot be higher than adults.
- `maxStops` (integer, optional): Most stops allowed on each leg, counted per leg: on a round trip with `maxStops: 1`, the outbound and the return each have at most one stop. Omit it to allow any number of stops.
  - `0` - Nonstop only, every leg.
  - `1` - At most one stop on each leg.
  - `2` - At most two stops on each leg.
  - `3` - At most three stops on each leg.
- `airlines` (array of strings, optional): IATA airline codes to keep, 2 characters each, for example ["B6", "DL"]. Look a name up with [Search airlines](https://www.ktemia.com/docs/api/flights/airlines/) and send `code`. Send 1 to 20 codes. Every itinerary in the results uses only these airlines. Omit it to allow any airline.
- `alliances` (array of strings, optional): Alliances to keep. Send one or more. Every itinerary in the results belongs to one of them.
  - `oneworld` - oneworld carriers only.
  - `skyteam` - SkyTeam carriers only.
  - `starAlliance` - Star Alliance carriers only.
- `maxPrice` (integer, optional): Highest per-person fare to return, as a whole number in the country’s native currency. Minimum is 1. Omit it for no price cap.
- `bags` (object, optional): Bags each traveller brings. When set, `price` and `totalPrice` include those bag fees, per traveller, for the whole trip. Sellers that do not publish bag fees are left out, so expect fewer results. Omit it for the bare fare. See [Prices with bags](#bags).
  - `checked` (integer, optional): Checked bags per traveller, 0 to 2. Defaults to 0.
  - `carryOn` (integer, optional): Carry-on bags per traveller, 0 or 1. Defaults to 0.
- `sortBy` (string, optional): How to order the results. Defaults to bestValue.
  - `bestValue` - Default. Recommended order.
  - `price` - By fare.
  - `duration` - By total travel time.
  - `departure` - By departure time.
  - `arrival` - By arrival time.
- `sortOrder` (string, optional): Direction for sortBy. Defaults to asc.
  - `asc` - Default. Lowest price, shortest time, or earliest time first.
  - `desc` - The other direction.
- `country` (string, optional): ISO 3166-1 alpha-2 market. Prices come back in that country’s native currency - GB returns GBP, DE returns EUR, US returns USD. There is no separate currency field; sending `currency` is rejected. Omit country for US. Any other value is rejected.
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

- `searchToken` (string, required): Opaque handle for this search. Pass it to `/flights/results` for page 1, and to `/flights/details` with a flight `id`. Valid for 60 minutes.
- `expiresIn` (integer, required): Seconds remaining until the token expires, starting at `3600`.

## Example: One-way

`POST /flights/search` → 200

Request:

```json
{
  "origin": "JFK",
  "destination": "LAX",
  "departureDate": "2027-01-06",
  "returnDate": null,
  "legs": null,
  "cabin": "economy",
  "passengers": {
    "adults": 1,
    "children": 0,
    "infantsOnLap": 0
  },
  "maxStops": null,
  "airlines": null,
  "alliances": null,
  "maxPrice": null,
  "bags": null,
  "sortBy": "bestValue",
  "sortOrder": "asc",
  "country": null
}
```

Response:

```json
{
  "searchToken": "eyJwIjoxLCJzIjoiOWVhMWU5MjNlYzY4NDMyOWFjYmFiMjc0ZDU1ZWIyOTIiLCJ2IjoxfQ",
  "expiresIn": 3600
}
```

## Example: Round trip

`POST /flights/search` → 200

Request:

```json
{
  "origin": "JFK",
  "destination": "LHR",
  "departureDate": "2027-01-06",
  "returnDate": "2027-01-13",
  "legs": null,
  "cabin": "economy",
  "passengers": {
    "adults": 2,
    "children": 0,
    "infantsOnLap": 0
  },
  "maxStops": null,
  "airlines": null,
  "alliances": null,
  "maxPrice": null,
  "bags": null,
  "sortBy": "bestValue",
  "sortOrder": "asc",
  "country": null
}
```

Response:

```json
{
  "searchToken": "eyJwIjoxLCJzIjoiYzE2YzBkMWUzZTBjNDE4Njg4Njk2NzlmMjUzNzYyYmQiLCJ2IjoxfQ",
  "expiresIn": 3600
}
```

## Example: Multi-city

`POST /flights/search` → 200

Request:

```json
{
  "origin": null,
  "destination": null,
  "departureDate": null,
  "returnDate": null,
  "legs": [
    {
      "origin": "JFK",
      "destination": "LAX",
      "date": "2027-01-06"
    },
    {
      "origin": "LAX",
      "destination": "SFO",
      "date": "2027-01-09"
    }
  ],
  "cabin": "economy",
  "passengers": {
    "adults": 1,
    "children": 0,
    "infantsOnLap": 0
  },
  "maxStops": null,
  "airlines": null,
  "alliances": null,
  "maxPrice": null,
  "bags": null,
  "sortBy": "bestValue",
  "sortOrder": "asc",
  "country": null
}
```

Response:

```json
{
  "searchToken": "eyJwIjoxLCJzIjoiY2M0MjkwYWQ1ZGY4NDJiMjg5NDE5YTdiOTcyOGQ4YmQiLCJ2IjoxfQ",
  "expiresIn": 3600
}
```

## Skill

Claude Code, Cursor, and Codex can search with the Ktemia skills: `flight-search`, `car-search`, and `hotel-search`.
https://github.com/Ktemiaa/ktemia-skills

Install in Claude Code:

```
/plugin marketplace add Ktemiaa/ktemia-skills
/plugin install ktemia@ktemia
```

Set `KTEMIA_API_KEY` in the environment. The flight skill looks up airport codes, asks when a name matches several cities, and returns each seller’s booking link. It does not book tickets. Do not guess origin, destination, or dates.

Docs: https://www.ktemia.com/docs/api/flights/search/
