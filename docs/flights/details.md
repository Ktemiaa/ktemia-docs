# Retrieve flight details

> Canonical, always current: [ktemia.com/docs/api/flights/details/](https://www.ktemia.com/docs/api/flights/details/). This repository is generated from it.


Expand one itinerary into every fare, with a URL that opens the seller’s booking page. Code in cURL, Python, Node, Go, Java, Ruby, and PHP.

Base URL: https://api.ktemia.com
Authentication: send header `X-API-Key` on every request.

`GET /flights/details`

Expand one itinerary into every fare, each with a booking link.

Query parameters are `token` and `resultId`. You do not send the route, dates, cabin, or sort again. This call usually answers in 3–4 seconds and includes a booking link for each fare.

## What the price includes

`price` is per traveller and `totalPrice` is for the whole party, both for the whole trip. Both include taxes and the airline’s mandatory fees, so they are the fare the seller quotes.

Bags are only in the price when the search sent `bags`; otherwise read `bagFees` for what each bag costs on this fare. Seats, and any payment or service fee a seller adds at its own checkout, are not included, so the seller’s final total can be a little higher.

## The booking link

`bookingOptions[].providerUrl` is a Ktemia link that opens the seller’s own booking page for this fare. Send the traveller to it unchanged: it resolves the seller at the moment of the click and answers a `302` to their site, with the trip filled in.

Resolving on click rather than up front is what lets every fare carry a link. An itinerary can have thirty sellers, and fetching all of their pages while building this response meant most came back empty; one fetch per click means none do.

A link is valid for one hour, the same as the search token that produced it. After that, or if the fare has gone, opening it returns `410 BOOKING_LINK_EXPIRED` instead of a redirect — search again for a current price and a fresh link.

## Read more

Why details hands off to the seller instead of booking: [GDS vs booking engine vs a search API](https://www.ktemia.com/blog/search-api-vs-gds-booking-engine/). Connecting search to an agent in Cursor or Claude: [flights MCP](https://www.ktemia.com/blog/flights-mcp/).

## Query parameters

- `token` (string, required): Any token of the search that produced the flight - the original `searchToken` or a later `nextToken`.
- `resultId` (string, required): The `id` of a flight from `/flights/results` for this same token.

## Response fields

- `resultId` (string, required): The `id` you asked about.
- `tripInfo` (object, optional): Classification of the trip.
  - `tripType` (string, optional): `oneWay`, `roundTrip`, or `multiCity`.
  - `isDomestic` (boolean, optional): True when every airport is in the same country.
  - `isMultiAirport` (boolean, optional): True when a city pair uses more than one airport.
- `legs` (array of objects, optional): Same shape as on the flight object.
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
- `bookingOptions` (array of objects, optional): Every fare class on this itinerary, each with a booking link.
  - `providerCode` (string, optional): IATA code of the seller.
  - `providerUrl` (string, optional): Link that opens the seller’s own booking page for this fare. Send the traveller to it unchanged; it redirects to the seller. Valid for one hour.
  - `providerDomain` (string, optional): Host the seller books on, for example `www.jetblue.com`. `null` when it is not known before the link is opened.
  - `price` (number, optional): Per-person fare in the country’s native currency. Includes taxes and mandatory carrier fees; see `bagFees` for bags.
  - `currency` (string, optional): ISO 4217 code of that country’s native currency.
  - `formattedPrice` (string, optional): Per-person fare, formatted.
  - `totalPrice` (number, optional): Fare for the whole party, taxes and mandatory fees included. Optional extras and any seller checkout fee are not.
  - `formattedTotalPrice` (string, optional): Whole-party fare, formatted.
  - `bagFees` (object, optional): Carry-on and checked-bag policy for this fare.
    - `carryOn` (object, optional): Carry-on policy for this fare.
      - `status` (string, optional): `included`, `fee`, or `unavailable`.
      - `price` (number, optional): Fee amount when status is `fee`.
      - `label` (string, optional): Short display label.
    - `checked` (object, optional): Checked-bag fees.
      - `firstBag` (object, optional): First checked bag: `status` and `price`.
      - `secondBag` (object, optional): Second checked bag: `status` and `price`.
    - `disclosures` (array of strings, optional): Carrier-written size or weight notes.
    - `policy` (array of objects, optional): Structured bag types with dimension restrictions.
  - `segmentFares` (array of objects, optional): Cabin and onboard amenities per segment.
    - `cabin` (string, optional): Cabin of this segment: `economy`, `premiumEconomy`, `business`, or `first`.
    - `quality` (array of objects, optional): Amenity rows. `type` is one of `aircraft`, `wifi`, `entertainment`, `power`, `seat`, `food`.
  - `badges` (array of strings, optional): Highlights such as `direct` or `freeCancellation`.
- `fareFamilies` (array of objects, optional): Named branded fares with amenity matrices.
  - `id` (string, optional): Carrier fare-family code.
  - `name` (string, optional): Display name, e.g. `Main Base`.
  - `cabin` (string, optional): `economy`, `premiumEconomy`, `business`, or `first`.
  - `price` (number, optional): Starting fare for this family.
  - `formattedPrice` (string, optional): Same fare, formatted.
  - `amenities` (array of objects, optional): `type` is camelCase (`carryOnBag`, `checkedBag`, `seatSelection`, …). `restriction` is `included`, `fee`, or `unavailable`.
- `airlines` (object, optional): Map of airline code to `{ name, feePageUrl }`.
- `airports` (object, optional): Map of airport code to `{ name, city, cityCode, utcOffsetHours }`.
- `providers` (object, optional): Map of provider code to `{ name, type }`.

## Example: One-way itinerary

`GET /flights/details` → 200

Request:

```json
{
  "token": "eyJwIjoxLCJzIjoiOWVhMWU5MjNlYzY4NDMyOWFjYmFiMjc0ZDU1ZWIyOTIiLCJ2IjoxfQ",
  "resultId": "2ec157ee2988b649968d860fb7885445"
}
```

Response:

```json
{
  "resultId": "2ec157ee2988b649968d860fb7885445",
  "tripInfo": {
    "tripType": "oneWay",
    "isDomestic": true,
    "isMultiAirport": false
  },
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
      "providerUrl": "https://api.ktemia.com/flights/book?…",
      "providerDomain": null,
      "price": 174,
      "currency": "USD",
      "formattedPrice": "$174",
      "totalPrice": 174,
      "formattedTotalPrice": "$174",
      "bagFees": {
        "carryOn": {
          "status": "included",
          "price": 0,
          "label": "Included"
        },
        "checked": {
          "firstBag": {
            "status": "fee",
            "price": 67
          },
          "secondBag": {
            "status": "fee",
            "price": 149
          }
        },
        "disclosures": [
          "Up to 62in total"
        ],
        "policy": [
          {
            "type": "personalItem",
            "restrictions": {
              "dimensions": "Up to 16 x 12 x 7in"
            }
          },
          {
            "type": "carryOn",
            "restrictions": {
              "dimensions": "Up to 21 x 13 x 8in"
            }
          },
          {
            "type": "checked",
            "restrictions": {
              "dimensions": "Up to 62in total"
            }
          }
        ]
      },
      "segmentFares": [
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Airbus A318/A319/A320/A321 (Narrow-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            }
          ]
        }
      ],
      "badges": [
        "freeCancellation"
      ]
    },
    {
      "providerCode": "CHEAPOAIR",
      "providerUrl": "https://api.ktemia.com/flights/book?…",
      "providerDomain": "www.cheapoair.com",
      "price": 179,
      "currency": "USD",
      "formattedPrice": "$179",
      "totalPrice": 179,
      "formattedTotalPrice": "$179",
      "bagFees": {
        "carryOn": {
          "status": "included",
          "price": 0,
          "label": "Included"
        },
        "checked": {
          "firstBag": {
            "status": "fee",
            "price": 70
          },
          "secondBag": {
            "status": "fee",
            "price": 85
          }
        },
        "disclosures": [
          "Up to 50lbs per bag",
          "Up to 62in total"
        ],
        "policy": [
          {
            "type": "personalItem",
            "restrictions": {
              "dimensions": "Up to 16 x 12 x 7in"
            }
          },
          {
            "type": "carryOn",
            "restrictions": {
              "dimensions": "Up to 21 x 13 x 8in"
            }
          },
          {
            "type": "checked",
            "restrictions": {
              "weight": "Up to 50lbs per bag"
            }
          }
        ]
      },
      "segmentFares": [
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Airbus A318/A319/A320/A321 (Narrow-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            }
          ]
        }
      ],
      "badges": [
        "freeCancellation"
      ]
    },
    {
      "providerCode": "EXPEDIAAIR",
      "providerUrl": "https://api.ktemia.com/flights/book?…",
      "providerDomain": "www.expedia.com",
      "price": 179,
      "currency": "USD",
      "formattedPrice": "$179",
      "totalPrice": 179,
      "formattedTotalPrice": "$179",
      "bagFees": {
        "carryOn": {
          "status": "included",
          "price": 0,
          "label": "Included"
        },
        "checked": {
          "firstBag": {
            "status": "unknown",
            "price": null
          },
          "secondBag": {
            "status": "unknown",
            "price": null
          }
        },
        "disclosures": [
          "Up to 62in total"
        ],
        "policy": [
          {
            "type": "personalItem",
            "restrictions": {
              "dimensions": "Up to 16 x 12 x 7in"
            }
          },
          {
            "type": "carryOn",
            "restrictions": {
              "dimensions": "Up to 21 x 13 x 8in"
            }
          },
          {
            "type": "checked",
            "restrictions": {
              "dimensions": "Up to 62in total"
            }
          }
        ]
      },
      "segmentFares": [
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Airbus A318/A319/A320/A321 (Narrow-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            }
          ]
        }
      ],
      "badges": [
        "freeCancellation"
      ]
    }
  ],
  "fareFamilies": [
    {
      "id": "DN",
      "name": "Main Base",
      "cabin": "economy",
      "price": 174,
      "formattedPrice": "$174",
      "amenities": [
        {
          "type": "carryOnBag",
          "restriction": "included",
          "prices": {
            "firstBag": 0
          }
        },
        {
          "type": "checkedBag",
          "restriction": "fee",
          "prices": {
            "firstBag": 67,
            "secondBag": 149
          }
        },
        {
          "type": "seatSelection",
          "restriction": "fee",
          "prices": null
        }
      ]
    },
    {
      "id": "AN",
      "name": "Main",
      "cabin": "economy",
      "price": 234,
      "formattedPrice": "$234",
      "amenities": [
        {
          "type": "carryOnBag",
          "restriction": "included",
          "prices": {
            "firstBag": 0
          }
        },
        {
          "type": "checkedBag",
          "restriction": "fee",
          "prices": null
        },
        {
          "type": "seatSelection",
          "restriction": "included",
          "prices": null
        }
      ]
    },
    {
      "id": "GR",
      "name": "Main Flex",
      "cabin": "economy",
      "price": 316,
      "formattedPrice": "$316",
      "amenities": [
        {
          "type": "carryOnBag",
          "restriction": "included",
          "prices": {
            "firstBag": 0
          }
        },
        {
          "type": "checkedBag",
          "restriction": "fee",
          "prices": null
        },
        {
          "type": "seatSelection",
          "restriction": "included",
          "prices": null
        }
      ]
    }
  ],
  "airports": {
    "LAX": {
      "name": "Los Angeles",
      "city": "Los Angeles",
      "cityCode": "LAX",
      "utcOffsetHours": -8
    },
    "JFK": {
      "name": "John F Kennedy Intl",
      "city": "New York",
      "cityCode": "NYC",
      "utcOffsetHours": -5
    }
  },
  "airlines": {
    "B6": {
      "name": "JetBlue",
      "feePageUrl": "https://www.jetblue.com/at-the-airport/baggage-information"
    }
  },
  "providers": {
    "CHEAPFLIGHTSFARES": {
      "name": "Cheapflightsfares",
      "type": "7.5"
    },
    "JETABROAD": {
      "name": "Jetabroad",
      "type": "7.0"
    },
    "JUSTFLYCA": {
      "name": "Justfly.com",
      "type": "10.0"
    },
    "B6": {
      "name": "JetBlue",
      "type": "Airline"
    },
    "PRICELINEFLIGHTS": {
      "name": "Priceline",
      "type": "6.5"
    },
    "SUPERAIR": {
      "name": "Super.com",
      "type": "8.0"
    },
    "CHEAPOAIR": {
      "name": "CheapOair",
      "type": "10.0"
    },
    "FLIGHTHUB": {
      "name": "FlightHub",
      "type": "10.0"
    },
    "TRAVELOCITYAIR": {
      "name": "Travelocity",
      "type": "7.5"
    },
    "EXPEDIAAIR": {
      "name": "Expedia",
      "type": "6.5"
    },
    "ORBITZAIR": {
      "name": "Orbitz",
      "type": "7.5"
    }
  }
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/flights/details/)._

## Example: Round-trip itinerary

`GET /flights/details` → 200

Request:

```json
{
  "token": "eyJwIjoxLCJzIjoiYzE2YzBkMWUzZTBjNDE4Njg4Njk2NzlmMjUzNzYyYmQiLCJ2IjoxfQ",
  "resultId": "b6ab729adf9b9f1855b812aab7984ea2"
}
```

Response:

```json
{
  "resultId": "b6ab729adf9b9f1855b812aab7984ea2",
  "tripInfo": {
    "tripType": "roundTrip",
    "isDomestic": false,
    "isMultiAirport": false
  },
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
      "providerCode": "CHEAPFLIGHTSFARES",
      "providerUrl": "https://api.ktemia.com/flights/book?…",
      "providerDomain": null,
      "price": 647,
      "currency": "USD",
      "formattedPrice": "$647",
      "totalPrice": 1293,
      "formattedTotalPrice": "$1,293",
      "bagFees": {
        "carryOn": {
          "status": "included",
          "price": 0,
          "label": "Included"
        },
        "checked": {
          "firstBag": {
            "status": "unknown",
            "price": null
          },
          "secondBag": {
            "status": "unknown",
            "price": null
          }
        },
        "disclosures": [
          "Up to 35 x 29 x 16in"
        ],
        "policy": [
          {
            "type": "personalItem",
            "restrictions": {
              "dimensions": "Up to 15 x 11 x 5in"
            }
          },
          {
            "type": "carryOn",
            "restrictions": {
              "dimensions": "Up to 22 x 17 x 9in"
            }
          },
          {
            "type": "checked",
            "restrictions": {
              "dimensions": "Up to 35 x 29 x 16in"
            }
          }
        ]
      },
      "segmentFares": [
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Embraer 175 (Narrow-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            }
          ]
        },
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Boeing 777 (Wide-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            },
            {
              "type": "redEye",
              "label": "Overnight flight (red-eye)"
            }
          ]
        },
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Boeing 777 (Wide-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            }
          ]
        }
      ],
      "badges": [
        "freeCancellation"
      ]
    },
    {
      "providerCode": "JUSTFLYCA",
      "providerUrl": "https://api.ktemia.com/flights/book?…",
      "providerDomain": null,
      "price": 693,
      "currency": "USD",
      "formattedPrice": "$693",
      "totalPrice": 1386,
      "formattedTotalPrice": "$1,386",
      "bagFees": {
        "carryOn": {
          "status": "included",
          "price": 0,
          "label": "Included"
        },
        "checked": {
          "firstBag": {
            "status": "fee",
            "price": 158
          },
          "secondBag": {
            "status": "unknown",
            "price": null
          }
        },
        "disclosures": [
          "Up to 50lbs per bag",
          "Up to 35 x 29 x 16in"
        ],
        "policy": [
          {
            "type": "personalItem",
            "restrictions": {
              "dimensions": "Up to 15 x 11 x 5in"
            }
          },
          {
            "type": "carryOn",
            "restrictions": {
              "dimensions": "Up to 22 x 17 x 9in"
            }
          },
          {
            "type": "checked",
            "restrictions": {
              "weight": "Up to 50lbs per bag"
            }
          }
        ]
      },
      "segmentFares": [
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Embraer 175 (Narrow-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            }
          ]
        },
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Boeing 777 (Wide-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            },
            {
              "type": "redEye",
              "label": "Overnight flight (red-eye)"
            }
          ]
        },
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Boeing 777 (Wide-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            }
          ]
        }
      ],
      "badges": [
        "freeCancellation"
      ]
    },
    {
      "providerCode": "FLIGHTHUB",
      "providerUrl": "https://api.ktemia.com/flights/book?…",
      "providerDomain": "www.flighthub.com",
      "price": 693,
      "currency": "USD",
      "formattedPrice": "$693",
      "totalPrice": 1386,
      "formattedTotalPrice": "$1,386",
      "bagFees": {
        "carryOn": {
          "status": "included",
          "price": 0,
          "label": "Included"
        },
        "checked": {
          "firstBag": {
            "status": "fee",
            "price": 158
          },
          "secondBag": {
            "status": "unknown",
            "price": null
          }
        },
        "disclosures": [
          "Up to 50lbs per bag",
          "Up to 35 x 29 x 16in"
        ],
        "policy": [
          {
            "type": "personalItem",
            "restrictions": {
              "dimensions": "Up to 15 x 11 x 5in"
            }
          },
          {
            "type": "carryOn",
            "restrictions": {
              "dimensions": "Up to 22 x 17 x 9in"
            }
          },
          {
            "type": "checked",
            "restrictions": {
              "weight": "Up to 50lbs per bag"
            }
          }
        ]
      },
      "segmentFares": [
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Embraer 175 (Narrow-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            }
          ]
        },
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Boeing 777 (Wide-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            },
            {
              "type": "redEye",
              "label": "Overnight flight (red-eye)"
            }
          ]
        },
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Boeing 777 (Wide-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            }
          ]
        }
      ],
      "badges": [
        "freeCancellation"
      ]
    }
  ],
  "fareFamilies": [
    {
      "id": "NOBAG",
      "name": "Basic Economy",
      "cabin": "economy",
      "price": 647,
      "formattedPrice": "$647",
      "amenities": [
        {
          "type": "carryOnBag",
          "restriction": "included",
          "prices": {
            "firstBag": 0
          }
        },
        {
          "type": "checkedBag",
          "restriction": "fee",
          "prices": null
        },
        {
          "type": "seatSelection",
          "restriction": "fee",
          "prices": null
        }
      ]
    }
  ],
  "airports": {
    "BNA": {
      "name": "Nashville Intl",
      "city": "Nashville",
      "cityCode": "BNA"
    },
    "LHR": {
      "name": "Heathrow",
      "city": "London",
      "cityCode": "LON",
      "utcOffsetHours": 0
    },
    "JFK": {
      "name": "John F Kennedy Intl",
      "city": "New York",
      "cityCode": "NYC",
      "utcOffsetHours": -5
    }
  },
  "airlines": {
    "BA": {
      "name": "British Airways",
      "feePageUrl": "https://www.britishairways.com/en-gb/information/baggage-essentials"
    }
  },
  "providers": {
    "CHEAPFLIGHTSFARES": {
      "name": "Cheapflightsfares",
      "type": "7.5"
    },
    "JUSTFLYCA": {
      "name": "Justfly.com",
      "type": "10.0"
    },
    "OVAGO": {
      "name": "Ovago",
      "type": "10.0"
    },
    "BCLASS": {
      "name": "BusinessClass",
      "type": "9.0"
    },
    "FLIGHTHUB": {
      "name": "FlightHub",
      "type": "10.0"
    },
    "GURUFARE": {
      "name": "Gurufare",
      "type": "10.0"
    }
  }
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/flights/details/)._

