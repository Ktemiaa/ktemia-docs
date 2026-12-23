# The Hotel booking option object

> Canonical, always current: [ktemia.com/docs/api/objects/hotel-booking-option/](https://www.ktemia.com/docs/api/objects/hotel-booking-option/). This repository is generated from it.


A seller for a stay, with a link to their booking page.

Results include a short form of this object on `bestOption` - price, provider, and a few flags. Details lists every seller and gives each one a `providerUrl`.

`price` is before taxes and `totalPrice` includes them. Sellers advertise one or the other, so compare the matching figure when checking a rate against the seller’s own page.

## Attributes

- `provider` (string, optional): Seller name.
- `providerCode` (string, optional): The seller’s own code, stable across calls where the display name is translated.
- `logo` (string, optional): The seller’s logo, 166×62 on a transparent background. `null` when the seller has no mark.
- `price` (object, optional): Stay price **before taxes**. Compare this with a seller that advertises pre-tax rates.
  - `amount` (number, optional): Numeric amount in the country’s native currency.
  - `currency` (string, optional): ISO 4217 code of that country’s native currency.
  - `formatted` (string, optional): Same amount, already formatted for display.
- `totalPrice` (object, optional): Stay price **including taxes**. This is what the stay costs through the seller; fees a property collects itself on arrival, such as a resort fee or city tax, can be on top.
  - `amount` (number, optional): Numeric amount in the country’s native currency.
  - `currency` (string, optional): ISO 4217 code of that country’s native currency.
  - `formatted` (string, optional): Same amount, already formatted for display.
- `rateType` (string, optional): Rate label from the seller.
- `roomCode` (string, optional): Room code at the seller, when one is published.
- `freebies` (array of strings, optional): Included extras.
- `taxEstimated` (boolean, optional): True when the tax portion is an estimate.
- `instantBooking` (boolean, optional): True when the seller can confirm immediately.
- `directWithProperty` (boolean, optional): True when this option is booked with the property itself.
- `privateDeal` (boolean, optional): True when the rate is a private or member deal.
- `providerUrl` (string, optional): Link that opens this seller’s own booking page for the stay. Send the traveller to it unchanged; it redirects to the seller. Valid for one hour.
- `providerDomain` (string, optional): Host the seller books on, for example `www.booking.com`. `null` when it is not known before the link is opened.

## Example

```json
{
  "provider": "Booking.com",
  "price": {
    "amount": 436,
    "currency": "USD",
    "formatted": "$436"
  },
  "totalPrice": {
    "amount": 524,
    "currency": "USD",
    "formatted": "$524"
  },
  "rateType": "bestAvailable",
  "roomCode": "304499001",
  "freebies": [
    "Free cancellation"
  ],
  "taxEstimated": false,
  "instantBooking": true,
  "directWithProperty": false,
  "privateDeal": false,
  "providerUrl": "https://api.ktemia.com/hotels/book?…",
  "providerDomain": "www.booking.com"
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/objects/hotel-booking-option/)._

Docs: https://www.ktemia.com/docs/api/objects/hotel-booking-option/
