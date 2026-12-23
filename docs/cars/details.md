# Retrieve car details

> Canonical, always current: [ktemia.com/docs/api/cars/details/](https://www.ktemia.com/docs/api/cars/details/). This repository is generated from it.


Car hire API details in Python, JavaScript, Go, Ruby, Java, and PHP. Expand one car into every seller, with a URL that opens that booking site. cURL included.

Base URL: https://api.ktemia.com
Authentication: send header `X-API-Key` on every request.

`GET /cars/details`

Expand one car into every seller, each with a booking link.

Query parameters are `token` and `resultId`. You do not send the location, dates, or sort again. This call usually answers in 2–5 seconds and includes a booking link for each seller that resolved.

## What the price includes

`totalPrice` is the seller’s total for the whole hire, with taxes and the charges the seller builds in. `perDay` is that total spread over the rental days.

`knownFees` lists the charges the seller names separately, such as a security deposit. Each one says whether it is in `totalPrice` (`included`), and its `amount` when the seller gives one. A fee with `included: false` is paid on top, usually at the counter.

Check `paymentType` too: with `PAY_AT_PICKUP` nothing is charged at booking and the counter takes payment. Optional extras such as insurance upgrades, a child seat, or extra drivers are not in the price. `extras.hiddenCharges` is `true` when the seller itself flags charges it does not show up front.

## The booking link

`bookingOptions[].providerUrl` is a Ktemia link that opens the seller’s own booking page for this hire. Send the traveller to it unchanged: it resolves the seller at the moment of the click and answers a `302` to their site, with the hire filled in.

Resolving on click rather than up front is what lets every option carry a link. The seller’s page is fetched once per click, so no option is left without a way to book.

A link is valid for one hour, the same as the search token that produced it. After that, or if the rate has gone, opening it returns `410 BOOKING_LINK_EXPIRED` instead of a redirect — search again for a current price and a fresh link.

## Read more

Why details hands off to the seller instead of booking: [GDS vs booking engine vs a search API](https://www.ktemia.com/blog/search-api-vs-gds-booking-engine/). The compare job: [car rental API](https://www.ktemia.com/blog/car-rental-api/).

## Query parameters

- `token` (string, required): Any token of the search that produced the car - the original `searchToken` or a later `nextToken`.
- `resultId` (string, required): The `id` of a car from `/cars/results` for this same token.

## Response fields

- `resultId` (string, required): The `id` you asked about.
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
- `agency` (object, optional): The rental company.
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
- `bookingOptions` (array of objects, optional): Every seller for this car, each with a booking link.
  - `provider` (object, optional): The seller.
    - `code` (string, optional): Seller code.
    - `name` (string, optional): Display name.
    - `site` (string, optional): Seller hostname, without a scheme.
  - `providerUrl` (string, optional): Link that opens the seller’s own booking page for this hire. Send the traveller to it unchanged; it redirects to the seller. Valid for one hour.
  - `providerDomain` (string, optional): Host the seller books on, for example `www.wisecars.com`. `null` when it is not known before the link is opened.
  - `price` (object, optional): Displayed price.
    - `amount` (number, optional): Numeric amount in the country’s native currency.
    - `currency` (string, optional): ISO 4217 code of that country’s native currency.
    - `formatted` (string, optional): Same amount, already formatted for display.
  - `perDay` (object, optional): Average daily price.
    - `amount` (number, optional): Numeric amount in the country’s native currency.
    - `currency` (string, optional): ISO 4217 code of that country’s native currency.
    - `formatted` (string, optional): Same amount, already formatted for display.
  - `totalPrice` (object, optional): Total for the hire, taxes included. Fees in `knownFees` with `included: false` are on top.
    - `amount` (number, optional): Numeric amount in the country’s native currency.
    - `currency` (string, optional): ISO 4217 code of that country’s native currency.
    - `formatted` (string, optional): Same amount, already formatted for display.
  - `paymentType` (string, optional): `PREPAY` or `PAY_AT_PICKUP`.
  - `requiresCreditCard` (boolean, optional): True when the seller asks for a card at booking.
  - `cancellation` (object, optional): Cancellation terms.
    - `policyType` (string, optional): Policy id from the seller.
    - `free` (boolean, optional): True when a free cancellation window exists.
    - `limitHours` (integer, optional): Hours before pickup after which a fee applies.
    - `fee` (object, optional): Fee when cancellation is not free.
      - `amount` (number, optional): Numeric amount in the country’s native currency.
      - `currency` (string, optional): ISO 4217 code of that country’s native currency.
      - `formatted` (string, optional): Same amount, already formatted for display.
    - `summary` (array of strings, optional): Seller-written terms.
  - `mileage` (object, optional): Mileage allowance.
  - `fuel` (object, optional): Fuel policy.
  - `insurance` (array of objects, optional): Insurance extras when the seller lists them.
  - `extras` (object, optional): Flags from the seller.
    - `contactless` (boolean, optional): Contactless pickup.
    - `enhancedCleaning` (boolean, optional): The seller states an enhanced cleaning policy.
    - `freeAdditionalDriver` (boolean, optional): A second driver costs nothing extra.
    - `hiddenCharges` (boolean, optional): The seller flags charges that are not shown in the price up front.
  - `knownFees` (array of objects, optional): Charges the seller names separately, such as a security deposit. Some are in `totalPrice` and some are not; `included` says which.
    - `type` (string, optional): What the fee is for, for example `securityDeposit`.
    - `status` (string, optional): How the seller states it, for example `amountKnown` or `notIncluded`.
    - `amount` (object, optional): The fee, when the seller gives a figure.
      - `amount` (number, optional): Numeric amount in the country’s native currency.
      - `currency` (string, optional): ISO 4217 code of that country’s native currency.
      - `formatted` (string, optional): Same amount, already formatted for display.
    - `included` (boolean, optional): `true` when the fee is already in `totalPrice`; `false` when it is paid on top.
  - `vehicle` (object, optional): The vehicle this seller is quoting.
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

## Example: Austin hire

`GET /cars/details` → 200

Request:

```json
{
  "token": "eyJwIjoxLCJzIjoiNGY1MDc3OTAyYmEzNGU3M2IyMDMxODk5ZmQ0ODM3MTMiLCJ2IjoxfQ",
  "resultId": "eee27a49752804a38165c1c23cd9cf89"
}
```

Response:

```json
{
  "resultId": "eee27a49752804a38165c1c23cd9cf89",
  "car": {
    "name": "Ford Focus",
    "class": "Compact",
    "classGroups": [
      "small"
    ],
    "image": "https://content.r9cdn.net/rimg/car-images/generic/40_hatchback_white.png?…"
  },
  "agency": {
    "code": "hertz",
    "name": "Hertz"
  },
  "pickup": {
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
  "bookingOptions": [
    {
      "provider": {
        "code": "IHERTZ",
        "name": "Hertz",
        "site": "hertz.com"
      },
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
      "totalPrice": {
        "amount": 156,
        "currency": "USD",
        "formatted": "$156"
      },
      "paymentType": "PAY_AT_PICKUP",
      "requiresCreditCard": true,
      "cancellation": {
        "policyType": "FREE_POSSIBLE",
        "free": true,
        "limitHours": null,
        "fee": null,
        "summary": [
          "Cancel for free at any time before pick-up.",
          "If you don't show up, a fee of $23 applies."
        ]
      },
      "mileage": {
        "type": "unlimited",
        "limit": "Unlimited miles",
        "detail": "Your rental includes unlimited free miles"
      },
      "fuel": {
        "code": "FULL_TO_FULL",
        "name": "full-to-full",
        "description": "Pick up and drop off the car with a full tank"
      },
      "insurance": null,
      "extras": {
        "contactless": false,
        "enhancedCleaning": true,
        "freeAdditionalDriver": false,
        "hiddenCharges": false
      },
      "knownFees": [
        {
          "type": "securityDeposit",
          "status": "amountKnown",
          "amount": {
            "amount": 200,
            "currency": "USD",
            "formatted": "$200"
          },
          "included": false
        }
      ],
      "badges": [
        {
          "type": "greatDeal",
          "label": "Great Deal"
        },
        {
          "type": "enhancedCleaning",
          "label": "Enhanced Cleaning"
        },
        {
          "type": "freeCancellation",
          "label": "Free Cancellation"
        }
      ],
      "displayBadges": [
        {
          "type": "greatDeal",
          "label": "31% cheaper",
          "description": "This offer is 31% cheaper than the average small size car offer ($235)"
        }
      ],
      "vehicle": {
        "name": "Ford Focus",
        "class": "Compact",
        "doors": 24,
        "bags": 2,
        "passengers": 5,
        "transmission": "automatic",
        "airConditioning": true,
        "fuelType": null,
        "sipCode": "CCAR"
      },
      "providerUrl": "https://api.ktemia.com/cars/book?…",
      "providerDomain": "www.hertz.com"
    },
    {
      "provider": {
        "code": "IEXPEDIACARAPI",
        "name": "Expedia",
        "site": "expedia.com"
      },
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
      "totalPrice": {
        "amount": 189,
        "currency": "USD",
        "formatted": "$189"
      },
      "paymentType": "PREPAY",
      "requiresCreditCard": true,
      "cancellation": {
        "policyType": "UNKNOWN",
        "free": false,
        "limitHours": null,
        "fee": null,
        "summary": [
          "Please check the provider terms for full details."
        ]
      },
      "mileage": {
        "type": "unlimited",
        "limit": "Unlimited miles",
        "detail": "Your rental includes unlimited free miles"
      },
      "fuel": {
        "code": "FULL_TO_FULL",
        "name": "full-to-full",
        "description": "Pick up and drop off the car with a full tank"
      },
      "insurance": null,
      "extras": {
        "contactless": false,
        "enhancedCleaning": true,
        "freeAdditionalDriver": false,
        "hiddenCharges": false
      },
      "knownFees": [
        {
          "type": "securityDeposit",
          "status": "notIncluded",
          "amount": null,
          "included": false
        }
      ],
      "badges": [
        {
          "type": "enhancedCleaning",
          "label": "Enhanced Cleaning"
        }
      ],
      "displayBadges": null,
      "vehicle": {
        "name": "Ford Focus",
        "class": "Compact",
        "doors": 2,
        "bags": 1,
        "passengers": 5,
        "transmission": "automatic",
        "airConditioning": true,
        "fuelType": null,
        "sipCode": "CCAR"
      },
      "providerUrl": "https://api.ktemia.com/cars/book?…",
      "providerDomain": "www.expedia.com"
    },
    {
      "provider": {
        "code": "IPRICELINECAR",
        "name": "Priceline",
        "site": "priceline.com"
      },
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
      "totalPrice": {
        "amount": 189,
        "currency": "USD",
        "formatted": "$189"
      },
      "paymentType": "PREPAY",
      "requiresCreditCard": true,
      "cancellation": {
        "policyType": "FREE_POSSIBLE",
        "free": true,
        "limitHours": null,
        "fee": null,
        "summary": [
          "Cancel for free within 24 hours of booking."
        ]
      },
      "mileage": {
        "type": "unlimited",
        "limit": "Unlimited miles",
        "detail": "Your rental includes unlimited free miles"
      },
      "fuel": {
        "code": "FULL_TO_FULL",
        "name": "full-to-full",
        "description": "Pick up and drop off the car with a full tank"
      },
      "insurance": null,
      "extras": {
        "contactless": false,
        "enhancedCleaning": true,
        "freeAdditionalDriver": false,
        "hiddenCharges": false
      },
      "knownFees": [
        {
          "type": "securityDeposit",
          "status": "notIncluded",
          "amount": null,
          "included": false
        }
      ],
      "badges": [
        {
          "type": "enhancedCleaning",
          "label": "Enhanced Cleaning"
        },
        {
          "type": "freeCancellation",
          "label": "Free Cancellation"
        },
        {
          "type": "earlyCheckin",
          "label": "Early check-in"
        }
      ],
      "displayBadges": null,
      "vehicle": {
        "name": "Ford Focus",
        "class": "Compact",
        "doors": 4,
        "bags": 2,
        "passengers": 5,
        "transmission": "automatic",
        "airConditioning": true,
        "fuelType": null,
        "sipCode": "CCAR"
      },
      "providerUrl": "https://api.ktemia.com/cars/book?…",
      "providerDomain": "www.priceline.com"
    }
  ]
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/cars/details/)._

Docs: https://www.ktemia.com/docs/api/cars/details/
