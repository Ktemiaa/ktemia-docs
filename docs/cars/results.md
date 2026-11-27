# List results

> Canonical, always current: [ktemia.com/docs/api/cars/results/](https://www.ktemia.com/docs/api/cars/results/). This repository is generated from it.


Car rental API and rentals API results in Python, JavaScript, Go, Ruby, Java, and PHP. Fetch a page of 20 cars, a nextToken, and an exact total. cURL included.

Base URL: https://api.ktemia.com
Authentication: send header `X-API-Key` on every request.

`GET /cars/results`

Read a page of a search identified by its token.

Pass the `searchToken` from `/cars/search` as the `token` query parameter to get page 1. Each response that has another page includes `nextToken`. This call usually answers in 1–4 seconds.

## What is in a page

`cars` is at most 20 vehicles. `bookingOptions` lists each seller and price. `availableFilters` describes this search; `carClass`, `transmission`, booking-site ids (as `providers`), and agency ids (as `agencies`) can be sent on a new `/cars/search`. `providers` and `agencies` map the codes on this page to display names.

The `id` on a car is what `/cars/details` wants as `resultId`. Keep the token - details needs it too.

## Read more

Why one car lists several booking sites: [car rental aggregator API](https://www.ktemia.com/blog/car-rental-aggregator-api/).

## Query parameters

- `token` (string, required): A `searchToken` from `/cars/search` for page 1, or a `nextToken` from the previous page. There is no page number to set.

## Response fields

- `cars` (array of objects, required): Up to 20 cars.
  - `id` (string, required): Opaque identifier of this car. Pass it as `resultId` to `/cars/details`.
  - `car` (object, optional): The vehicle.
    - `name` (string, optional): Vehicle name as listed, for example `Nissan Versa`.
    - `class` (string, optional): Display class, for example `Compact` or `Intermediate SUV`.
    - `classGroups` (array of strings, optional): Groups this car belongs to, such as `small` or `suv`. Matches `carClass` on a new search.
    - `image` (string, optional): Image URL.
    - `passengers` (integer, optional): Seat count.
    - `bags` (integer, optional): Bag count.
    - `doors` (integer, optional): Door count.
    - `transmission` (string, optional): `automatic` or `manual`.
    - `airConditioning` (boolean, optional): True when the car has air conditioning.
    - `fuelType` (string, optional): Fuel label, for example `Gas` or `Fully electric`.
    - `sipCode` (string, optional): ACRISS / SIP code when the supplier publishes one.
  - `agency` (object, optional): The rental company that owns the car.
    - `code` (string, optional): Agency code.
    - `name` (string, optional): Display name, for example `Europcar`.
  - `pickup` (object, optional): The pickup desk.
    - `locationId` (string, optional): Desk id. Different from the city id you sent as `pickupLocation`.
    - `type` (string, optional): Desk type, for example `IN_TERMINAL` or `NON_AIRPORT`.
    - `isAirport` (boolean, optional): True when the desk is at an airport.
    - `airportCode` (string, optional): IATA airport code when `isAirport` is true.
    - `address` (string, optional): Street address when the supplier publishes one.
    - `city` (string, optional): City of the desk.
    - `country` (string, optional): ISO 3166-1 alpha-2 country code.
    - `distance` (string, optional): Distance from the city centre, already formatted.
    - `lat` (number, optional): Latitude.
    - `lng` (number, optional): Longitude.
    - `rating` (object, optional): Desk reviews.
      - `overall` (number, optional): Desk score on a 0–10 scale.
      - `label` (string, optional): Short label for the score, for example `good`.
      - `count` (integer, optional): How many reviews the score is based on.
      - `breakdowns` (array of objects, optional): Per-category scores when the supplier publishes them.
    - `operatingHours` (array of objects, optional): Opening hours. `open` and `close` are `HHMM` integers, for example `730` is 07:30.
  - `price` (object, optional): Lowest total price on this car.
    - `amount` (number, optional): Numeric amount in the country’s native currency.
    - `currency` (string, optional): ISO 4217 code of that country’s native currency.
    - `formatted` (string, optional): Same amount, already formatted for display.
  - `bestOption` (object, optional): The cheapest seller for this car. Details expands every seller.
    - `provider` (string, optional): Seller code of the cheapest option.
    - `price` (object, optional): Total price.
      - `amount` (number, optional): Numeric amount in the country’s native currency.
      - `currency` (string, optional): ISO 4217 code of that country’s native currency.
      - `formatted` (string, optional): Same amount, already formatted for display.
    - `perDay` (object, optional): Average daily price.
      - `amount` (number, optional): Numeric amount in the country’s native currency.
      - `currency` (string, optional): ISO 4217 code of that country’s native currency.
      - `formatted` (string, optional): Same amount, already formatted for display.
    - `paymentType` (string, optional): `PREPAY` or `PAY_AT_PICKUP`.
    - `freeCancellation` (boolean, optional): True when this option can be cancelled without a fee.
    - `mileage` (string, optional): Mileage allowance, already formatted.
    - `fuelPolicy` (string, optional): Fuel policy name, for example `full-to-full`.
  - `bookingOptions` (array of objects, optional): Sellers for this car. Details gives each one a `providerUrl`.
    - `provider` (string, optional): Seller code. `providers` on the page maps it to a display name.
    - `providerName` (string, optional): Display name of the seller.
    - `price` (object, optional): Total price for the hire.
      - `amount` (number, optional): Numeric amount in the country’s native currency.
      - `currency` (string, optional): ISO 4217 code of that country’s native currency.
      - `formatted` (string, optional): Same amount, already formatted for display.
    - `perDay` (object, optional): Average daily price.
      - `amount` (number, optional): Numeric amount in the country’s native currency.
      - `currency` (string, optional): ISO 4217 code of that country’s native currency.
      - `formatted` (string, optional): Same amount, already formatted for display.
    - `paymentType` (string, optional): `PREPAY` or `PAY_AT_PICKUP`.
    - `freeCancellation` (boolean, optional): True when this option can be cancelled without a fee.
  - `optionCount` (integer, optional): How many sellers offered this car.
  - `badges` (array of objects, optional): Highlights such as a discount label.
  - `discount` (object, optional): How this price compares with the class average, when published.
  - `viewRank` (integer, optional): Rank of this car in the search.
- `page` (integer, required): 1-based page number for the token you sent.
- `hasMore` (boolean, required): True when another page exists.
- `expiresIn` (integer, required): Seconds remaining on this search.
- `totalResults` (integer, optional): How many cars this search contains.
- `nextToken` (string, optional): Present when `hasMore` is true. Send it as `token` on the next `/cars/results` call.
- `availableFilters` (object, optional): Facets of this result set. `carClass`, `transmission`, `bookingSites` (as `providers`), and `agency` (as `agencies`) can be sent on a new `/cars/search`. The rest is for display.
  - `price` (object, optional): Observed price range of the search.
    - `min` (number, optional): Lowest total.
    - `max` (number, optional): Highest total.
    - `average` (object, optional): Mean total.
      - `amount` (number, optional): Numeric amount in the country’s native currency.
      - `currency` (string, optional): ISO 4217 code of that country’s native currency.
      - `formatted` (string, optional): Same amount, already formatted for display.
  - `carClass` (array of objects, optional): Vehicle classes. Send the matching public value as `carClass` on a new search (`small`, `medium`, `large`, `suv`, `van`, `pickup`, `luxury`, `convertible`).
    - `id` (string, optional): Value to send back. For `carClass` this is `SMALL`, `MEDIUM`, `LARGE`, `SUV`, `VAN`, `PICKUPTRUCK`, `LUXURY`, or `CONVERTIBLE`. For `transmission` it is `Automatic` or `Manual`. Public search accepts `carClass` as `small` / `suv` / … and `transmission` as `automatic` / `manual`.
    - `label` (string, optional): Display name.
    - `minPrice` (number, optional): Cheapest total in this bucket, or `null` if none.
    - `count` (integer, optional): How many cars fall in this bucket.
  - `transmission` (array of objects, optional): Send `automatic` or `manual` as `transmission` on a new search.
    - `id` (string, optional): Value to send back. For `carClass` this is `SMALL`, `MEDIUM`, `LARGE`, `SUV`, `VAN`, `PICKUPTRUCK`, `LUXURY`, or `CONVERTIBLE`. For `transmission` it is `Automatic` or `Manual`. Public search accepts `carClass` as `small` / `suv` / … and `transmission` as `automatic` / `manual`.
    - `label` (string, optional): Display name.
    - `minPrice` (number, optional): Cheapest total in this bucket, or `null` if none.
    - `count` (integer, optional): How many cars fall in this bucket.
  - `bookingSites` (array of objects, optional): Booking sites selling cars in this search. Send their `id` as `providers` on a new search.
    - `id` (string, optional): Value to send back. For `carClass` this is `SMALL`, `MEDIUM`, `LARGE`, `SUV`, `VAN`, `PICKUPTRUCK`, `LUXURY`, or `CONVERTIBLE`. For `transmission` it is `Automatic` or `Manual`. Public search accepts `carClass` as `small` / `suv` / … and `transmission` as `automatic` / `manual`.
    - `label` (string, optional): Display name.
    - `minPrice` (number, optional): Cheapest total in this bucket, or `null` if none.
    - `count` (integer, optional): How many cars fall in this bucket.
  - `agency` (array of objects, optional): Rental companies in this search. Send their `id` (for example `avis`) as `agencies` on a new search.
    - `id` (string, optional): Value to send back. For `carClass` this is `SMALL`, `MEDIUM`, `LARGE`, `SUV`, `VAN`, `PICKUPTRUCK`, `LUXURY`, or `CONVERTIBLE`. For `transmission` it is `Automatic` or `Manual`. Public search accepts `carClass` as `small` / `suv` / … and `transmission` as `automatic` / `manual`.
    - `label` (string, optional): Display name.
    - `minPrice` (number, optional): Cheapest total in this bucket, or `null` if none.
    - `count` (integer, optional): How many cars fall in this bucket.
- `providers` (object, optional): Map of seller code to `{ name }` for the sellers on this page.
- `agencies` (object, optional): Map of agency code to `{ name }` for the rental companies on this page.
- `locations` (object, optional): Map of desk `locationId` to the pickup object used by cars on this page.

## Example: Page 1

`GET /cars/results` → 200

Request:

```json
{
  "token": "eyJwIjoxLCJzIjoiNGY1MDc3OTAyYmEzNGU3M2IyMDMxODk5ZmQ0ODM3MTMiLCJ2IjoxfQ"
}
```

Response:

```json
{
  "cars": [
    {
      "id": "4b81f446cbdd35e90bd9978231683ed5",
      "car": {
        "name": "Class Special Car",
        "class": "Supplier choice",
        "classGroups": [],
        "image": "https://content.r9cdn.net/rimg/car-images/generic/14_special.png?…",
        "passengers": 4,
        "bags": 1,
        "doors": 0,
        "transmission": "automatic",
        "airConditioning": true,
        "fuelType": null,
        "sipCode": "XXAR"
      },
      "agency": {
        "code": "hertz",
        "name": "Hertz"
      },
      "pickup": {
        "locationId": "39234",
        "type": "NON_AIRPORT",
        "isAirport": false,
        "airportCode": null,
        "address": "911 W. Anderson Lane,ste 125",
        "city": "Austin",
        "country": "US",
        "distance": "5.1 mi from city center",
        "lat": 30.348387,
        "lng": -97.71463,
        "rating": {
          "overall": 4.1,
          "label": "okay",
          "count": 26,
          "breakdowns": [
            {
              "type": "comfort",
              "label": "Comfort",
              "score": 5,
              "rating": "okay"
            },
            {
              "type": "clean",
              "label": "Cleanliness",
              "score": 5.1,
              "rating": "okay"
            },
            {
              "type": "pickupDropoff",
              "label": "Pick-up/Drop-off",
              "score": 4.1,
              "rating": "okay"
            }
          ]
        },
        "operatingHours": [
          {
            "days": "Monday - Saturday",
            "open": 900,
            "close": 1200
          }
        ]
      },
      "price": {
        "amount": 150,
        "currency": "USD",
        "formatted": "$150"
      },
      "bestOption": {
        "provider": "IHERTZ",
        "price": {
          "amount": 150,
          "currency": "USD",
          "formatted": "$150"
        },
        "perDay": {
          "amount": 22,
          "currency": "USD",
          "formatted": "$22"
        },
        "paymentType": "PAY_AT_PICKUP",
        "freeCancellation": true,
        "mileage": "Unlimited miles",
        "fuelPolicy": "full-to-full"
      },
      "bookingOptions": [
        {
          "provider": "IHERTZ",
          "providerName": "Hertz",
          "price": {
            "amount": 150,
            "currency": "USD",
            "formatted": "$150"
          },
          "perDay": {
            "amount": 22,
            "currency": "USD",
            "formatted": "$22"
          },
          "paymentType": "PAY_AT_PICKUP",
          "freeCancellation": true
        },
        {
          "provider": "IEXPEDIACARAPI",
          "providerName": "Expedia",
          "price": {
            "amount": 181,
            "currency": "USD",
            "formatted": "$181"
          },
          "perDay": {
            "amount": 26,
            "currency": "USD",
            "formatted": "$26"
          },
          "paymentType": "PREPAY",
          "freeCancellation": false
        },
        {
          "provider": "IPRICELINECAR",
          "providerName": "Priceline",
          "price": {
            "amount": 181,
            "currency": "USD",
            "formatted": "$181"
          },
          "perDay": {
            "amount": 26,
            "currency": "USD",
            "formatted": "$26"
          },
          "paymentType": "PREPAY",
          "freeCancellation": true
        }
      ],
      "optionCount": 7,
      "badges": null,
      "discount": null,
      "viewRank": 1
    },
    {
      "id": "1fb8a97afdc526375c50b3440b0085f2",
      "car": {
        "name": "Class Special Car",
        "class": "Supplier choice",
        "classGroups": [],
        "image": "https://content.r9cdn.net/rimg/car-images/generic/14_special.png?…",
        "passengers": 4,
        "bags": 1,
        "doors": 0,
        "transmission": "automatic",
        "airConditioning": true,
        "fuelType": null,
        "sipCode": "XXAR"
      },
      "agency": {
        "code": "hertz",
        "name": "Hertz"
      },
      "pickup": {
        "locationId": "45257",
        "type": "NON_AIRPORT",
        "isAirport": false,
        "airportCode": null,
        "address": "5717 S I35",
        "city": "Austin",
        "country": "US",
        "distance": "5.8 mi from city center",
        "lat": 30.197302,
        "lng": -97.76337,
        "rating": {
          "overall": 4.8,
          "label": "okay",
          "count": 7,
          "breakdowns": [
            {
              "type": "comfort",
              "label": "Comfort",
              "score": 4.8,
              "rating": "okay"
            },
            {
              "type": "clean",
              "label": "Cleanliness",
              "score": 5.1,
              "rating": "okay"
            },
            {
              "type": "pickupDropoff",
              "label": "Pick-up/Drop-off",
              "score": 4.5,
              "rating": "okay"
            }
          ]
        },
        "operatingHours": [
          {
            "days": "Monday - Saturday",
            "open": 900,
            "close": 1200
          }
        ]
      },
      "price": {
        "amount": 150,
        "currency": "USD",
        "formatted": "$150"
      },
      "bestOption": {
        "provider": "IHERTZ",
        "price": {
          "amount": 150,
          "currency": "USD",
          "formatted": "$150"
        },
        "perDay": {
          "amount": 22,
          "currency": "USD",
          "formatted": "$22"
        },
        "paymentType": "PAY_AT_PICKUP",
        "freeCancellation": true,
        "mileage": "Unlimited miles",
        "fuelPolicy": "full-to-full"
      },
      "bookingOptions": [
        {
          "provider": "IHERTZ",
          "providerName": "Hertz",
          "price": {
            "amount": 150,
            "currency": "USD",
            "formatted": "$150"
          },
          "perDay": {
            "amount": 22,
            "currency": "USD",
            "formatted": "$22"
          },
          "paymentType": "PAY_AT_PICKUP",
          "freeCancellation": true
        },
        {
          "provider": "IEXPEDIACARAPI",
          "providerName": "Expedia",
          "price": {
            "amount": 181,
            "currency": "USD",
            "formatted": "$181"
          },
          "perDay": {
            "amount": 26,
            "currency": "USD",
            "formatted": "$26"
          },
          "paymentType": "PREPAY",
          "freeCancellation": false
        },
        {
          "provider": "IPRICELINECAR",
          "providerName": "Priceline",
          "price": {
            "amount": 181,
            "currency": "USD",
            "formatted": "$181"
          },
          "perDay": {
            "amount": 26,
            "currency": "USD",
            "formatted": "$26"
          },
          "paymentType": "PREPAY",
          "freeCancellation": true
        }
      ],
      "optionCount": 8,
      "badges": null,
      "discount": null,
      "viewRank": 2
    },
    {
      "id": "9823d5f23ee518165acbaa9b5a01555d",
      "car": {
        "name": "Kia Niro",
        "class": "Compact",
        "classGroups": [
          "small"
        ],
        "image": "https://content.r9cdn.net/rimg/car-images/generic/05_suv-small_black.png?…",
        "passengers": 5,
        "bags": 2,
        "doors": 0,
        "transmission": "automatic",
        "airConditioning": true,
        "fuelType": "Fully electric",
        "sipCode": "CGAC"
      },
      "agency": {
        "code": "hertz",
        "name": "Hertz"
      },
      "pickup": {
        "locationId": "39234",
        "type": "NON_AIRPORT",
        "isAirport": false,
        "airportCode": null,
        "address": "911 W. Anderson Lane,ste 125",
        "city": "Austin",
        "country": "US",
        "distance": "5.1 mi from city center",
        "lat": 30.348387,
        "lng": -97.71463,
        "rating": {
          "overall": 4.1,
          "label": "okay",
          "count": 26,
          "breakdowns": [
            {
              "type": "comfort",
              "label": "Comfort",
              "score": 5,
              "rating": "okay"
            },
            {
              "type": "clean",
              "label": "Cleanliness",
              "score": 5.1,
              "rating": "okay"
            },
            {
              "type": "pickupDropoff",
              "label": "Pick-up/Drop-off",
              "score": 4.1,
              "rating": "okay"
            }
          ]
        },
        "operatingHours": [
          {
            "days": "Monday - Saturday",
            "open": 900,
            "close": 1200
          }
        ]
      },
      "price": {
        "amount": 156,
        "currency": "USD",
        "formatted": "$156"
      },
      "bestOption": {
        "provider": "IHERTZ",
        "price": {
          "amount": 156,
          "currency": "USD",
          "formatted": "$156"
        },
        "perDay": {
          "amount": 23,
          "currency": "USD",
          "formatted": "$23"
        },
        "paymentType": "PAY_AT_PICKUP",
        "freeCancellation": true,
        "mileage": "Unlimited miles",
        "fuelPolicy": "full-to-full"
      },
      "bookingOptions": [
        {
          "provider": "IHERTZ",
          "providerName": "Hertz",
          "price": {
            "amount": 156,
            "currency": "USD",
            "formatted": "$156"
          },
          "perDay": {
            "amount": 23,
            "currency": "USD",
            "formatted": "$23"
          },
          "paymentType": "PAY_AT_PICKUP",
          "freeCancellation": true
        },
        {
          "provider": "IAIRPORTRENTALCARS",
          "providerName": "AirportRentalCars",
          "price": {
            "amount": 189,
            "currency": "USD",
            "formatted": "$189"
          },
          "perDay": {
            "amount": 27,
            "currency": "USD",
            "formatted": "$27"
          },
          "paymentType": "PREPAY",
          "freeCancellation": true
        }
      ],
      "optionCount": 2,
      "badges": [
        {
          "type": "greatDeal",
          "label": "31% cheaper",
          "description": "This offer is 31% cheaper than the average small size car offer ($235)"
        }
      ],
      "discount": {
        "percent": 31,
        "classType": "small",
        "classAvgPrice": {
          "amount": 235.12,
          "currency": "USD",
          "formatted": "$235"
        }
      },
      "viewRank": 3
    }
  ],
  "page": 1,
  "hasMore": true,
  "expiresIn": 3598,
  "totalResults": 977,
  "nextToken": "eyJwIjoyLCJzIjoiNGY1MDc3OTAyYmEzNGU3M2IyMDMxODk5ZmQ0ODM3MTMiLCJ2IjoxfQ",
  "availableFilters": {
    "price": {
      "min": 0,
      "max": 481,
      "average": {
        "amount": 428,
        "currency": "USD",
        "formatted": "$428"
      },
      "histogram": [
        {
          "count": 87,
          "min": 150,
          "max": 191
        },
        {
          "count": 158,
          "min": 193,
          "max": 216
        },
        {
          "count": 238,
          "min": 217,
          "max": 238
        }
      ]
    },
    "carClass": [
      {
        "id": "SMALL",
        "label": "Small",
        "minPrice": 156,
        "count": 137
      },
      {
        "id": "MEDIUM",
        "label": "Medium",
        "minPrice": 162,
        "count": 256
      },
      {
        "id": "LARGE",
        "label": "Large",
        "minPrice": 168,
        "count": 175
      }
    ],
    "carMaker": [
      {
        "id": "3",
        "label": "Audi",
        "minPrice": 422,
        "count": 1
      },
      {
        "id": "5",
        "label": "BMW",
        "minPrice": 289,
        "count": 3
      },
      {
        "id": "7",
        "label": "Cadillac",
        "minPrice": 370,
        "count": 20
      }
    ],
    "agency": [
      {
        "id": "alamo",
        "label": "Alamo",
        "minPrice": 331,
        "count": 23
      },
      {
        "id": "avis",
        "label": "Avis",
        "minPrice": 229,
        "count": 147
      },
      {
        "id": "budget",
        "label": "Budget",
        "minPrice": 218,
        "count": 145
      }
    ],
    "bookingSites": [
      {
        "id": "AirportRentalCars",
        "label": "AirportRentalCars",
        "minPrice": 181,
        "count": 769
      },
      {
        "id": "Auto Europe",
        "label": "Auto Europe",
        "minPrice": 220,
        "count": 244
      },
      {
        "id": "Avis",
        "label": "Avis",
        "minPrice": 239,
        "count": 137
      }
    ],
    "transmission": [
      {
        "id": "Automatic",
        "label": "Automatic",
        "minPrice": 150,
        "count": 977
      }
    ],
    "ecoClass": [
      {
        "id": "Hybrid",
        "label": "Hybrid",
        "minPrice": 204,
        "count": 33
      },
      {
        "id": "Electric",
        "label": "Fully electric",
        "minPrice": 156,
        "count": 41
      },
      {
        "id": "Other",
        "label": "Other",
        "minPrice": 150,
        "count": 903
      }
    ],
    "capacity": [
      {
        "id": "pas_2_4",
        "label": "2 to 4 passengers",
        "minPrice": 150,
        "count": 127
      },
      {
        "id": "pas_5_6",
        "label": "5 to 6 passengers",
        "minPrice": 156,
        "count": 696
      },
      {
        "id": "pas_7_X",
        "label": "7 to 15 passengers",
        "minPrice": 197,
        "count": 240
      }
    ],
    "paymentType": [
      {
        "id": "PREPAY",
        "label": "Pay now",
        "minPrice": 175,
        "count": 564
      },
      {
        "id": "DEPOSIT",
        "label": "Partial prepayment",
        "minPrice": 189,
        "count": 114
      },
      {
        "id": "POSTPAY",
        "label": "Pay at counter",
        "minPrice": 150,
        "count": 883
      }
    ],
    "airportTerminal": [
      {
        "id": "AUS",
        "label": "AUS",
        "minPrice": 193,
        "count": 223
      }
    ],
    "carSharing": [
      {
        "id": "p2p",
        "label": "Car sharing",
        "minPrice": 175,
        "count": 41
      }
    ],
    "policies": [
      {
        "id": "cancel",
        "label": "Free cancellation",
        "description": null,
        "minPrice": 150,
        "count": 974
      },
      {
        "id": "driver",
        "label": "Free additional driver",
        "description": null,
        "minPrice": 193,
        "count": 9
      },
      {
        "id": "fuel",
        "label": "Fair fuel policy",
        "description": null,
        "minPrice": 150,
        "count": 916
      }
    ],
    "timeSaving": [
      {
        "id": "earlyCheckin",
        "label": "Early check-in",
        "description": "Check in online before your trip.",
        "minPrice": 175,
        "count": 551
      },
      {
        "id": "skipCounter",
        "label": "Skip the counter",
        "description": "Skip the line and go straight to pick-up.",
        "minPrice": 175,
        "count": 94
      }
    ],
    "pickupLocations": [
      {
        "id": "39234",
        "label": "911 W. Anderson Lane,ste 125",
        "minPrice": 150,
        "count": 18
      },
      {
        "id": "45257",
        "label": "5717 S I35",
        "minPrice": 150,
        "count": 18
      },
      {
        "id": "40624",
        "label": "709 East 10th Street",
        "minPrice": 156,
        "count": 20
      }
    ],
    "pickupCity": [
      {
        "id": "NON_AIRPORT",
        "label": "Exclude airport locations",
        "minPrice": 150,
        "count": 700
      },
      {
        "id": "CTID_49178",
        "label": "Sunset Valley",
        "minPrice": 1635,
        "count": 2
      },
      {
        "id": "CTID_22863",
        "label": "Exclude nearby cities",
        "minPrice": 150,
        "count": 975
      }
    ],
    "carMakerP2P": [
      {
        "id": "5",
        "label": "BMW",
        "minPrice": 289,
        "count": 3
      },
      {
        "id": "8",
        "label": "Chevrolet",
        "minPrice": 182,
        "count": 6
      },
      {
        "id": "55",
        "label": "Fiat",
        "minPrice": 175,
        "count": 1
      }
    ],
    "airportPickupType": [
      {
        "id": "AUS_T",
        "label": "At terminal",
        "airport": "AUS",
        "airportName": "AUS: Austin Bergstrom",
        "minPrice": 193,
        "count": 223
      },
      {
        "id": "AUS_S",
        "label": "Shuttle",
        "airport": "AUS",
        "airportName": "AUS: Austin Bergstrom",
        "minPrice": 223,
        "count": 29
      },
      {
        "id": "AUS_P",
        "label": "Call for pick-up",
        "airport": "AUS",
        "airportName": "AUS: Austin Bergstrom",
        "minPrice": 203,
        "count": 25
      }
    ],
    "pickupGeo": {
      "lat": 30.280196127468198,
      "lng": -97.74580658203126,
      "searchCity": "Austin",
      "landmark": "Austin (city center)",
      "distanceUnit": "mi",
      "distances": [
        0.25,
        0.5,
        1
      ]
    }
  },
  "providers": {
    "IBOOKINGDOTCOMCAR": {
      "code": "IBOOKINGDOTCOMCAR",
      "name": "Booking.com"
    },
    "IHERTZ": {
      "code": "IHERTZ",
      "name": "Hertz"
    },
    "IPRICELINECAR": {
      "code": "IPRICELINECAR",
      "name": "Priceline"
    },
    "IEXPEDIACARAPI": {
      "code": "IEXPEDIACARAPI",
      "name": "Expedia"
    },
    "IAIRPORTRENTALCARS": {
      "code": "IAIRPORTRENTALCARS",
      "name": "AirportRentalCars"
    }
  },
  "agencies": {
    "hertz": {
      "code": "hertz",
      "name": "Hertz"
    }
  },
  "locations": {
    "36644": {
      "locationId": "36644",
      "type": "NON_AIRPORT",
      "isAirport": false,
      "airportCode": null,
      "address": "6705 Hwy 290 West Ste 603",
      "city": "Austin",
      "country": "US",
      "distance": "4.8 mi from city center",
      "lat": 30.233982,
      "lng": -97.68653,
      "rating": {
        "overall": 4,
        "label": "okay",
        "count": 31,
        "breakdowns": [
          {
            "type": "comfort",
            "label": "Comfort",
            "score": 4.6,
            "rating": "okay"
          },
          {
            "type": "clean",
            "label": "Cleanliness",
            "score": 5.2,
            "rating": "okay"
          },
          {
            "type": "pickupDropoff",
            "label": "Pick-up/Drop-off",
            "score": 4.4,
            "rating": "okay"
          }
        ]
      },
      "operatingHours": [
        {
          "days": "Monday - Friday",
          "open": 800,
          "close": 1600
        }
      ]
    },
    "39234": {
      "locationId": "39234",
      "type": "NON_AIRPORT",
      "isAirport": false,
      "airportCode": null,
      "address": "911 W. Anderson Lane,ste 125",
      "city": "Austin",
      "country": "US",
      "distance": "5.1 mi from city center",
      "lat": 30.348387,
      "lng": -97.71463,
      "rating": {
        "overall": 4.1,
        "label": "okay",
        "count": 26,
        "breakdowns": [
          {
            "type": "comfort",
            "label": "Comfort",
            "score": 5,
            "rating": "okay"
          },
          {
            "type": "clean",
            "label": "Cleanliness",
            "score": 5.1,
            "rating": "okay"
          },
          {
            "type": "pickupDropoff",
            "label": "Pick-up/Drop-off",
            "score": 4.1,
            "rating": "okay"
          }
        ]
      },
      "operatingHours": [
        {
          "days": "Monday - Saturday",
          "open": 900,
          "close": 1200
        }
      ]
    },
    "40624": {
      "locationId": "40624",
      "type": "NON_AIRPORT",
      "isAirport": false,
      "airportCode": null,
      "address": "709 East 10th Street",
      "city": "Austin",
      "country": "US",
      "distance": "1.0 mi from city center",
      "lat": 30.269367,
      "lng": -97.734024,
      "rating": {
        "overall": 3.4,
        "label": "mediocre",
        "count": 19,
        "breakdowns": [
          {
            "type": "comfort",
            "label": "Comfort",
            "score": 4.3,
            "rating": "okay"
          },
          {
            "type": "clean",
            "label": "Cleanliness",
            "score": 4.1,
            "rating": "okay"
          },
          {
            "type": "pickupDropoff",
            "label": "Pick-up/Drop-off",
            "score": 3.7,
            "rating": "mediocre"
          }
        ]
      },
      "operatingHours": [
        {
          "days": "Monday - Saturday",
          "open": 900,
          "close": 1200
        }
      ]
    },
    "45257": {
      "locationId": "45257",
      "type": "NON_AIRPORT",
      "isAirport": false,
      "airportCode": null,
      "address": "5717 S I35",
      "city": "Austin",
      "country": "US",
      "distance": "5.8 mi from city center",
      "lat": 30.197302,
      "lng": -97.76337,
      "rating": {
        "overall": 4.8,
        "label": "okay",
        "count": 7,
        "breakdowns": [
          {
            "type": "comfort",
            "label": "Comfort",
            "score": 4.8,
            "rating": "okay"
          },
          {
            "type": "clean",
            "label": "Cleanliness",
            "score": 5.1,
            "rating": "okay"
          },
          {
            "type": "pickupDropoff",
            "label": "Pick-up/Drop-off",
            "score": 4.5,
            "rating": "okay"
          }
        ]
      },
      "operatingHours": [
        {
          "days": "Monday - Saturday",
          "open": 900,
          "close": 1200
        }
      ]
    }
  }
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/cars/results/)._

## Example: Page 2

`GET /cars/results` → 200

Request:

```json
{
  "token": "eyJwIjoyLCJzIjoiNGY1MDc3OTAyYmEzNGU3M2IyMDMxODk5ZmQ0ODM3MTMiLCJ2IjoxfQ"
}
```

Response:

```json
{
  "cars": [
    {
      "id": "e203ad0ee9ab192b3a5f01884f2360d1",
      "car": {
        "name": "Chevrolet Spark",
        "class": "Economy",
        "classGroups": [
          "small"
        ],
        "image": "https://content.r9cdn.net/rimg/car-images/generic/24_hatchback_yellow.png?…",
        "passengers": 4,
        "bags": 2,
        "doors": 24,
        "transmission": "automatic",
        "airConditioning": true,
        "fuelType": null,
        "sipCode": "ECAR"
      },
      "agency": {
        "code": "hertz",
        "name": "Hertz"
      },
      "pickup": {
        "locationId": "45257",
        "type": "NON_AIRPORT",
        "isAirport": false,
        "airportCode": null,
        "address": "5717 S I35",
        "city": "Austin",
        "country": "US",
        "distance": "5.8 mi from city center",
        "lat": 30.197302,
        "lng": -97.76337,
        "rating": {
          "overall": 4.8,
          "label": "okay",
          "count": 7,
          "breakdowns": [
            {
              "type": "comfort",
              "label": "Comfort",
              "score": 4.8,
              "rating": "okay"
            },
            {
              "type": "clean",
              "label": "Cleanliness",
              "score": 5.1,
              "rating": "okay"
            },
            {
              "type": "pickupDropoff",
              "label": "Pick-up/Drop-off",
              "score": 4.5,
              "rating": "okay"
            }
          ]
        },
        "operatingHours": [
          {
            "days": "Monday - Saturday",
            "open": 900,
            "close": 1200
          }
        ]
      },
      "price": {
        "amount": 156,
        "currency": "USD",
        "formatted": "$156"
      },
      "bestOption": {
        "provider": "IHERTZ",
        "price": {
          "amount": 156,
          "currency": "USD",
          "formatted": "$156"
        },
        "perDay": {
          "amount": 23,
          "currency": "USD",
          "formatted": "$23"
        },
        "paymentType": "PAY_AT_PICKUP",
        "freeCancellation": true,
        "mileage": "Unlimited miles",
        "fuelPolicy": "full-to-full"
      },
      "bookingOptions": [
        {
          "provider": "IHERTZ",
          "providerName": "Hertz",
          "price": {
            "amount": 156,
            "currency": "USD",
            "formatted": "$156"
          },
          "perDay": {
            "amount": 23,
            "currency": "USD",
            "formatted": "$23"
          },
          "paymentType": "PAY_AT_PICKUP",
          "freeCancellation": true
        },
        {
          "provider": "IEXPEDIACARAPI",
          "providerName": "Expedia",
          "price": {
            "amount": 189,
            "currency": "USD",
            "formatted": "$189"
          },
          "perDay": {
            "amount": 27,
            "currency": "USD",
            "formatted": "$27"
          },
          "paymentType": "PREPAY",
          "freeCancellation": false
        },
        {
          "provider": "IPRICELINECAR",
          "providerName": "Priceline",
          "price": {
            "amount": 189,
            "currency": "USD",
            "formatted": "$189"
          },
          "perDay": {
            "amount": 27,
            "currency": "USD",
            "formatted": "$27"
          },
          "paymentType": "PREPAY",
          "freeCancellation": true
        }
      ],
      "optionCount": 8,
      "badges": [
        {
          "type": "greatDeal",
          "label": "31% cheaper",
          "description": "This offer is 31% cheaper than the average small size car offer ($235)"
        }
      ],
      "discount": {
        "percent": 31,
        "classType": "small",
        "classAvgPrice": {
          "amount": 235.12,
          "currency": "USD",
          "formatted": "$235"
        }
      },
      "viewRank": 1
    },
    {
      "id": "e8df4485179e988b8b3a7506f0c5a8be",
      "car": {
        "name": "Class Special Car",
        "class": "Supplier choice",
        "classGroups": [],
        "image": "https://content.r9cdn.net/rimg/car-images/generic/14_special.png?…",
        "passengers": 4,
        "bags": 1,
        "doors": 0,
        "transmission": "automatic",
        "airConditioning": true,
        "fuelType": null,
        "sipCode": "XXAR"
      },
      "agency": {
        "code": "hertz",
        "name": "Hertz"
      },
      "pickup": {
        "locationId": "36644",
        "type": "NON_AIRPORT",
        "isAirport": false,
        "airportCode": null,
        "address": "6705 Hwy 290 West Ste 603",
        "city": "Austin",
        "country": "US",
        "distance": "4.8 mi from city center",
        "lat": 30.233982,
        "lng": -97.68653,
        "rating": {
          "overall": 4,
          "label": "okay",
          "count": 31,
          "breakdowns": [
            {
              "type": "comfort",
              "label": "Comfort",
              "score": 4.6,
              "rating": "okay"
            },
            {
              "type": "clean",
              "label": "Cleanliness",
              "score": 5.2,
              "rating": "okay"
            },
            {
              "type": "pickupDropoff",
              "label": "Pick-up/Drop-off",
              "score": 4.4,
              "rating": "okay"
            }
          ]
        },
        "operatingHours": [
          {
            "days": "Monday - Friday",
            "open": 800,
            "close": 1600
          }
        ]
      },
      "price": {
        "amount": 156,
        "currency": "USD",
        "formatted": "$156"
      },
      "bestOption": {
        "provider": "IHERTZ",
        "price": {
          "amount": 156,
          "currency": "USD",
          "formatted": "$156"
        },
        "perDay": {
          "amount": 23,
          "currency": "USD",
          "formatted": "$23"
        },
        "paymentType": "PAY_AT_PICKUP",
        "freeCancellation": true,
        "mileage": "Unlimited miles",
        "fuelPolicy": "full-to-full"
      },
      "bookingOptions": [
        {
          "provider": "IHERTZ",
          "providerName": "Hertz",
          "price": {
            "amount": 156,
            "currency": "USD",
            "formatted": "$156"
          },
          "perDay": {
            "amount": 23,
            "currency": "USD",
            "formatted": "$23"
          },
          "paymentType": "PAY_AT_PICKUP",
          "freeCancellation": true
        },
        {
          "provider": "IEXPEDIACARAPI",
          "providerName": "Expedia",
          "price": {
            "amount": 189,
            "currency": "USD",
            "formatted": "$189"
          },
          "perDay": {
            "amount": 27,
            "currency": "USD",
            "formatted": "$27"
          },
          "paymentType": "PREPAY",
          "freeCancellation": false
        },
        {
          "provider": "IPRICELINECAR",
          "providerName": "Priceline",
          "price": {
            "amount": 189,
            "currency": "USD",
            "formatted": "$189"
          },
          "perDay": {
            "amount": 27,
            "currency": "USD",
            "formatted": "$27"
          },
          "paymentType": "PREPAY",
          "freeCancellation": true
        }
      ],
      "optionCount": 8,
      "badges": null,
      "discount": null,
      "viewRank": 2
    },
    {
      "id": "f49ecb9097758b331294a3a33766cad1",
      "car": {
        "name": "Chevrolet Spark",
        "class": "Economy",
        "classGroups": [
          "small"
        ],
        "image": "https://content.r9cdn.net/rimg/car-images/generic/24_hatchback_yellow.png?…",
        "passengers": 4,
        "bags": 2,
        "doors": 24,
        "transmission": "automatic",
        "airConditioning": true,
        "fuelType": null,
        "sipCode": "ECAR"
      },
      "agency": {
        "code": "hertz",
        "name": "Hertz"
      },
      "pickup": {
        "locationId": "36644",
        "type": "NON_AIRPORT",
        "isAirport": false,
        "airportCode": null,
        "address": "6705 Hwy 290 West Ste 603",
        "city": "Austin",
        "country": "US",
        "distance": "4.8 mi from city center",
        "lat": 30.233982,
        "lng": -97.68653,
        "rating": {
          "overall": 4,
          "label": "okay",
          "count": 31,
          "breakdowns": [
            {
              "type": "comfort",
              "label": "Comfort",
              "score": 4.6,
              "rating": "okay"
            },
            {
              "type": "clean",
              "label": "Cleanliness",
              "score": 5.2,
              "rating": "okay"
            },
            {
              "type": "pickupDropoff",
              "label": "Pick-up/Drop-off",
              "score": 4.4,
              "rating": "okay"
            }
          ]
        },
        "operatingHours": [
          {
            "days": "Monday - Friday",
            "open": 800,
            "close": 1600
          }
        ]
      },
      "price": {
        "amount": 156,
        "currency": "USD",
        "formatted": "$156"
      },
      "bestOption": {
        "provider": "IHERTZ",
        "price": {
          "amount": 156,
          "currency": "USD",
          "formatted": "$156"
        },
        "perDay": {
          "amount": 23,
          "currency": "USD",
          "formatted": "$23"
        },
        "paymentType": "PAY_AT_PICKUP",
        "freeCancellation": true,
        "mileage": "Unlimited miles",
        "fuelPolicy": "full-to-full"
      },
      "bookingOptions": [
        {
          "provider": "IHERTZ",
          "providerName": "Hertz",
          "price": {
            "amount": 156,
            "currency": "USD",
            "formatted": "$156"
          },
          "perDay": {
            "amount": 23,
            "currency": "USD",
            "formatted": "$23"
          },
          "paymentType": "PAY_AT_PICKUP",
          "freeCancellation": true
        },
        {
          "provider": "IEXPEDIACARAPI",
          "providerName": "Expedia",
          "price": {
            "amount": 189,
            "currency": "USD",
            "formatted": "$189"
          },
          "perDay": {
            "amount": 27,
            "currency": "USD",
            "formatted": "$27"
          },
          "paymentType": "PREPAY",
          "freeCancellation": false
        },
        {
          "provider": "IPRICELINECAR",
          "providerName": "Priceline",
          "price": {
            "amount": 189,
            "currency": "USD",
            "formatted": "$189"
          },
          "perDay": {
            "amount": 27,
            "currency": "USD",
            "formatted": "$27"
          },
          "paymentType": "PREPAY",
          "freeCancellation": true
        }
      ],
      "optionCount": 8,
      "badges": [
        {
          "type": "greatDeal",
          "label": "31% cheaper",
          "description": "This offer is 31% cheaper than the average small size car offer ($235)"
        }
      ],
      "discount": {
        "percent": 31,
        "classType": "small",
        "classAvgPrice": {
          "amount": 235.12,
          "currency": "USD",
          "formatted": "$235"
        }
      },
      "viewRank": 3
    }
  ],
  "page": 2,
  "hasMore": true,
  "expiresIn": 3597,
  "totalResults": 977,
  "nextToken": "eyJwIjozLCJzIjoiNGY1MDc3OTAyYmEzNGU3M2IyMDMxODk5ZmQ0ODM3MTMiLCJ2IjoxfQ",
  "availableFilters": {
    "price": {
      "min": 0,
      "max": 481,
      "average": {
        "amount": 428,
        "currency": "USD",
        "formatted": "$428"
      },
      "histogram": [
        {
          "count": 87,
          "min": 150,
          "max": 191
        },
        {
          "count": 158,
          "min": 193,
          "max": 216
        },
        {
          "count": 238,
          "min": 217,
          "max": 238
        }
      ]
    },
    "carClass": [
      {
        "id": "SMALL",
        "label": "Small",
        "minPrice": 156,
        "count": 137
      },
      {
        "id": "MEDIUM",
        "label": "Medium",
        "minPrice": 162,
        "count": 256
      },
      {
        "id": "LARGE",
        "label": "Large",
        "minPrice": 168,
        "count": 175
      }
    ],
    "carMaker": [
      {
        "id": "3",
        "label": "Audi",
        "minPrice": 422,
        "count": 1
      },
      {
        "id": "5",
        "label": "BMW",
        "minPrice": 289,
        "count": 3
      },
      {
        "id": "7",
        "label": "Cadillac",
        "minPrice": 370,
        "count": 20
      }
    ],
    "agency": [
      {
        "id": "alamo",
        "label": "Alamo",
        "minPrice": 331,
        "count": 23
      },
      {
        "id": "avis",
        "label": "Avis",
        "minPrice": 229,
        "count": 147
      },
      {
        "id": "budget",
        "label": "Budget",
        "minPrice": 218,
        "count": 145
      }
    ],
    "bookingSites": [
      {
        "id": "AirportRentalCars",
        "label": "AirportRentalCars",
        "minPrice": 181,
        "count": 769
      },
      {
        "id": "Auto Europe",
        "label": "Auto Europe",
        "minPrice": 220,
        "count": 244
      },
      {
        "id": "Avis",
        "label": "Avis",
        "minPrice": 239,
        "count": 137
      }
    ],
    "transmission": [
      {
        "id": "Automatic",
        "label": "Automatic",
        "minPrice": 150,
        "count": 977
      }
    ],
    "ecoClass": [
      {
        "id": "Hybrid",
        "label": "Hybrid",
        "minPrice": 204,
        "count": 33
      },
      {
        "id": "Electric",
        "label": "Fully electric",
        "minPrice": 156,
        "count": 41
      },
      {
        "id": "Other",
        "label": "Other",
        "minPrice": 150,
        "count": 903
      }
    ],
    "capacity": [
      {
        "id": "pas_2_4",
        "label": "2 to 4 passengers",
        "minPrice": 150,
        "count": 127
      },
      {
        "id": "pas_5_6",
        "label": "5 to 6 passengers",
        "minPrice": 156,
        "count": 696
      },
      {
        "id": "pas_7_X",
        "label": "7 to 15 passengers",
        "minPrice": 197,
        "count": 240
      }
    ],
    "paymentType": [
      {
        "id": "PREPAY",
        "label": "Pay now",
        "minPrice": 175,
        "count": 564
      },
      {
        "id": "DEPOSIT",
        "label": "Partial prepayment",
        "minPrice": 189,
        "count": 114
      },
      {
        "id": "POSTPAY",
        "label": "Pay at counter",
        "minPrice": 150,
        "count": 883
      }
    ],
    "airportTerminal": [
      {
        "id": "AUS",
        "label": "AUS",
        "minPrice": 193,
        "count": 223
      }
    ],
    "carSharing": [
      {
        "id": "p2p",
        "label": "Car sharing",
        "minPrice": 175,
        "count": 41
      }
    ],
    "policies": [
      {
        "id": "cancel",
        "label": "Free cancellation",
        "description": null,
        "minPrice": 150,
        "count": 974
      },
      {
        "id": "driver",
        "label": "Free additional driver",
        "description": null,
        "minPrice": 193,
        "count": 9
      },
      {
        "id": "fuel",
        "label": "Fair fuel policy",
        "description": null,
        "minPrice": 150,
        "count": 916
      }
    ],
    "timeSaving": [
      {
        "id": "earlyCheckin",
        "label": "Early check-in",
        "description": "Check in online before your trip.",
        "minPrice": 175,
        "count": 551
      },
      {
        "id": "skipCounter",
        "label": "Skip the counter",
        "description": "Skip the line and go straight to pick-up.",
        "minPrice": 175,
        "count": 94
      }
    ],
    "pickupLocations": [
      {
        "id": "39234",
        "label": "911 W. Anderson Lane,ste 125",
        "minPrice": 150,
        "count": 18
      },
      {
        "id": "45257",
        "label": "5717 S I35",
        "minPrice": 150,
        "count": 18
      },
      {
        "id": "40624",
        "label": "709 East 10th Street",
        "minPrice": 156,
        "count": 20
      }
    ],
    "pickupCity": [
      {
        "id": "NON_AIRPORT",
        "label": "Exclude airport locations",
        "minPrice": 150,
        "count": 700
      },
      {
        "id": "CTID_49178",
        "label": "Sunset Valley",
        "minPrice": 1635,
        "count": 2
      },
      {
        "id": "CTID_22863",
        "label": "Exclude nearby cities",
        "minPrice": 150,
        "count": 975
      }
    ],
    "carMakerP2P": [
      {
        "id": "5",
        "label": "BMW",
        "minPrice": 289,
        "count": 3
      },
      {
        "id": "8",
        "label": "Chevrolet",
        "minPrice": 182,
        "count": 6
      },
      {
        "id": "55",
        "label": "Fiat",
        "minPrice": 175,
        "count": 1
      }
    ],
    "airportPickupType": [
      {
        "id": "AUS_T",
        "label": "At terminal",
        "airport": "AUS",
        "airportName": "AUS: Austin Bergstrom",
        "minPrice": 193,
        "count": 223
      },
      {
        "id": "AUS_S",
        "label": "Shuttle",
        "airport": "AUS",
        "airportName": "AUS: Austin Bergstrom",
        "minPrice": 223,
        "count": 29
      },
      {
        "id": "AUS_P",
        "label": "Call for pick-up",
        "airport": "AUS",
        "airportName": "AUS: Austin Bergstrom",
        "minPrice": 203,
        "count": 25
      }
    ],
    "pickupGeo": {
      "lat": 30.280196127468198,
      "lng": -97.74580658203126,
      "searchCity": "Austin",
      "landmark": "Austin (city center)",
      "distanceUnit": "mi",
      "distances": [
        0.25,
        0.5,
        1
      ]
    }
  },
  "providers": {
    "IBOOKINGDOTCOMCAR": {
      "code": "IBOOKINGDOTCOMCAR",
      "name": "Booking.com"
    },
    "IAIRPORTRENTALCARS": {
      "code": "IAIRPORTRENTALCARS",
      "name": "AirportRentalCars"
    },
    "IEXPEDIACARAPI": {
      "code": "IEXPEDIACARAPI",
      "name": "Expedia"
    },
    "IPRICELINECAR": {
      "code": "IPRICELINECAR",
      "name": "Priceline"
    },
    "IHERTZ": {
      "code": "IHERTZ",
      "name": "Hertz"
    }
  },
  "agencies": {
    "hertz": {
      "code": "hertz",
      "name": "Hertz"
    },
    "enterprise": {
      "code": "enterprise",
      "name": "Enterprise Rent-A-Car"
    }
  },
  "locations": {
    "35224": {
      "locationId": "35224",
      "type": "NON_AIRPORT",
      "isAirport": false,
      "airportCode": null,
      "address": "707 E. Braker Ln Ste 103",
      "city": "Austin",
      "country": "US",
      "distance": "7.9 mi from city center",
      "lat": 30.37716,
      "lng": -97.67699,
      "rating": {
        "overall": 7,
        "label": "good",
        "count": 4,
        "breakdowns": [
          {
            "type": "comfort",
            "label": "Comfort",
            "score": 7.5,
            "rating": "good"
          },
          {
            "type": "clean",
            "label": "Cleanliness",
            "score": 6,
            "rating": "good"
          },
          {
            "type": "pickupDropoff",
            "label": "Pick-up/Drop-off",
            "score": 7.5,
            "rating": "good"
          }
        ]
      },
      "operatingHours": [
        {
          "days": "Monday - Friday",
          "open": 730,
          "close": 1730
        },
        {
          "days": "Saturday",
          "open": 900,
          "close": 1300
        }
      ]
    },
    "36644": {
      "locationId": "36644",
      "type": "NON_AIRPORT",
      "isAirport": false,
      "airportCode": null,
      "address": "6705 Hwy 290 West Ste 603",
      "city": "Austin",
      "country": "US",
      "distance": "4.8 mi from city center",
      "lat": 30.233982,
      "lng": -97.68653,
      "rating": {
        "overall": 4,
        "label": "okay",
        "count": 31,
        "breakdowns": [
          {
            "type": "comfort",
            "label": "Comfort",
            "score": 4.6,
            "rating": "okay"
          },
          {
            "type": "clean",
            "label": "Cleanliness",
            "score": 5.2,
            "rating": "okay"
          },
          {
            "type": "pickupDropoff",
            "label": "Pick-up/Drop-off",
            "score": 4.4,
            "rating": "okay"
          }
        ]
      },
      "operatingHours": [
        {
          "days": "Monday - Friday",
          "open": 800,
          "close": 1600
        }
      ]
    },
    "39234": {
      "locationId": "39234",
      "type": "NON_AIRPORT",
      "isAirport": false,
      "airportCode": null,
      "address": "911 W. Anderson Lane,ste 125",
      "city": "Austin",
      "country": "US",
      "distance": "5.1 mi from city center",
      "lat": 30.348387,
      "lng": -97.71463,
      "rating": {
        "overall": 4.1,
        "label": "okay",
        "count": 26,
        "breakdowns": [
          {
            "type": "comfort",
            "label": "Comfort",
            "score": 5,
            "rating": "okay"
          },
          {
            "type": "clean",
            "label": "Cleanliness",
            "score": 5.1,
            "rating": "okay"
          },
          {
            "type": "pickupDropoff",
            "label": "Pick-up/Drop-off",
            "score": 4.1,
            "rating": "okay"
          }
        ]
      },
      "operatingHours": [
        {
          "days": "Monday - Saturday",
          "open": 900,
          "close": 1200
        }
      ]
    },
    "40624": {
      "locationId": "40624",
      "type": "NON_AIRPORT",
      "isAirport": false,
      "airportCode": null,
      "address": "709 East 10th Street",
      "city": "Austin",
      "country": "US",
      "distance": "1.0 mi from city center",
      "lat": 30.269367,
      "lng": -97.734024,
      "rating": {
        "overall": 3.4,
        "label": "mediocre",
        "count": 19,
        "breakdowns": [
          {
            "type": "comfort",
            "label": "Comfort",
            "score": 4.3,
            "rating": "okay"
          },
          {
            "type": "clean",
            "label": "Cleanliness",
            "score": 4.1,
            "rating": "okay"
          },
          {
            "type": "pickupDropoff",
            "label": "Pick-up/Drop-off",
            "score": 3.7,
            "rating": "mediocre"
          }
        ]
      },
      "operatingHours": [
        {
          "days": "Monday - Saturday",
          "open": 900,
          "close": 1200
        }
      ]
    },
    "45257": {
      "locationId": "45257",
      "type": "NON_AIRPORT",
      "isAirport": false,
      "airportCode": null,
      "address": "5717 S I35",
      "city": "Austin",
      "country": "US",
      "distance": "5.8 mi from city center",
      "lat": 30.197302,
      "lng": -97.76337,
      "rating": {
        "overall": 4.8,
        "label": "okay",
        "count": 7,
        "breakdowns": [
          {
            "type": "comfort",
            "label": "Comfort",
            "score": 4.8,
            "rating": "okay"
          },
          {
            "type": "clean",
            "label": "Cleanliness",
            "score": 5.1,
            "rating": "okay"
          },
          {
            "type": "pickupDropoff",
            "label": "Pick-up/Drop-off",
            "score": 4.5,
            "rating": "okay"
          }
        ]
      },
      "operatingHours": [
        {
          "days": "Monday - Saturday",
          "open": 900,
          "close": 1200
        }
      ]
    },
    "70445": {
      "locationId": "70445",
      "type": "NON_AIRPORT",
      "isAirport": false,
      "airportCode": null,
      "address": "3205 Ranch Rd 620 N",
      "city": "Austin",
      "country": "US",
      "distance": "13.7 mi from city center",
      "lat": 30.393,
      "lng": -97.9345,
      "rating": {
        "overall": 7.4,
        "label": "good",
        "count": 46,
        "breakdowns": [
          {
            "type": "comfort",
            "label": "Comfort",
            "score": 7.7,
            "rating": "good"
          },
          {
            "type": "clean",
            "label": "Cleanliness",
            "score": 7.5,
            "rating": "good"
          },
          {
            "type": "pickupDropoff",
            "label": "Pick-up/Drop-off",
            "score": 7.6,
            "rating": "good"
          }
        ]
      },
      "operatingHours": [
        {
          "days": "Monday - Friday",
          "open": 730,
          "close": 1730
        },
        {
          "days": "Saturday",
          "open": 900,
          "close": 1300
        }
      ]
    },
    "20036722": {
      "locationId": "20036722",
      "type": "NON_AIRPORT",
      "isAirport": false,
      "airportCode": null,
      "address": "10907 N Fm 620",
      "city": "Austin",
      "country": "US",
      "distance": "12.7 mi from city center",
      "lat": 30.448551,
      "lng": -97.83047,
      "rating": {
        "overall": 6,
        "label": "good",
        "count": 2,
        "breakdowns": [
          {
            "type": "comfort",
            "label": "Comfort",
            "score": 6,
            "rating": "good"
          },
          {
            "type": "clean",
            "label": "Cleanliness",
            "score": 6,
            "rating": "good"
          },
          {
            "type": "pickupDropoff",
            "label": "Pick-up/Drop-off",
            "score": 6,
            "rating": "good"
          }
        ]
      },
      "operatingHours": [
        {
          "days": "Monday - Friday",
          "open": 730,
          "close": 1730
        }
      ]
    }
  }
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/cars/results/)._

Docs: https://www.ktemia.com/docs/api/cars/results/
