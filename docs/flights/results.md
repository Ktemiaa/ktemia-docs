# List results

> Canonical, always current: [ktemia.com/docs/api/flights/results/](https://www.ktemia.com/docs/api/flights/results/). This repository is generated from it.


Fetch a page of flight data for a search: 20 itineraries, a nextToken, an exact total. Code in cURL, Python, Node, Go, Java, Ruby, and PHP.

Base URL: https://api.ktemia.com
Authentication: send header `X-API-Key` on every request.

`GET /flights/results`

Read a page of a search identified by its token.

Pass the `searchToken` from `/flights/search` as the `token` query parameter to get page 1. Each response that has another page includes `nextToken`. This call usually answers in 1–2 seconds.

## What is in a page

`flights` is at most 20 itineraries. `availableFilters` describes this search; every `value` in it is a valid input on a new `/flights/search`. `providers` maps the seller codes on this page to display names.

The `id` on a flight is what `/flights/details` wants as `resultId`. Keep the token - details needs it too.

## Read more

Why one search lists several providers for the same flight: [flight aggregator API](https://www.ktemia.com/blog/flight-aggregator-api/). How far apart those prices can be: [we compared 1,703 flights across 57 booking sites](https://www.ktemia.com/blog/flight-price-spread/).

## Query parameters

- `token` (string, required): A `searchToken` from `/flights/search` for page 1, or a `nextToken` from the previous page. There is no page number to set.

## Response fields

- `flights` (array of objects, required): Up to 20 itineraries.
  - `id` (string, required): Opaque identifier of this itinerary. Pass it as `resultId` to `/flights/details`.
  - `legs` (array of objects, optional): One entry per takeoff-to-landing journey. A one-way has one, a round trip two, a multi-city one per `legs` item you sent.
    - `departure` (string, optional): Local departure time of the first segment.
    - `arrival` (string, optional): Local arrival time of the last segment.
    - `duration` (integer, optional): Total elapsed time in minutes, including layovers.
    - `stops` (integer, optional): Number of stops. `0` is nonstop.
    - `segments` (array of objects, optional): The individual flights that make up this leg.
      - `airline` (string, optional): IATA airline code, e.g. `B6`.
      - `flightNumber` (string, optional): Airline flight number without the carrier prefix repeated, e.g. `723`.
      - `origin` (string, optional): Departure airport for this segment.
      - `destination` (string, optional): Arrival airport for this segment.
      - `departure` (string, optional): Local departure time, ISO-8601 without a zone, e.g. `2026-12-03T13:59:00`.
      - `arrival` (string, optional): Local arrival time, same format.
      - `duration` (integer, optional): Block time in minutes.
      - `aircraft` (string, optional): Aircraft name when the carrier publishes one.
  - `bookingOptions` (array of objects, optional): Fares on this itinerary. Details expands each option with a booking link, bags, and cabin amenities.
    - `providerCode` (string, optional): IATA code of the selling airline or agency.
    - `price` (number, optional): Displayed fare in the country’s native currency, per person unless noted. Includes taxes and mandatory carrier fees; excludes optional extras such as bags (unless you sent `bags`), seat selection, and any payment or service fee the seller adds at checkout.
    - `currency` (string, optional): ISO 4217 code of that country’s native currency.
    - `formattedPrice` (string, optional): Same fare, already formatted for display.
    - `totalPrice` (number, optional): Fare for the whole party, with the same inclusions as `price`: taxes and mandatory fees are in, optional extras are not.
    - `formattedTotalPrice` (string, optional): Whole-party fare, formatted.
    - `isDirect` (boolean, optional): True when this option is sold by the operating carrier.
    - `isFreeCancellation` (boolean, optional): True when the fare can be cancelled without a fee.
  - `totalProviders` (integer, optional): How many sellers offered this itinerary.
  - `isBest` (boolean, optional): True when this is the recommended option.
  - `isCheapest` (boolean, optional): True when this is the lowest fare on the page.
- `page` (integer, required): 1-based page number for the token you sent.
- `hasMore` (boolean, required): True when another page exists.
- `expiresIn` (integer, required): Seconds remaining on this search.
- `totalResults` (integer, optional): How many itineraries this search contains.
- `nextToken` (string, optional): Present when `hasMore` is true. Send it as `token` on the next `/flights/results` call.
- `availableFilters` (object, optional): Facets of this result set. Each `value` is a valid input on a new `/flights/search`.
  - `price` (object, optional): Observed price range of the search, in the country’s native currency.
    - `min` (number, optional): Lowest fare.
    - `max` (number, optional): Highest fare.
    - `average` (number, optional): Mean fare.
    - `currency` (string, optional): ISO 4217 code of the country’s native currency.
  - `stops` (array of objects, optional): `value` is `0`, `1`, or `2` (`2` counts itineraries with two or more stops on a leg). Send it back as `maxStops`.
    - `value` (string or integer, optional): The value to send back on a new search. For airlines this is the IATA code; for cabins it is `economy` / `premiumEconomy` / `business` / `first`; for alliances it is `oneworld` / `skyteam` / `starAlliance`.
    - `label` (string, optional): Display name.
    - `minPrice` (number, optional): Cheapest fare in this bucket, or `null` if none.
    - `count` (integer, optional): How many itineraries fall in this bucket.
  - `cabins` (array of objects, optional): Feed `value` back as `cabin`.
    - `value` (string or integer, optional): The value to send back on a new search. For airlines this is the IATA code; for cabins it is `economy` / `premiumEconomy` / `business` / `first`; for alliances it is `oneworld` / `skyteam` / `starAlliance`.
    - `label` (string, optional): Display name.
    - `minPrice` (number, optional): Cheapest fare in this bucket, or `null` if none.
    - `count` (integer, optional): How many itineraries fall in this bucket.
  - `airlines` (array of objects, optional): Feed `value` back as `airlines`.
    - `value` (string or integer, optional): The value to send back on a new search. For airlines this is the IATA code; for cabins it is `economy` / `premiumEconomy` / `business` / `first`; for alliances it is `oneworld` / `skyteam` / `starAlliance`.
    - `label` (string, optional): Display name.
    - `minPrice` (number, optional): Cheapest fare in this bucket, or `null` if none.
    - `count` (integer, optional): How many itineraries fall in this bucket.
  - `alliances` (array of objects, optional): Feed `value` back as `alliances`.
    - `value` (string or integer, optional): The value to send back on a new search. For airlines this is the IATA code; for cabins it is `economy` / `premiumEconomy` / `business` / `first`; for alliances it is `oneworld` / `skyteam` / `starAlliance`.
    - `label` (string, optional): Display name.
    - `minPrice` (number, optional): Cheapest fare in this bucket, or `null` if none.
    - `count` (integer, optional): How many itineraries fall in this bucket.
- `providers` (object, optional): Map of provider code to `{ name }` for the sellers on this page.

## Example: Page 1

`GET /flights/results` → 200

Request:

```json
{
  "token": "eyJwIjoxLCJzIjoiOWVhMWU5MjNlYzY4NDMyOWFjYmFiMjc0ZDU1ZWIyOTIiLCJ2IjoxfQ"
}
```

Response:

```json
{
  "flights": [
    {
      "id": "2ec157ee2988b649968d860fb7885445",
      "legs": [
        {
          "departure": "2027-01-06T07:00:00",
          "arrival": "2027-01-06T10:25:00",
          "duration": 385,
          "stops": 0,
          "segments": [
            {
              "airline": "B6",
              "flightNumber": "523",
              "origin": "JFK",
              "destination": "LAX",
              "departure": "2027-01-06T07:00:00",
              "arrival": "2027-01-06T10:25:00",
              "duration": 385,
              "aircraft": "Airbus A318/A319/A320/A321"
            }
          ]
        }
      ],
      "bookingOptions": [
        {
          "providerCode": "CHEAPFLIGHTSFARES",
          "price": 174,
          "currency": "USD",
          "formattedPrice": "$174",
          "totalPrice": 174,
          "formattedTotalPrice": "$174",
          "isDirect": false,
          "isFreeCancellation": true
        },
        {
          "providerCode": "GTTWHISKY",
          "price": 179,
          "currency": "USD",
          "formattedPrice": "$179",
          "totalPrice": 179,
          "formattedTotalPrice": "$179",
          "isDirect": false,
          "isFreeCancellation": true
        },
        {
          "providerCode": "CHEAPOAIR",
          "price": 179,
          "currency": "USD",
          "formattedPrice": "$179",
          "totalPrice": 179,
          "formattedTotalPrice": "$179",
          "isDirect": false,
          "isFreeCancellation": true
        }
      ],
      "totalProviders": 12,
      "isBest": true,
      "isCheapest": false
    },
    {
      "id": "f3117ec8fdb49dd1f1953a52c43832d4",
      "legs": [
        {
          "departure": "2027-01-06T08:05:00",
          "arrival": "2027-01-06T11:30:00",
          "duration": 385,
          "stops": 0,
          "segments": [
            {
              "airline": "AA",
              "flightNumber": "33",
              "origin": "JFK",
              "destination": "LAX",
              "departure": "2027-01-06T08:05:00",
              "arrival": "2027-01-06T11:30:00",
              "duration": 385,
              "aircraft": "Airbus A320"
            }
          ]
        }
      ],
      "bookingOptions": [
        {
          "providerCode": "AA",
          "price": 179,
          "currency": "USD",
          "formattedPrice": "$179",
          "totalPrice": 179,
          "formattedTotalPrice": "$179",
          "isDirect": true,
          "isFreeCancellation": true
        },
        {
          "providerCode": "AA",
          "price": 234,
          "currency": "USD",
          "formattedPrice": "$234",
          "totalPrice": 234,
          "formattedTotalPrice": "$234",
          "isDirect": true,
          "isFreeCancellation": true
        },
        {
          "providerCode": "AA",
          "price": 330,
          "currency": "USD",
          "formattedPrice": "$330",
          "totalPrice": 330,
          "formattedTotalPrice": "$330",
          "isDirect": true,
          "isFreeCancellation": true
        }
      ],
      "totalProviders": 1,
      "isBest": false,
      "isCheapest": false
    },
    {
      "id": "e0c3148f3137aed0dac7903dcb0eaff0",
      "legs": [
        {
          "departure": "2027-01-06T06:00:00",
          "arrival": "2027-01-06T09:22:00",
          "duration": 382,
          "stops": 0,
          "segments": [
            {
              "airline": "B6",
              "flightNumber": "123",
              "origin": "JFK",
              "destination": "LAX",
              "departure": "2027-01-06T06:00:00",
              "arrival": "2027-01-06T09:22:00",
              "duration": 382,
              "aircraft": "Airbus A321neo"
            }
          ]
        }
      ],
      "bookingOptions": [
        {
          "providerCode": "CHEAPFLIGHTSFARES",
          "price": 174,
          "currency": "USD",
          "formattedPrice": "$174",
          "totalPrice": 174,
          "formattedTotalPrice": "$174",
          "isDirect": false,
          "isFreeCancellation": true
        },
        {
          "providerCode": "GTTWHISKY",
          "price": 179,
          "currency": "USD",
          "formattedPrice": "$179",
          "totalPrice": 179,
          "formattedTotalPrice": "$179",
          "isDirect": false,
          "isFreeCancellation": true
        },
        {
          "providerCode": "CHEAPOAIR",
          "price": 179,
          "currency": "USD",
          "formattedPrice": "$179",
          "totalPrice": 179,
          "formattedTotalPrice": "$179",
          "isDirect": false,
          "isFreeCancellation": true
        }
      ],
      "totalProviders": 12,
      "isBest": false,
      "isCheapest": true
    }
  ],
  "page": 1,
  "hasMore": true,
  "expiresIn": 3598,
  "totalResults": 135,
  "nextToken": "eyJwIjoyLCJzIjoiOWVhMWU5MjNlYzY4NDMyOWFjYmFiMjc0ZDU1ZWIyOTIiLCJ2IjoxfQ",
  "availableFilters": {
    "price": {
      "min": 159,
      "max": 2391,
      "average": 446,
      "currency": "USD"
    },
    "stops": [
      {
        "value": 0,
        "label": "Nonstop",
        "minPrice": 174,
        "count": 26
      },
      {
        "value": 1,
        "label": "1 stop",
        "minPrice": 189,
        "count": 77
      },
      {
        "value": 2,
        "label": "2+ stops",
        "minPrice": 252,
        "count": 32
      }
    ],
    "cabins": [
      {
        "value": "economy",
        "label": "Economy",
        "minPrice": 174,
        "count": 135
      },
      {
        "value": "premiumEconomy",
        "label": "Premium Economy",
        "minPrice": 375,
        "count": 15
      },
      {
        "value": "business",
        "label": "Business",
        "minPrice": 685,
        "count": 27
      }
    ],
    "airlines": [
      {
        "value": "EI",
        "label": "Aer Lingus",
        "minPrice": null,
        "count": 6
      },
      {
        "value": "AM",
        "label": "Aeromexico",
        "minPrice": null,
        "count": 0
      },
      {
        "value": "AS",
        "label": "Alaska Airlines",
        "minPrice": 194,
        "count": 46
      }
    ],
    "alliances": [
      {
        "value": "oneworld",
        "label": "oneworld",
        "minPrice": 179,
        "count": 75
      },
      {
        "value": "skyteam",
        "label": "SkyTeam",
        "minPrice": 219,
        "count": 27
      },
      {
        "value": "starAlliance",
        "label": "Star Alliance",
        "minPrice": null,
        "count": 11
      }
    ]
  },
  "providers": {
    "AA": {
      "name": "American Airlines"
    },
    "JETABROAD": {
      "name": "Jetabroad"
    },
    "JUSTFLYCA": {
      "name": "Justfly.com"
    },
    "SUPERAIR": {
      "name": "Super.com"
    },
    "CHEAPOAIR": {
      "name": "CheapOair"
    },
    "DL": {
      "name": "Delta"
    },
    "TRAVELOCITYAIR": {
      "name": "Travelocity"
    },
    "AIRTICKETS24DOTCOM": {
      "name": "Mytrip"
    },
    "ORBITZAIR": {
      "name": "Orbitz"
    },
    "CHEAPFLIGHTSFARES": {
      "name": "Cheapflightsfares"
    },
    "AS": {
      "name": "Alaska Airlines"
    },
    "B6": {
      "name": "JetBlue"
    },
    "PRICELINEFLIGHTS": {
      "name": "Priceline"
    },
    "FLIGHTHUB": {
      "name": "FlightHub"
    },
    "EXPEDIAAIR": {
      "name": "Expedia"
    }
  }
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/flights/results/)._

## Example: Page 2

`GET /flights/results` → 200

Request:

```json
{
  "token": "eyJwIjoyLCJzIjoiOWVhMWU5MjNlYzY4NDMyOWFjYmFiMjc0ZDU1ZWIyOTIiLCJ2IjoxfQ"
}
```

Response:

```json
{
  "flights": [
    {
      "id": "b9b4dbd7c0de78bdd4aca9db17204622",
      "legs": [
        {
          "departure": "2027-01-06T06:47:00",
          "arrival": "2027-01-06T12:12:00",
          "duration": 505,
          "stops": 1,
          "segments": [
            {
              "airline": "AA",
              "flightNumber": "1487",
              "origin": "JFK",
              "destination": "PHX",
              "departure": "2027-01-06T06:47:00",
              "arrival": "2027-01-06T10:29:00",
              "duration": 342,
              "aircraft": "Airbus A320"
            },
            {
              "airline": "AA",
              "flightNumber": "2439",
              "origin": "PHX",
              "destination": "LAX",
              "departure": "2027-01-06T11:33:00",
              "arrival": "2027-01-06T12:12:00",
              "duration": 99,
              "aircraft": "Airbus A321"
            }
          ]
        }
      ],
      "bookingOptions": [
        {
          "providerCode": "AA",
          "price": 189,
          "currency": "USD",
          "formattedPrice": "$189",
          "totalPrice": 189,
          "formattedTotalPrice": "$189",
          "isDirect": true,
          "isFreeCancellation": true
        },
        {
          "providerCode": "AA",
          "price": 244,
          "currency": "USD",
          "formattedPrice": "$244",
          "totalPrice": 244,
          "formattedTotalPrice": "$244",
          "isDirect": true,
          "isFreeCancellation": true
        },
        {
          "providerCode": "AA",
          "price": 340,
          "currency": "USD",
          "formattedPrice": "$340",
          "totalPrice": 340,
          "formattedTotalPrice": "$340",
          "isDirect": true,
          "isFreeCancellation": true
        }
      ],
      "totalProviders": 1,
      "isBest": false,
      "isCheapest": false
    },
    {
      "id": "1ed587dccea171ae60cfcf2e95f76218",
      "legs": [
        {
          "departure": "2027-01-06T11:29:00",
          "arrival": "2027-01-06T14:56:00",
          "duration": 387,
          "stops": 0,
          "segments": [
            {
              "airline": "AA",
              "flightNumber": "3",
              "origin": "JFK",
              "destination": "LAX",
              "departure": "2027-01-06T11:29:00",
              "arrival": "2027-01-06T14:56:00",
              "duration": 387,
              "aircraft": "Airbus A320"
            }
          ]
        }
      ],
      "bookingOptions": [
        {
          "providerCode": "AA",
          "price": 339,
          "currency": "USD",
          "formattedPrice": "$339",
          "totalPrice": 339,
          "formattedTotalPrice": "$339",
          "isDirect": true,
          "isFreeCancellation": true
        },
        {
          "providerCode": "AA",
          "price": 394,
          "currency": "USD",
          "formattedPrice": "$394",
          "totalPrice": 394,
          "formattedTotalPrice": "$394",
          "isDirect": true,
          "isFreeCancellation": true
        },
        {
          "providerCode": "AA",
          "price": 490,
          "currency": "USD",
          "formattedPrice": "$490",
          "totalPrice": 490,
          "formattedTotalPrice": "$490",
          "isDirect": true,
          "isFreeCancellation": true
        }
      ],
      "totalProviders": 1,
      "isBest": false,
      "isCheapest": false
    },
    {
      "id": "62d93b564c767810c949361ecfad85fd",
      "legs": [
        {
          "departure": "2027-01-06T10:00:00",
          "arrival": "2027-01-06T16:44:00",
          "duration": 584,
          "stops": 1,
          "segments": [
            {
              "airline": "AA",
              "flightNumber": "1245",
              "origin": "JFK",
              "destination": "DFW",
              "departure": "2027-01-06T10:00:00",
              "arrival": "2027-01-06T13:22:00",
              "duration": 262,
              "aircraft": "Airbus A321"
            },
            {
              "airline": "AA",
              "flightNumber": "1247",
              "origin": "DFW",
              "destination": "LAX",
              "departure": "2027-01-06T15:17:00",
              "arrival": "2027-01-06T16:44:00",
              "duration": 207,
              "aircraft": "Airbus A321"
            }
          ]
        }
      ],
      "bookingOptions": [
        {
          "providerCode": "AA",
          "price": 189,
          "currency": "USD",
          "formattedPrice": "$189",
          "totalPrice": 189,
          "formattedTotalPrice": "$189",
          "isDirect": true,
          "isFreeCancellation": true
        },
        {
          "providerCode": "AA",
          "price": 244,
          "currency": "USD",
          "formattedPrice": "$244",
          "totalPrice": 244,
          "formattedTotalPrice": "$244",
          "isDirect": true,
          "isFreeCancellation": true
        },
        {
          "providerCode": "AA",
          "price": 340,
          "currency": "USD",
          "formattedPrice": "$340",
          "totalPrice": 340,
          "formattedTotalPrice": "$340",
          "isDirect": true,
          "isFreeCancellation": true
        }
      ],
      "totalProviders": 1,
      "isBest": false,
      "isCheapest": false
    }
  ],
  "page": 2,
  "hasMore": true,
  "expiresIn": 3597,
  "totalResults": 135,
  "nextToken": "eyJwIjozLCJzIjoiOWVhMWU5MjNlYzY4NDMyOWFjYmFiMjc0ZDU1ZWIyOTIiLCJ2IjoxfQ",
  "availableFilters": {
    "price": {
      "min": 159,
      "max": 2391,
      "average": 446,
      "currency": "USD"
    },
    "stops": [
      {
        "value": 0,
        "label": "Nonstop",
        "minPrice": 174,
        "count": 26
      },
      {
        "value": 1,
        "label": "1 stop",
        "minPrice": 189,
        "count": 77
      },
      {
        "value": 2,
        "label": "2+ stops",
        "minPrice": 252,
        "count": 32
      }
    ],
    "cabins": [
      {
        "value": "economy",
        "label": "Economy",
        "minPrice": 174,
        "count": 135
      },
      {
        "value": "premiumEconomy",
        "label": "Premium Economy",
        "minPrice": 375,
        "count": 15
      },
      {
        "value": "business",
        "label": "Business",
        "minPrice": 685,
        "count": 27
      }
    ],
    "airlines": [
      {
        "value": "EI",
        "label": "Aer Lingus",
        "minPrice": null,
        "count": 6
      },
      {
        "value": "AM",
        "label": "Aeromexico",
        "minPrice": null,
        "count": 0
      },
      {
        "value": "AS",
        "label": "Alaska Airlines",
        "minPrice": 194,
        "count": 46
      }
    ],
    "alliances": [
      {
        "value": "oneworld",
        "label": "oneworld",
        "minPrice": 179,
        "count": 75
      },
      {
        "value": "skyteam",
        "label": "SkyTeam",
        "minPrice": 219,
        "count": 27
      },
      {
        "value": "starAlliance",
        "label": "Star Alliance",
        "minPrice": null,
        "count": 11
      }
    ]
  },
  "providers": {
    "CHEAPFLIGHTSFARES": {
      "name": "Cheapflightsfares"
    },
    "AA": {
      "name": "American Airlines"
    },
    "JETABROAD": {
      "name": "Jetabroad"
    },
    "B6": {
      "name": "JetBlue"
    },
    "PRICELINEFLIGHTS": {
      "name": "Priceline"
    },
    "SUPERAIR": {
      "name": "Super.com"
    },
    "CHEAPOAIR": {
      "name": "CheapOair"
    },
    "DL": {
      "name": "Delta"
    },
    "TRAVELOCITYAIR": {
      "name": "Travelocity"
    },
    "EXPEDIAAIR": {
      "name": "Expedia"
    },
    "ORBITZAIR": {
      "name": "Orbitz"
    }
  }
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/flights/results/)._

## Example: Round trip, page 1

`GET /flights/results` → 200

Request:

```json
{
  "token": "eyJwIjoxLCJzIjoiYzE2YzBkMWUzZTBjNDE4Njg4Njk2NzlmMjUzNzYyYmQiLCJ2IjoxfQ"
}
```

Response:

```json
{
  "flights": [
    {
      "id": "a2925fc12bd0c751dd994fcded9af26a",
      "legs": [
        {
          "departure": "2027-01-06T08:00:00",
          "arrival": "2027-01-06T20:10:00",
          "duration": 430,
          "stops": 0,
          "segments": [
            {
              "airline": "AF",
              "flightNumber": "9656",
              "origin": "JFK",
              "destination": "LHR",
              "departure": "2027-01-06T08:00:00",
              "arrival": "2027-01-06T20:10:00",
              "duration": 430,
              "aircraft": "Airbus A330-900neo"
            }
          ]
        },
        {
          "departure": "2027-01-13T15:50:00",
          "arrival": "2027-01-13T19:10:00",
          "duration": 500,
          "stops": 0,
          "segments": [
            {
              "airline": "AF",
              "flightNumber": "6758",
              "origin": "LHR",
              "destination": "JFK",
              "departure": "2027-01-13T15:50:00",
              "arrival": "2027-01-13T19:10:00",
              "duration": 500,
              "aircraft": "Airbus A330-900neo"
            }
          ]
        }
      ],
      "bookingOptions": [
        {
          "providerCode": "AF",
          "price": 663,
          "currency": "USD",
          "formattedPrice": "$663",
          "totalPrice": 1325,
          "formattedTotalPrice": "$1,325",
          "isDirect": true,
          "isFreeCancellation": true
        },
        {
          "providerCode": "AF",
          "price": 903,
          "currency": "USD",
          "formattedPrice": "$903",
          "totalPrice": 1805,
          "formattedTotalPrice": "$1,805",
          "isDirect": true,
          "isFreeCancellation": true
        },
        {
          "providerCode": "AF",
          "price": 1303,
          "currency": "USD",
          "formattedPrice": "$1,303",
          "totalPrice": 2605,
          "formattedTotalPrice": "$2,605",
          "isDirect": true,
          "isFreeCancellation": true
        }
      ],
      "totalProviders": 1,
      "isBest": true,
      "isCheapest": false
    },
    {
      "id": "b6ab729adf9b9f1855b812aab7984ea2",
      "legs": [
        {
          "departure": "2027-01-06T14:53:00",
          "arrival": "2027-01-07T08:50:00",
          "duration": 777,
          "stops": 1,
          "segments": [
            {
              "airline": "BA",
              "flightNumber": "6647",
              "origin": "JFK",
              "destination": "BNA",
              "departure": "2027-01-06T14:53:00",
              "arrival": "2027-01-06T16:44:00",
              "duration": 171,
              "aircraft": "Embraer 175"
            },
            {
              "airline": "BA",
              "flightNumber": "222",
              "origin": "BNA",
              "destination": "LHR",
              "departure": "2027-01-06T18:40:00",
              "arrival": "2027-01-07T08:50:00",
              "duration": 490,
              "aircraft": "Boeing 777"
            }
          ]
        },
        {
          "departure": "2027-01-13T08:20:00",
          "arrival": "2027-01-13T11:20:00",
          "duration": 480,
          "stops": 0,
          "segments": [
            {
              "airline": "BA",
              "flightNumber": "117",
              "origin": "LHR",
              "destination": "JFK",
              "departure": "2027-01-13T08:20:00",
              "arrival": "2027-01-13T11:20:00",
              "duration": 480,
              "aircraft": "Boeing 777"
            }
          ]
        }
      ],
      "bookingOptions": [
        {
          "providerCode": "CHEAPFLIGHTSFARESWHISKY",
          "price": 647,
          "currency": "USD",
          "formattedPrice": "$647",
          "totalPrice": 1293,
          "formattedTotalPrice": "$1,293",
          "isDirect": false,
          "isFreeCancellation": true
        },
        {
          "providerCode": "CHEAPFLIGHTSFARES",
          "price": 647,
          "currency": "USD",
          "formattedPrice": "$647",
          "totalPrice": 1293,
          "formattedTotalPrice": "$1,293",
          "isDirect": false,
          "isFreeCancellation": true
        },
        {
          "providerCode": "JUSTFLYCA",
          "price": 693,
          "currency": "USD",
          "formattedPrice": "$693",
          "totalPrice": 1386,
          "formattedTotalPrice": "$1,386",
          "isDirect": false,
          "isFreeCancellation": true
        }
      ],
      "totalProviders": 4,
      "isBest": false,
      "isCheapest": true
    },
    {
      "id": "b65f64447cc9a5aecd8ab4d5dfb7f4ba",
      "legs": [
        {
          "departure": "2027-01-06T08:00:00",
          "arrival": "2027-01-06T20:10:00",
          "duration": 430,
          "stops": 0,
          "segments": [
            {
              "airline": "VS",
              "flightNumber": "26",
              "origin": "JFK",
              "destination": "LHR",
              "departure": "2027-01-06T08:00:00",
              "arrival": "2027-01-06T20:10:00",
              "duration": 430,
              "aircraft": "Airbus A330"
            }
          ]
        },
        {
          "departure": "2027-01-13T15:50:00",
          "arrival": "2027-01-13T19:10:00",
          "duration": 500,
          "stops": 0,
          "segments": [
            {
              "airline": "VS",
              "flightNumber": "9",
              "origin": "LHR",
              "destination": "JFK",
              "departure": "2027-01-13T15:50:00",
              "arrival": "2027-01-13T19:10:00",
              "duration": 500,
              "aircraft": "Airbus A330"
            }
          ]
        }
      ],
      "bookingOptions": [
        {
          "providerCode": "VS",
          "price": 663,
          "currency": "USD",
          "formattedPrice": "$663",
          "totalPrice": 1325,
          "formattedTotalPrice": "$1,325",
          "isDirect": true,
          "isFreeCancellation": true
        },
        {
          "providerCode": "VS",
          "price": 903,
          "currency": "USD",
          "formattedPrice": "$903",
          "totalPrice": 1805,
          "formattedTotalPrice": "$1,805",
          "isDirect": true,
          "isFreeCancellation": true
        },
        {
          "providerCode": "VS",
          "price": 1013,
          "currency": "USD",
          "formattedPrice": "$1,013",
          "totalPrice": 2025,
          "formattedTotalPrice": "$2,025",
          "isDirect": true,
          "isFreeCancellation": true
        }
      ],
      "totalProviders": 1,
      "isBest": false,
      "isCheapest": false
    }
  ],
  "page": 1,
  "hasMore": true,
  "expiresIn": 3597,
  "totalResults": 2092,
  "nextToken": "eyJwIjoyLCJzIjoiYzE2YzBkMWUzZTBjNDE4Njg4Njk2NzlmMjUzNzYyYmQiLCJ2IjoxfQ",
  "availableFilters": {
    "price": {
      "min": 539,
      "max": 13844,
      "average": 1389,
      "currency": "USD"
    },
    "stops": [
      {
        "value": 0,
        "label": "Nonstop",
        "minPrice": 663,
        "count": 1890
      },
      {
        "value": 1,
        "label": "1 stop",
        "minPrice": 703,
        "count": 949
      },
      {
        "value": 2,
        "label": "2+ stops",
        "minPrice": null,
        "count": 3
      }
    ],
    "cabins": [
      {
        "value": "economy",
        "label": "Economy",
        "minPrice": 647,
        "count": 2012
      },
      {
        "value": "premiumEconomy",
        "label": "Premium Economy",
        "minPrice": 2021,
        "count": 347
      },
      {
        "value": "business",
        "label": "Business",
        "minPrice": 2419,
        "count": 485
      }
    ],
    "airlines": [
      {
        "value": "EI",
        "label": "Aer Lingus",
        "minPrice": 838,
        "count": 219
      },
      {
        "value": "AM",
        "label": "Aeromexico",
        "minPrice": null,
        "count": 7
      },
      {
        "value": "AC",
        "label": "Air Canada",
        "minPrice": null,
        "count": 40
      }
    ],
    "alliances": [
      {
        "value": "oneworld",
        "label": "oneworld",
        "minPrice": 647,
        "count": 1029
      },
      {
        "value": "skyteam",
        "label": "SkyTeam",
        "minPrice": 650,
        "count": 674
      },
      {
        "value": "starAlliance",
        "label": "Star Alliance",
        "minPrice": 703,
        "count": 37
      }
    ]
  },
  "providers": {
    "KL": {
      "name": "KLM"
    },
    "JUSTFLYCA": {
      "name": "Justfly.com"
    },
    "OVAGO": {
      "name": "Ovago"
    },
    "AF": {
      "name": "Air France"
    },
    "BCLASS": {
      "name": "BusinessClass"
    },
    "DL": {
      "name": "Delta"
    },
    "GLOBEHUNTERS": {
      "name": "Globehunters"
    },
    "CHEAPFLIGHTSFARES": {
      "name": "Cheapflightsfares"
    },
    "FLIGHTHUB": {
      "name": "FlightHub"
    },
    "VS": {
      "name": "Virgin Atlantic"
    },
    "GURUFARE": {
      "name": "Gurufare"
    }
  }
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/flights/results/)._

## Example: Multi-city, page 1

`GET /flights/results` → 200

Request:

```json
{
  "token": "eyJwIjoxLCJzIjoiY2M0MjkwYWQ1ZGY4NDJiMjg5NDE5YTdiOTcyOGQ4YmQiLCJ2IjoxfQ"
}
```

Response:

```json
{
  "flights": [
    {
      "id": "d833100786f5b51dd33c42242e419ebahf",
      "legs": [
        {
          "departure": "2027-01-06T07:00:00",
          "arrival": "2027-01-06T10:25:00",
          "duration": 385,
          "stops": 0,
          "segments": [
            {
              "airline": "B6",
              "flightNumber": "523",
              "origin": "JFK",
              "destination": "LAX",
              "departure": "2027-01-06T07:00:00",
              "arrival": "2027-01-06T10:25:00",
              "duration": 385,
              "aircraft": "Airbus A318/A319/A320/A321"
            }
          ]
        },
        {
          "departure": "2027-01-09T10:27:00",
          "arrival": "2027-01-09T12:04:00",
          "duration": 97,
          "stops": 0,
          "segments": [
            {
              "airline": "F9",
              "flightNumber": "2857",
              "origin": "LAX",
              "destination": "SFO",
              "departure": "2027-01-09T10:27:00",
              "arrival": "2027-01-09T12:04:00",
              "duration": 97,
              "aircraft": "Airbus A321-100/200"
            }
          ]
        }
      ],
      "bookingOptions": [
        {
          "providerCode": "splitbookingow",
          "price": 223,
          "currency": "USD",
          "formattedPrice": "$223",
          "totalPrice": 223,
          "formattedTotalPrice": "$223",
          "isDirect": false,
          "isFreeCancellation": false
        }
      ],
      "totalProviders": 0,
      "isBest": true,
      "isCheapest": false
    },
    {
      "id": "7a381034a6db55cf8838252904592b0f",
      "legs": [
        {
          "departure": "2027-01-06T08:05:00",
          "arrival": "2027-01-06T11:30:00",
          "duration": 385,
          "stops": 0,
          "segments": [
            {
              "airline": "AA",
              "flightNumber": "33",
              "origin": "JFK",
              "destination": "LAX",
              "departure": "2027-01-06T08:05:00",
              "arrival": "2027-01-06T11:30:00",
              "duration": 385,
              "aircraft": "Airbus A321neo"
            }
          ]
        },
        {
          "departure": "2027-01-09T19:55:00",
          "arrival": "2027-01-09T21:27:00",
          "duration": 92,
          "stops": 0,
          "segments": [
            {
              "airline": "AA",
              "flightNumber": "1758",
              "origin": "LAX",
              "destination": "SFO",
              "departure": "2027-01-09T19:55:00",
              "arrival": "2027-01-09T21:27:00",
              "duration": 92,
              "aircraft": "Airbus A321neo"
            }
          ]
        }
      ],
      "bookingOptions": [
        {
          "providerCode": "AA",
          "price": 257,
          "currency": "USD",
          "formattedPrice": "$257",
          "totalPrice": 257,
          "formattedTotalPrice": "$257",
          "isDirect": true,
          "isFreeCancellation": true
        },
        {
          "providerCode": "AA",
          "price": 357,
          "currency": "USD",
          "formattedPrice": "$357",
          "totalPrice": 357,
          "formattedTotalPrice": "$357",
          "isDirect": true,
          "isFreeCancellation": true
        },
        {
          "providerCode": "AA",
          "price": 483,
          "currency": "USD",
          "formattedPrice": "$483",
          "totalPrice": 483,
          "formattedTotalPrice": "$483",
          "isDirect": true,
          "isFreeCancellation": true
        }
      ],
      "totalProviders": 1,
      "isBest": false,
      "isCheapest": false
    },
    {
      "id": "4bc73d89896e5d62238e2ee0b8ffb825",
      "legs": [
        {
          "departure": "2027-01-06T07:00:00",
          "arrival": "2027-01-06T10:29:00",
          "duration": 389,
          "stops": 0,
          "segments": [
            {
              "airline": "AA",
              "flightNumber": "171",
              "origin": "JFK",
              "destination": "LAX",
              "departure": "2027-01-06T07:00:00",
              "arrival": "2027-01-06T10:29:00",
              "duration": 389,
              "aircraft": "Airbus A321neo"
            }
          ]
        },
        {
          "departure": "2027-01-09T19:55:00",
          "arrival": "2027-01-09T21:27:00",
          "duration": 92,
          "stops": 0,
          "segments": [
            {
              "airline": "AA",
              "flightNumber": "1758",
              "origin": "LAX",
              "destination": "SFO",
              "departure": "2027-01-09T19:55:00",
              "arrival": "2027-01-09T21:27:00",
              "duration": 92,
              "aircraft": "Airbus A321neo"
            }
          ]
        }
      ],
      "bookingOptions": [
        {
          "providerCode": "AA",
          "price": 257,
          "currency": "USD",
          "formattedPrice": "$257",
          "totalPrice": 257,
          "formattedTotalPrice": "$257",
          "isDirect": true,
          "isFreeCancellation": true
        },
        {
          "providerCode": "AA",
          "price": 357,
          "currency": "USD",
          "formattedPrice": "$357",
          "totalPrice": 357,
          "formattedTotalPrice": "$357",
          "isDirect": true,
          "isFreeCancellation": true
        },
        {
          "providerCode": "AA",
          "price": 483,
          "currency": "USD",
          "formattedPrice": "$483",
          "totalPrice": 483,
          "formattedTotalPrice": "$483",
          "isDirect": true,
          "isFreeCancellation": true
        }
      ],
      "totalProviders": 1,
      "isBest": false,
      "isCheapest": false
    }
  ],
  "page": 1,
  "hasMore": true,
  "expiresIn": 3598,
  "totalResults": 737,
  "nextToken": "eyJwIjoyLCJzIjoiY2M0MjkwYWQ1ZGY4NDJiMjg5NDE5YTdiOTcyOGQ4YmQiLCJ2IjoxfQ",
  "availableFilters": {
    "price": {
      "min": 218,
      "max": 5327,
      "average": 889,
      "currency": "USD"
    },
    "stops": [
      {
        "value": 0,
        "label": "Nonstop",
        "minPrice": 223,
        "count": 634
      },
      {
        "value": 1,
        "label": "1 stop",
        "minPrice": 308,
        "count": 434
      },
      {
        "value": 2,
        "label": "2+ stops",
        "minPrice": null,
        "count": 86
      }
    ],
    "cabins": [
      {
        "value": "economy",
        "label": "Economy",
        "minPrice": 223,
        "count": 702
      },
      {
        "value": "premiumEconomy",
        "label": "Premium Economy",
        "minPrice": null,
        "count": 1
      },
      {
        "value": "business",
        "label": "Business",
        "minPrice": 1162,
        "count": 81
      }
    ],
    "airlines": [
      {
        "value": "AS",
        "label": "Alaska Airlines",
        "minPrice": 278,
        "count": 237
      },
      {
        "value": "AA",
        "label": "American Airlines",
        "minPrice": 257,
        "count": 200
      },
      {
        "value": "DL",
        "label": "Delta",
        "minPrice": 282,
        "count": 276
      }
    ],
    "alliances": [
      {
        "value": "oneworld",
        "label": "oneworld",
        "minPrice": 257,
        "count": 382
      },
      {
        "value": "skyteam",
        "label": "SkyTeam",
        "minPrice": 282,
        "count": 197
      },
      {
        "value": "starAlliance",
        "label": "Star Alliance",
        "minPrice": null,
        "count": 1
      }
    ]
  },
  "providers": {
    "AA": {
      "name": "American Airlines"
    },
    "splitbookingow": {
      "name": "split bookings"
    },
    "F9": {
      "name": "Frontier"
    },
    "DL": {
      "name": "Delta"
    },
    "ORBITZAIR": {
      "name": "Orbitz"
    }
  }
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/flights/results/)._

## Skill

Claude Code, Cursor, and Codex can search with the Ktemia skills: `flight-search`, `car-search`, and `hotel-search`.
https://github.com/Ktemiaa/ktemia-skills

Install in Claude Code:

```
/plugin marketplace add Ktemiaa/ktemia-skills
/plugin install ktemia@ktemia
```

Set `KTEMIA_API_KEY` in the environment. The flight skill looks up airport codes, asks when a name matches several cities, and returns each seller’s booking link. It does not book tickets. Do not guess origin, destination, or dates.

Docs: https://www.ktemia.com/docs/api/flights/results/
