# The Hotel object

> Canonical, always current: [ktemia.com/docs/api/objects/hotel/](https://www.ktemia.com/docs/api/objects/hotel/). This repository is generated from it.


One property: the stay, the place, and the cheapest seller.

A hotel is one property you can book for the dates you searched. `bestOption` is the cheapest seller on the before-tax price. `id` is stable for the life of the search token, and it is also the id reviews accept after the token expires.

## Attributes

- `id` (string, required): Hotel id. Pass it as `resultId` to `/hotels/details`, and as `hotelId` to `/hotels/reviews`.
- `name` (string, optional): Property name.
- `description` (string, optional): Short description when the property publishes one.
- `propertyType` (object, optional): What kind of stay this is.
  - `code` (string, optional): Type code, for example `hotel`.
  - `name` (string, optional): Display name, for example `Hotel`.
- `rental` (object, optional): Bedrooms, beds, baths, guests, and size of a home such as an apartment, house, condo, or villa. `null` for hotels, and for homes that publish none of these. Cleaning fees are not listed separately: they are inside the taxes and fees in `totalPrice`.
  - `bedrooms` (integer, optional): Bedrooms. `null` when the listing does not say.
  - `beds` (integer, optional): Beds. `null` when the listing does not say.
  - `baths` (integer, optional): Bathrooms. `null` when the listing does not say.
  - `maxGuests` (integer, optional): Most guests the home sleeps. `null` when the listing does not say.
  - `size` (object, optional): Floor area. `null` when the listing does not give one.
    - `value` (integer, optional): Area, for example `54`.
    - `unit` (string, optional): `sqm` or `sqft`, as the listing publishes it.
- `stars` (number, optional): Star rating. `0` means the property is unrated, not zero stars.
- `usesStarRating` (boolean, optional): True when `stars` is a star class rather than an unrated property.
- `rating` (object, optional): Guest score.
  - `score` (number, optional): Guest score on a 0–10 scale.
  - `label` (string, optional): Short label for the score, for example `Very good`.
  - `reviewCount` (integer, optional): How many reviews the score is based on.
- `location` (object, optional): Where the property is.
  - `city` (string, optional): City.
  - `neighborhood` (string, optional): Neighbourhood when the property publishes one.
  - `distance` (string, optional): Distance from the reference point, already formatted.
  - `distanceFrom` (string, optional): What the distance is measured from, for example the city centre.
  - `lat` (number, optional): Latitude.
  - `lng` (number, optional): Longitude.
- `phone` (string, optional): Phone number when the property publishes one.
- `website` (string, optional): The property’s own website, for example `https://www.vintryandmercer.com/`. `null` when none is published.
- `brand` (string, optional): Chain or collection the property belongs to, for example `Small Luxury`. `null` for independents.
- `image` (string, optional): Representative image URL.
- `imageCount` (integer, optional): How many images details can return.
- `amenities` (array of strings, optional): Amenity names. The ids you can filter on are in `availableFilters.amenities`.
- `badges` (array of objects, optional): Highlights on the property. Each has `type` and `label`.
- `highlight` (string, optional): A short callout when the property has one.
- `bestOption` (object, optional): The cheapest seller on the before-tax stay price. Details lists every seller.
  - `provider` (string, optional): Seller with the lowest before-tax stay price.
  - `price` (object, optional): Stay price before taxes. This is the price a `price` sort uses.
    - `amount` (number, optional): Numeric amount in the country’s native currency.
    - `currency` (string, optional): ISO 4217 code of that country’s native currency.
    - `formatted` (string, optional): Same amount, already formatted for display.
  - `totalPrice` (object, optional): Stay price with taxes included.
    - `amount` (number, optional): Numeric amount in the country’s native currency.
    - `currency` (string, optional): ISO 4217 code of that country’s native currency.
    - `formatted` (string, optional): Same amount, already formatted for display.
  - `rateType` (string, optional): Rate label from the seller, for example `memberOnly`.
  - `freebies` (array of strings, optional): Included extras, such as free cancellation, when the seller lists them.
  - `taxEstimated` (boolean, optional): True when the tax portion is an estimate.
  - `instantBooking` (boolean, optional): True when the seller can confirm the stay immediately.
  - `privateDeal` (boolean, optional): True when the rate is a private or member deal.
- `optionCount` (integer, optional): How many sellers offered this property.
- `usualPrice` (object, optional): A recent higher price for the same stay, when one is published.
  - `amount` (number, optional): Numeric amount in the country’s native currency.
  - `currency` (string, optional): ISO 4217 code of that country’s native currency.
  - `formatted` (string, optional): Same amount, already formatted for display.
- `savingsPercent` (integer, optional): How far the cheapest seller undercuts the others, in percent. `null` when no seller is cheaper.
- `viewRank` (integer, optional): Position of this hotel in the current sort, starting at 0.

## Example

```json
{
  "id": "4577442",
  "name": "Vintry & Mercer Hotel - Small Luxury Hotels of the World",
  "description": "2 restaurants, a health club, and a bar/lounge are available at this smoke-free hotel. WiFi in public areas is free. Other amenities include a business center, concierge services, and dry cleaning. \nVintry & Mercer Hotel - Small Luxury Hotels of the World offers 92 air-conditioned accommodations with laptop-compatible safes and espresso makers. Each accommodation is individually decorated. Beds feature premium bedding. LED televisions come with pay movies. Bathrooms include bathrobes, complimentary toiletries, and hair dryers. This London hotel provides complimentary wireless Internet access. Business-friendly amenities include desks and phones. Additionally, rooms include complimentary bottled water and coffee/tea makers. Housekeeping is offered daily and hypo-allergenic bedding can be requested. \nRecreational amenities at the hotel include a health club.",
  "propertyType": {
    "code": "hotel",
    "name": "Hotel"
  },
  "stars": 5,
  "usesStarRating": true,
  "rating": {
    "score": 9.4,
    "label": "Wonderful",
    "reviewCount": 2142
  },
  "location": {
    "city": "London",
    "neighborhood": "City of London",
    "distance": "1.6 mi",
    "distanceFrom": "from city center",
    "lat": 51.51133,
    "lng": -0.093824
  },
  "phone": "+44 203 908 8088",
  "image": "https://content.r9cdn.net/rimg/himg/1f/79/db/leonardo-4577442-3191879-526691.jpg?…",
  "imageCount": 15,
  "amenities": [
    "24hr front desk",
    "Air-conditioned",
    "Business center"
  ],
  "badges": [
    {
      "type": "freeWifi",
      "label": "Free WiFi"
    }
  ],
  "highlight": "Near monument, lovely decor, near museum",
  "bestOption": {
    "provider": "Expedia",
    "price": {
      "amount": 393,
      "currency": "USD",
      "formatted": "$393"
    },
    "totalPrice": {
      "amount": 471,
      "currency": "USD",
      "formatted": "$471"
    },
    "rateType": "bestAvailable",
    "freebies": [
      "Free cancellation"
    ],
    "taxEstimated": false,
    "instantBooking": true,
    "privateDeal": false
  },
  "optionCount": 6,
  "usualPrice": {
    "amount": 819,
    "currency": "USD",
    "formatted": "$819"
  },
  "viewRank": 0
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/objects/hotel/)._

Docs: https://www.ktemia.com/docs/api/objects/hotel/
