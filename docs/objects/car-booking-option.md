# The Car booking option object

> Canonical, always current: [ktemia.com/docs/api/objects/car-booking-option/](https://www.ktemia.com/docs/api/objects/car-booking-option/). This repository is generated from it.


A seller for a car, with terms and a link to their booking page.

Results include a short form of this object - price, provider, payment type. Details lists every seller with a `providerUrl`, cancellation, mileage, fuel, and known fees.

## Attributes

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

## Example

```json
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
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/objects/car-booking-option/)._

Docs: https://www.ktemia.com/docs/api/objects/car-booking-option/
