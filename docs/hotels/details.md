# Retrieve hotel details

> Canonical, always current: [ktemia.com/docs/api/hotels/details/](https://www.ktemia.com/docs/api/hotels/details/). This repository is generated from it.


Hotel API details in Python, JavaScript, Go, Ruby, Java, and PHP. Expand one hotel into every seller, with a URL that opens that booking site. cURL included.

Base URL: https://api.ktemia.com
Authentication: send header `X-API-Key` on every request.

`GET /hotels/details`

Expand one hotel into every seller, each with a booking link.

Query parameters are `token` and `resultId`. You do not send the city, dates, or sort again. This call usually answers in 3–8 seconds and includes a booking link for each seller that resolved.

## The booking link

`bookingOptions[].providerUrl` is a Ktemia link that opens the seller’s own booking page for this rate. Send the traveller to it unchanged: it resolves the seller at the moment of the click and answers a `302` to their site, with the stay filled in.

Resolving on click rather than up front is what lets every option carry a link. The seller’s page is fetched once per click, so a details response costs no seller fetches at all and no option is left without a way to book.

A link is valid for one hour, the same as the search token that produced it. After that, or if the rate has gone, opening it returns `410 BOOKING_LINK_EXPIRED` instead of a redirect — search again for a current price and a fresh link. `providerDomain` names the host the link leads to, where that is known in advance.

## Which price to compare

Every option quotes two amounts: `price` is the stay **before taxes**, and `totalPrice` is the stay **including taxes**. Sellers differ over which one they advertise, so a rate that looks wrong against the seller’s own page is usually the other figure of the pair.

Sort order and `bestOption` both use `price`, because that is what the upstream ranks by. Show `totalPrice` to a traveller deciding what to pay, and set `taxEstimated` expectations: when it is `true` the tax portion is the seller’s estimate, so the final figure can move slightly at checkout.

For homes such as apartments and villas, cleaning and property fees are inside `totalPrice` with the taxes; they are not listed on their own. Charges a property collects itself on arrival, such as a resort fee or a city tax, can be left out of `totalPrice`, so the seller’s page is the final word on what is paid at the property.

`reviews.recent` is up to five of the newest guest reviews, on the same 0–10 scale as the hotel score. Page through the rest with [Hotel reviews](https://www.ktemia.com/docs/api/hotels/reviews/).

## Query parameters

- `token` (string, required): Any token of the search that produced the hotel - the original `searchToken` or a later `nextToken`.
- `resultId` (string, required): The `id` of a hotel from `/hotels/results` for this same token.

## Response fields

- `resultId` (string, required): The `id` you asked about.
- `property` (object, optional): The hotel: name, description, stars, rating, amenities, phone.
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
- `location` (object, optional): Where the property is.
  - `city` (string, optional): City.
  - `neighborhood` (string, optional): Neighbourhood when the property publishes one.
  - `distance` (string, optional): Distance from the reference point, already formatted.
  - `distanceFrom` (string, optional): What the distance is measured from, for example the city centre.
  - `lat` (number, optional): Latitude.
  - `lng` (number, optional): Longitude.
- `images` (array of objects, optional): Photos. Each has `url`, `thumbnail`, and `category`.
- `usualPrice` (object, optional): A recent higher price for the same stay, when one is published.
  - `amount` (number, optional): Numeric amount in the country’s native currency.
  - `currency` (string, optional): ISO 4217 code of that country’s native currency.
  - `formatted` (string, optional): Same amount, already formatted for display.
- `savingsPercent` (integer, optional): How far the cheapest seller undercuts the others, in percent. `null` when no seller is cheaper.
- `bookingOptions` (array of objects, optional): Every seller for this stay, each with a booking link.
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
- `reviews` (object, optional): Guest score plus up to 5 recent reviews. [Hotel reviews](https://www.ktemia.com/docs/api/hotels/reviews/) pages the rest. An empty `recent` means the review call failed; the booking options are still valid.
  - `score` (number, optional): Guest score on a 0–10 scale.
  - `label` (string, optional): Short label for the score.
  - `count` (integer, optional): How many reviews the hotel has.
  - `recent` (array of objects, optional): Up to 5 most recent reviews.
    - `id` (string, required): Review id.
    - `score` (number, optional): Score on a 0–10 scale, the same scale as `rating.score` on a hotel.
    - `label` (string, optional): Short label for the score, for example `Excellent`.
    - `date` (string, optional): Month of the stay, `YYYY-MM`.
    - `positive` (string, optional): What the guest liked.
    - `negative` (string, optional): What the guest disliked.
    - `comment` (string, optional): A single comment when the review is not split into positive and negative.

## Example: London stay

`GET /hotels/details` → 200

Request:

```json
{
  "token": "eyJwIjoxLCJzIjoiYjNjYTdiMWFlZWNlNDhhZjhmNGM2NjkwMDM3Yzc2ZjciLCJ2IjoxfQ",
  "resultId": "4577442"
}
```

Response:

```json
{
  "resultId": "4577442",
  "property": {
    "name": "Vintry & Mercer Hotel - Small Luxury Hotels of the World",
    "description": "2 restaurants, a health club, and a bar/lounge are available at this smoke-free hotel. WiFi in public areas is free. Other amenities include a business center, concierge services, and dry cleaning. \nVintry & Mercer Hotel - Small Luxury Hotels of the World offers 92 air-conditioned accommodations with laptop-compatible safes and espresso makers. Each accommodation is individually decorated. Beds feature premium bedding. LED televisions come with pay movies. Bathrooms include bathrobes, complimentary toiletries, and hair dryers. This London hotel provides complimentary wireless Internet access. Business-friendly amenities include desks and phones. Additionally, rooms include complimentary bottled water and coffee/tea makers. Housekeeping is offered daily and hypo-allergenic bedding can be requested. \nRecreational amenities at the hotel include a health club.",
    "propertyType": {
      "code": "hotel",
      "name": "Hotel"
    },
    "stars": 5,
    "usesStarRating": true,
    "phone": "+44 203 908 8088",
    "rating": {
      "score": 9.4,
      "label": "Wonderful",
      "reviewCount": 2142
    },
    "amenities": [
      {
        "code": "24hfrontdesk",
        "name": "24hr front desk"
      },
      {
        "code": "ac",
        "name": "Air-conditioned"
      },
      {
        "code": "bizcenter",
        "name": "Business center"
      }
    ],
    "badges": [
      {
        "type": "freeWifi",
        "label": "Free WiFi"
      }
    ]
  },
  "location": {
    "city": "London",
    "neighborhood": "City of London",
    "distance": "1.6 mi",
    "distanceFrom": "from city center",
    "lat": 51.51133,
    "lng": -0.093824
  },
  "images": [
    {
      "url": "https://content.r9cdn.net/rimg/himg/1f/79/db/leonardo-4577442-3191879-526691.jpg?…",
      "thumbnail": "https://content.r9cdn.net/rimg/himg/1f/79/db/leonardo-4577442-3191879-526691.jpg?…",
      "category": "Lobby"
    },
    {
      "url": "https://content.r9cdn.net/rimg/himg/c5/72/0f/leonardo-4577442-3191922-751588.jpg?…",
      "thumbnail": "https://content.r9cdn.net/rimg/himg/c5/72/0f/leonardo-4577442-3191922-751588.jpg?…",
      "category": "Restaurant"
    },
    {
      "url": "https://content.r9cdn.net/rimg/himg/17/07/09/leonardo-4577442-3191919-736560.jpg?…",
      "thumbnail": "https://content.r9cdn.net/rimg/himg/17/07/09/leonardo-4577442-3191919-736560.jpg?…",
      "category": "Restaurant"
    }
  ],
  "usualPrice": {
    "amount": 819,
    "currency": "USD",
    "formatted": "$819"
  },
  "bookingOptions": [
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
    },
    {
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
      "roomCode": "219331221",
      "freebies": [
        "Free cancellation"
      ],
      "taxEstimated": false,
      "instantBooking": true,
      "directWithProperty": false,
      "privateDeal": false,
      "providerUrl": "https://api.ktemia.com/hotels/book?…",
      "providerDomain": "www.expedia.com"
    },
    {
      "provider": "Hotels.com",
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
      "roomCode": "219331221",
      "freebies": [
        "Free cancellation"
      ],
      "taxEstimated": false,
      "instantBooking": true,
      "directWithProperty": false,
      "privateDeal": false,
      "providerUrl": "https://api.ktemia.com/hotels/book?…",
      "providerDomain": "www.hotels.com"
    }
  ],
  "reviews": {
    "score": 9.4,
    "label": "Wonderful",
    "count": 1617,
    "recent": [
      {
        "id": "Fvi_-qEBi1K4SmDc6wQC",
        "score": 10,
        "label": "Excellent",
        "date": "2026-11",
        "positive": "I've stayed here before and it is genuinely excellent. The staff are very attentive, rooms very well appointed and overall there is attention to detail and little things to make the stay special. Highly recommend.",
        "negative": "Nothing!",
        "comment": null
      },
      {
        "id": "F_i_-qEBi1K4SmDc6wQD",
        "score": 10,
        "label": "Excellent",
        "date": "2026-11",
        "positive": "Boutique and perfect. Great location, exceptional staff, comfortable bed and facilities. Very cool bar in the basement too",
        "negative": null,
        "comment": null
      },
      {
        "id": "GPi_-qEBi1K4SmDc6wQD",
        "score": 9,
        "label": "Excellent",
        "date": "2026-11",
        "positive": "Wonderful hotel lovely staff and restaurants options excellent",
        "negative": "Bit far out",
        "comment": null
      }
    ]
  }
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/hotels/details/)._

Docs: https://www.ktemia.com/docs/api/hotels/details/