## Example: Multi-city itinerary

`GET /flights/details` → 200

Request:

```json
{
  "token": "eyJwIjoxLCJzIjoiY2M0MjkwYWQ1ZGY4NDJiMjg5NDE5YTdiOTcyOGQ4YmQiLCJ2IjoxfQ",
  "resultId": "2803841466bbda8a3476dad86890eb77"
}
```

Response:

```json
{
  "resultId": "2803841466bbda8a3476dad86890eb77",
  "tripInfo": {
    "tripType": "multiCity",
    "isDomestic": true,
    "isMultiAirport": false
  },
  "legs": [
    {
      "departure": "2027-01-06T07:00:00",
      "arrival": "2027-01-06T10:23:00",
      "duration": 383,
      "stops": 0,
      "segments": [
        {
          "airline": "DL",
          "flightNumber": "742",
          "origin": "JFK",
          "destination": "LAX",
          "departure": "2027-01-06T07:00:00",
          "arrival": "2027-01-06T10:23:00",
          "duration": 383,
          "aircraft": "Airbus A330-900neo"
        }
      ]
    },
    {
      "departure": "2027-01-09T13:30:00",
      "arrival": "2027-01-09T14:59:00",
      "duration": 89,
      "stops": 0,
      "segments": [
        {
          "airline": "DL",
          "flightNumber": "849",
          "origin": "LAX",
          "destination": "SFO",
          "departure": "2027-01-09T13:30:00",
          "arrival": "2027-01-09T14:59:00",
          "duration": 89,
          "aircraft": "Boeing 737-900"
        }
      ]
    }
  ],
  "bookingOptions": [
    {
      "providerCode": "DL",
      "providerUrl": "https://api.ktemia.com/flights/book?…",
      "providerDomain": "www.delta.com",
      "price": 297,
      "currency": "USD",
      "formattedPrice": "$297",
      "totalPrice": 297,
      "formattedTotalPrice": "$297",
      "bagFees": {
        "policy": [
          {
            "type": "personalItem",
            "restrictions": {}
          },
          {
            "type": "carryOn",
            "restrictions": {
              "dimensions": "Up to 22 x 13 x 9in"
            }
          },
          {
            "type": "checked",
            "restrictions": {
              "weight": "Up to 50lbs per bag"
            }
          }
        ]
      },
      "segmentFares": [
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Airbus A330-900neo (Wide-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            }
          ]
        },
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Boeing 737-900 (Narrow-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            }
          ]
        }
      ],
      "badges": [
        "direct",
        "freeCancellation"
      ]
    },
    {
      "providerCode": "DL",
      "providerUrl": "https://api.ktemia.com/flights/book?…",
      "providerDomain": "www.delta.com",
      "price": 397,
      "currency": "USD",
      "formattedPrice": "$397",
      "totalPrice": 397,
      "formattedTotalPrice": "$397",
      "bagFees": {
        "policy": [
          {
            "type": "personalItem",
            "restrictions": {}
          },
          {
            "type": "carryOn",
            "restrictions": {
              "dimensions": "Up to 22 x 13 x 9in"
            }
          },
          {
            "type": "checked",
            "restrictions": {
              "weight": "Up to 50lbs per bag"
            }
          }
        ]
      },
      "segmentFares": [
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Airbus A330-900neo (Wide-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            }
          ]
        },
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Boeing 737-900 (Narrow-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            }
          ]
        }
      ],
      "badges": [
        "direct",
        "freeCancellation"
      ]
    },
    {
      "providerCode": "DL",
      "providerUrl": "https://api.ktemia.com/flights/book?…",
      "providerDomain": "www.delta.com",
      "price": 407,
      "currency": "USD",
      "formattedPrice": "$407",
      "totalPrice": 407,
      "formattedTotalPrice": "$407",
      "bagFees": {
        "policy": [
          {
            "type": "personalItem",
            "restrictions": {}
          },
          {
            "type": "carryOn",
            "restrictions": {
              "dimensions": "Up to 22 x 13 x 9in"
            }
          },
          {
            "type": "checked",
            "restrictions": {
              "weight": "Up to 50lbs per bag"
            }
          }
        ]
      },
      "segmentFares": [
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Airbus A330-900neo (Wide-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            }
          ]
        },
        {
          "cabin": "economy",
          "quality": [
            {
              "type": "aircraft",
              "label": "Boeing 737-900 (Narrow-body jet)"
            },
            {
              "type": "wifi",
              "label": "Wi-Fi available"
            }
          ]
        }
      ],
      "badges": [
        "direct",
        "freeCancellation"
      ]
    }
  ],
  "fareFamilies": [
    {
      "id": "BASICECON",
      "name": "Delta Main Basic",
      "cabin": "economy",
      "price": 297,
      "formattedPrice": "$297",
      "amenities": [
        {
          "type": "carryOnBag",
          "restriction": "included",
          "prices": {
            "firstBag": 0
          }
        },
        {
          "type": "checkedBag",
          "restriction": "fee",
          "prices": null
        },
        {
          "type": "seatSelection",
          "restriction": "unavailable",
          "prices": null
        }
      ]
    },
    {
      "id": "MAINCABIN",
      "name": "Delta Main Classic",
      "cabin": "economy",
      "price": 397,
      "formattedPrice": "$397",
      "amenities": [
        {
          "type": "carryOnBag",
          "restriction": "included",
          "prices": {
            "firstBag": 0
          }
        },
        {
          "type": "checkedBag",
          "restriction": "fee",
          "prices": null
        },
        {
          "type": "seatSelection",
          "restriction": "included",
          "prices": null
        }
      ]
    },
    {
      "id": "COMFTBASIC",
      "name": "Delta Comfort Basic",
      "cabin": "economy",
      "price": 407,
      "formattedPrice": "$407",
      "amenities": [
        {
          "type": "carryOnBag",
          "restriction": "included",
          "prices": {
            "firstBag": 0
          }
        },
        {
          "type": "checkedBag",
          "restriction": "fee",
          "prices": null
        },
        {
          "type": "seatSelection",
          "restriction": "unavailable",
          "prices": null
        }
      ]
    }
  ],
  "airports": {
    "LAX": {
      "name": "Los Angeles",
      "city": "Los Angeles",
      "cityCode": "LAX",
      "utcOffsetHours": -8
    },
    "SFO": {
      "name": "San Francisco",
      "city": "San Francisco",
      "cityCode": "SFO",
      "utcOffsetHours": -8
    },
    "JFK": {
      "name": "John F Kennedy Intl",
      "city": "New York",
      "cityCode": "NYC",
      "utcOffsetHours": -5
    }
  },
  "airlines": {
    "DL": {
      "name": "Delta",
      "feePageUrl": "https://www.delta.com/content/www/en_US/traveling-with-us/baggage/before-your-trip.html"
    }
  },
  "providers": {
    "DL": {
      "name": "Delta",
      "type": "Airline"
    }
  }
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/flights/details/)._

## Skill

Claude Code, Cursor, and Codex can search with the Ktemia skills: `flight-search`, `car-search`, and `hotel-search`.
https://github.com/Ktemiaa/ktemia-skills

Install in Claude Code:

```
/plugin marketplace add Ktemiaa/ktemia-skills
/plugin install ktemia@ktemia
```

Set `KTEMIA_API_KEY` in the environment. The flight skill looks up airport codes, asks when a name matches several cities, and returns each seller’s booking link. It does not book tickets. Do not guess origin, destination, or dates.

Docs: https://www.ktemia.com/docs/api/flights/details/
