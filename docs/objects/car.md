# The Car object

> Canonical, always current: [ktemia.com/docs/api/objects/car/](https://www.ktemia.com/docs/api/objects/car/). This repository is generated from it.


One vehicle: the car, the desk, and the sellers on it.

A car is one vehicle you can hire for the dates you searched. `bookingOptions` is the short list of sellers and prices. `id` is stable for the life of the search token and meaningless after it expires.

## Attributes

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

## Example

```json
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
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/objects/car/)._

Docs: https://www.ktemia.com/docs/api/objects/car/
