# List results

> Canonical, always current: [ktemia.com/docs/api/hotels/results/](https://www.ktemia.com/docs/api/hotels/results/). This repository is generated from it.


Hotel API results in Python, JavaScript, Go, Ruby, Java, and PHP. Fetch a page of up to 30 hotels, a nextToken, and an exact total. cURL included.

Base URL: https://api.ktemia.com
Authentication: send header `X-API-Key` on every request.

`GET /hotels/results`

Read a page of a search identified by its token.

Pass the `searchToken` from `/hotels/search` as the `token` query parameter to get page 1. Each response that has another page includes `nextToken`. This call usually answers in 2–5 seconds.

## What is in a page

`hotels` holds up to 30 properties. Page 1 is often a few short of 30. `bestOption` is the cheapest seller on the before-tax stay price, which is also what `sortBy=price` orders by. `totalPrice` on that option includes taxes.

`availableFilters` describes this search. `minStars`, `minRating`, `maxPrice`, `freeCancellation`, amenity ids, and booking-site ids (as `providers`) can be sent on a new `/hotels/search`. The `id` on a hotel is what `/hotels/details` wants as `resultId`, and what `/hotels/reviews` wants as `hotelId`. Keep the token - details needs it too. Reviews do not.

## Query parameters

- `token` (string, required): A `searchToken` from `/hotels/search` for page 1, or a `nextToken` from the previous page. There is no page number to set.

## Response fields

- `hotels` (array of objects, required): Up to 30 hotels. The first page is often a few short of 30.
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
- `page` (integer, required): 1-based page number for the token you sent.
- `hasMore` (boolean, required): True when another page exists.
- `expiresIn` (integer, required): Seconds remaining on this search.
- `totalResults` (integer, optional): How many hotels this search contains.
- `nextToken` (string, optional): Present when `hasMore` is true. Send it as `token` on the next `/hotels/results` call.
- `destination` (object, optional): The place this search resolved to. For display. `cityId` here is not the `locationId` you send on a search.
  - `name` (string, optional): Full place name.
  - `shortName` (string, optional): Short place name.
  - `cityId` (string, optional): Display id of the city. Do not send this as `location`.
  - `country` (string, optional): Country name.
  - `countryCode` (string, optional): ISO 3166-1 alpha-2 country code.
- `availableFilters` (object, optional): Facets of this result set. `minStars`, `minRating`, `maxPrice`, `freeCancellation`, `amenities`, and `bookingSites` (as `providers`) can be sent on a new `/hotels/search`. The rest is for display.
  - `price` (object, optional): Price buckets for the before-tax stay price, in the country’s native currency.
  - `stars` (object, optional): Star counts. `minStars` on a new search keeps that many stars and above.
    - `options` (array of objects, optional): One entry per star value.
      - `id` (string, optional): Filter id.
      - `label` (string, optional): Display label.
      - `count` (integer, optional): How many hotels match this option.
  - `rating` (object, optional): Guest-score buckets. `minRating` takes `6`, `7`, `8`, or `9`.
    - `options` (array of objects, optional): One entry per score bucket.
      - `id` (string, optional): Filter id.
      - `label` (string, optional): Display label.
      - `count` (integer, optional): How many hotels match this option.
  - `amenities` (object, optional): Amenity ids. Send them as `amenities` on a new search.
    - `options` (array of objects, optional): One entry per amenity.
      - `id` (string, optional): Filter id.
      - `label` (string, optional): Display label.
      - `count` (integer, optional): How many hotels match this option.
  - `freebies` (object, optional): Included extras such as free cancellation.
  - `propertyType` (object, optional): Property types in this result set. For display.
  - `bookingSites` (object, optional): Booking sites selling stays in this result set. Send their ids as `providers` on a new search.
    - `options` (array of objects, optional): One entry per booking site.
      - `id` (string, optional): Filter id.
      - `label` (string, optional): Display label.
      - `count` (integer, optional): How many hotels match this option.

## Example: Page 1

`GET /hotels/results` → 200

Request:

```json
{
  "token": "eyJwIjoxLCJzIjoiYjNjYTdiMWFlZWNlNDhhZjhmNGM2NjkwMDM3Yzc2ZjciLCJ2IjoxfQ"
}
```

Response:

```json
{
  "hotels": [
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
    },
    {
      "id": "7136639",
      "name": "The Dilly",
      "description": "This smoke-free hotel features 2 restaurants, 2 bars/lounges, and a health club. WiFi in public areas is free. Additionally, 24-hour room service, a business center, and conference space are onsite. \nHousekeeping is available on request. \nThe Dilly offers 283 accommodations with minibars and safes. 42-inch flat-screen televisions come with satellite channels. Bathrooms include shower/tub combinations, bathrobes, slippers, and hair dryers. This London hotel provides complimentary wireless Internet access. Business-friendly amenities include desks and phones. Additionally, rooms include coffee/tea makers and irons/ironing boards. Housekeeping is offered daily and hypo-allergenic bedding can be requested. Housekeeping is provided on request. \nRecreational amenities at the hotel include a health club. The recreational activities listed below are available either on site or nearby; fees may apply.",
      "propertyType": {
        "code": "hotel",
        "name": "Hotel"
      },
      "stars": 5,
      "usesStarRating": true,
      "rating": {
        "score": 8.2,
        "label": "Very good",
        "reviewCount": 7897
      },
      "location": {
        "city": "London",
        "neighborhood": "Mayfair",
        "distance": "0.8 mi",
        "distanceFrom": "from city center",
        "lat": 51.50928,
        "lng": -0.136136
      },
      "phone": "+44 207 734 8000",
      "image": "https://content.r9cdn.net/rimg/himg/92/fd/8f/leonardo-7136639-4971985-588661.jpg?…",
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
      "highlight": "Great location, spacious room, good breakfast",
      "bestOption": {
        "provider": "Agoda.com",
        "price": {
          "amount": 444,
          "currency": "USD",
          "formatted": "$444"
        },
        "totalPrice": {
          "amount": 533,
          "currency": "USD",
          "formatted": "$533"
        },
        "rateType": "bestAvailable",
        "freebies": null,
        "taxEstimated": false,
        "instantBooking": true,
        "privateDeal": false
      },
      "optionCount": 6,
      "usualPrice": {
        "amount": 765,
        "currency": "USD",
        "formatted": "$765"
      },
      "viewRank": 1
    },
    {
      "id": "1073013449",
      "name": "Kaya Great Northern Hotel",
      "description": "This smoke-free hotel features a restaurant, 2 bars/lounges, and a coffee shop/cafe. WiFi in public areas is free. Additionally, concierge services, dry cleaning, and laundry facilities are onsite. \nHousekeeping is available on request. \nKaya Great Northern Hotel offers 88 air-conditioned accommodations with espresso makers and safes. Each accommodation is individually furnished and decorated. Beds feature Egyptian cotton sheets. 40-inch LED televisions come with satellite channels. Bathrooms include bathrobes, slippers, designer toiletries, and complimentary toiletries. This London hotel provides complimentary wireless Internet access, with a speed of 50+ Mbps. Business-friendly amenities include desks, desk chairs, and phones. Additionally, rooms include complimentary bottled water and hair dryers. Irons/ironing boards, change of towels, and change of bedsheets can be requested. A nightly turndown service is provided and housekeeping is offered daily.",
      "propertyType": {
        "code": "hotel",
        "name": "Hotel"
      },
      "stars": 5,
      "usesStarRating": true,
      "rating": {
        "score": 8.8,
        "label": "Very good",
        "reviewCount": 726
      },
      "location": {
        "city": "London",
        "neighborhood": "Camden",
        "distance": "2.2 mi",
        "distanceFrom": "from city center",
        "lat": 51.53118,
        "lng": -0.12462
      },
      "phone": "+44 203 388 0800",
      "image": "https://content.r9cdn.net/rimg/himg/5a/38/de/expedia_group-1073013449-20503881-573847.jpg?…",
      "imageCount": 15,
      "amenities": [
        "24hr front desk",
        "Air-conditioned",
        "Airport shuttle"
      ],
      "badges": [
        {
          "type": "freeWifi",
          "label": "Free WiFi"
        }
      ],
      "highlight": null,
      "bestOption": {
        "provider": "Hotels.com",
        "price": {
          "amount": 388,
          "currency": "USD",
          "formatted": "$388"
        },
        "totalPrice": {
          "amount": 465,
          "currency": "USD",
          "formatted": "$465"
        },
        "rateType": "bestAvailable",
        "freebies": null,
        "taxEstimated": false,
        "instantBooking": true,
        "privateDeal": false
      },
      "optionCount": 4,
      "usualPrice": {
        "amount": 552,
        "currency": "USD",
        "formatted": "$552"
      },
      "viewRank": 3
    }
  ],
  "page": 1,
  "hasMore": true,
  "expiresIn": 3595,
  "totalResults": 7079,
  "nextToken": "eyJwIjoyLCJzIjoiYjNjYTdiMWFlZWNlNDhhZjhmNGM2NjkwMDM3Yzc2ZjciLCJ2IjoxfQ",
  "destination": {
    "name": "London, England, United Kingdom",
    "shortName": "London",
    "cityId": "28501",
    "country": "United Kingdom",
    "countryCode": "GB"
  },
  "availableFilters": {
    "price": {
      "values": [
        30,
        38,
        47
      ],
      "formattedValues": [
        "$30",
        "$38",
        "$47"
      ],
      "counts": [
        1,
        0,
        3
      ],
      "averagePrice": {
        "amount": 392,
        "currency": "USD",
        "formatted": "$392"
      }
    },
    "amenities": {
      "options": [
        {
          "id": "nosmokerooms",
          "label": "Non-smoking rooms",
          "count": 6697,
          "icon": "smoking-na",
          "category": "general"
        },
        {
          "id": "wifi",
          "label": "Wi-Fi",
          "count": 6407,
          "icon": "wifi",
          "category": "internet"
        },
        {
          "id": "hairdryer",
          "label": "Hairdryer",
          "count": 5416,
          "category": "general"
        }
      ]
    },
    "ambiance": {
      "options": [
        {
          "id": "budget",
          "label": "Budget",
          "count": 2289
        },
        {
          "id": "familyfriendly",
          "label": "Family",
          "count": 1992
        },
        {
          "id": "golf",
          "label": "Golf",
          "count": 10
        }
      ]
    },
    "freebies": {
      "options": [
        {
          "id": "freeinternet",
          "label": "Free internet",
          "count": 5979,
          "icon": "freeinternet"
        },
        {
          "id": "freecancellation",
          "label": "Free cancellation",
          "count": 3295,
          "icon": "freecancellation"
        },
        {
          "id": "freeparking",
          "label": "Free parking",
          "count": 1287,
          "icon": "freeparking"
        }
      ]
    },
    "propertyType": {
      "options": [
        {
          "id": "apthotel",
          "label": "Aparthotel",
          "count": 118,
          "parent": "hotels"
        },
        {
          "id": "bb",
          "label": "Bed & Breakfast",
          "count": 49,
          "parent": "hotels"
        },
        {
          "id": "guesthouse",
          "label": "Guest house",
          "count": 356,
          "parent": "hotels"
        }
      ]
    },
    "bookingSites": {
      "options": [
        {
          "id": "Agoda.com",
          "label": "Agoda.com",
          "count": 2570
        },
        {
          "id": "Booking.com",
          "label": "Booking.com",
          "count": 5333
        },
        {
          "id": "Expedia",
          "label": "Expedia",
          "count": 2006
        }
      ]
    },
    "stars": {
      "options": [
        {
          "id": "0",
          "label": "0+",
          "count": 7079
        },
        {
          "id": "2",
          "label": "2",
          "count": 215
        },
        {
          "id": "3",
          "label": "3",
          "count": 673
        }
      ],
      "usesStarRatings": true
    },
    "rating": {
      "options": [
        {
          "id": "awful",
          "label": "0+",
          "count": 7079
        },
        {
          "id": "okay",
          "label": "6+",
          "count": 5661
        },
        {
          "id": "good",
          "label": "7+",
          "count": 4981
        }
      ]
    },
    "neighborhoods": {
      "options": [
        {
          "id": "224821",
          "label": "Abbey Wood",
          "count": 8,
          "description": "Green spaces, riverside paths, friendly pubs echo."
        },
        {
          "id": "225051",
          "label": "Aldgate",
          "count": 2,
          "description": "Historic gates, spice-scented cafés, glassy towers."
        },
        {
          "id": "224823",
          "label": "Angel",
          "count": 20,
          "description": "Bustling streets, independent cafés, street musicians bloom."
        }
      ]
    },
    "chains": {
      "options": [
        {
          "id": "br-11",
          "label": "Holiday Inn",
          "count": 1
        }
      ],
      "popular": [
        {
          "id": "157",
          "label": "Hotel Indigo",
          "type": "br"
        },
        {
          "id": "11",
          "label": "Holiday Inn",
          "type": "br"
        },
        {
          "id": "366",
          "label": "Radisson Hotel Group",
          "type": "br"
        }
      ]
    },
    "propertyNames": {
      "options": [
        {
          "id": "h-2558130",
          "label": "The Bryson Hotel",
          "count": 1
        }
      ],
      "popular": [
        {
          "id": "12222",
          "label": "The Tower Hotel, by Thistle",
          "type": "hotel"
        },
        {
          "id": "5965317",
          "label": "Zedwell Piccadilly Circus",
          "type": "hotel"
        },
        {
          "id": "73523",
          "label": "Royal National Hotel",
          "type": "hotel"
        }
      ]
    },
    "deals": {
      "options": [
        {
          "id": "memberrates",
          "label": "Member rates",
          "count": 117,
          "description": "Up to 30% off Member only rates."
        },
        {
          "id": "privatedeals",
          "label": "Private Deals",
          "count": 156,
          "description": "Up to 30% off  exclusive rates."
        }
      ]
    },
    "distance": {
      "values": [
        0,
        0,
        1
      ],
      "unit": "mi",
      "defaultDistance": -1,
      "referencePoint": "London (city center)",
      "cityName": "London",
      "lat": 51.49916450106749,
      "lng": -0.12525865742190945
    }
  }
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/hotels/results/)._

## Example: Page 2

`GET /hotels/results` → 200

Request:

```json
{
  "token": "eyJwIjoyLCJzIjoiYjNjYTdiMWFlZWNlNDhhZjhmNGM2NjkwMDM3Yzc2ZjciLCJ2IjoxfQ"
}
```

Response:

```json
{
  "hotels": [
    {
      "id": "4004940",
      "name": "Holiday Inn London - Heathrow Bath Road By IHG",
      "description": "Welcome to Holiday Inn London - Heathrow Bath Road.Your base for business travel, family time and everything in between. Located opposite Heathrow Airport Terminals 2 and 3, and just minutes from Terminal 5, we're ideally placed for airport stays, family breaks and business trips. We offer onsite car parking for just £17 per night for guests, Park, Stay and Fly packages and 24 EV chargers to make travelling by car simple, while the Heathrow Hoppa bus collects you right outside reception, taking the hassle out of reaching the terminals.Central London is just 15 minutes away by Heathrow Express, Windsor Castle is around a 20-minute drive, and LEGOLAND Windsor Resort is within easy reach for a fun family day out.Our unique open-plan atrium draws inspiration from an Italian streetscape, with cosy seating and a theatre kitchen where you can watch our chefs at work. The restaurant serves authentic, home-cooked Italian dishes, whilst our sports bar offers a relaxed spot to catch the game, enjoy a drink and unwind after a busy day.Our contemporary, spacious bedrooms feature floor-to-ceiling windows, many with views across the runway. Family rooms are available for those travelling with children, and 24-hour room service means a meal is always on hand.For meetings and events, six flexible rooms and a large breakout space cater for up to 80 delegates, adapting easily from smaller gatherings to larger occasions.",
      "propertyType": {
        "code": "hotel",
        "name": "Hotel"
      },
      "stars": 4,
      "usesStarRating": true,
      "rating": {
        "score": 8.4,
        "label": "Very good",
        "reviewCount": 3694
      },
      "location": {
        "city": "West Drayton",
        "neighborhood": null,
        "distance": "14.5 mi",
        "distanceFrom": "from city center",
        "lat": 51.481472,
        "lng": -0.46126
      },
      "phone": "+44 20 3962 5800",
      "image": "https://content.r9cdn.net/rimg/himg/cf/ca/13/leonardo-4004940-100939099-105650.jpg?…",
      "imageCount": 15,
      "amenities": [
        "24hr front desk",
        "Air-conditioned",
        "Airport shuttle"
      ],
      "badges": [
        {
          "type": "freeWifi",
          "label": "Free WiFi"
        }
      ],
      "highlight": "Helpful staff, good value, close terminal",
      "bestOption": {
        "provider": "Super.com",
        "price": {
          "amount": 167,
          "currency": "USD",
          "formatted": "$167"
        },
        "totalPrice": {
          "amount": 200,
          "currency": "USD",
          "formatted": "$200"
        },
        "rateType": "bestAvailable",
        "freebies": null,
        "taxEstimated": false,
        "instantBooking": true,
        "privateDeal": false
      },
      "optionCount": 7,
      "usualPrice": {
        "amount": 150,
        "currency": "USD",
        "formatted": "$150"
      },
      "viewRank": 0
    },
    {
      "id": "55128",
      "name": "Royal Garden Hotel, WorldHotels Elite",
      "description": "Overlooking Hyde Park and situated beside Kensington Gardens, the Royal Garden Hotel, WorldHotels Elite is a lavish London City hotel that offers unparalleled luxury in an elegant setting. It is close to the High Street Kensington Tube Station and has excellent transport links. The Royal Garden Hotel, WorldHotels Elite, London, is one of the best value five-star hotels that creates sophisticated luxury for its guests. It offers fine dining at its award-winning Chinese restaurant Min Jiang, modern British cuisine at Origin Kensington, a classic cocktail bar with live piano performance, well-appointed business, meeting and function rooms, fitness facilities with trainers and a full-service spa. The Royal Garden Hotel, WorldHotels Elite, is a part of the WorldHotels Elite collection. Offering 396 rooms and 17 sumptuous suites that offer views of Kensington Gardens or the High Street, flat-screen televisions, Wi-Fi, and triple-glazed windows to ensure a peaceful stay. Come stay with us and enjoy elegant accommodations, world-class dining, and an unforgettable Kensington location.",
      "propertyType": {
        "code": "hotel",
        "name": "Hotel"
      },
      "stars": 5,
      "usesStarRating": true,
      "rating": {
        "score": 8.7,
        "label": "Very good",
        "reviewCount": 3815
      },
      "location": {
        "city": "London",
        "neighborhood": "Kensington and Chelsea",
        "distance": "2.7 mi",
        "distanceFrom": "from city center",
        "lat": 51.50266,
        "lng": -0.18827
      },
      "phone": "+44 207 937 8000",
      "image": "https://content.r9cdn.net/rimg/himg/34/be/4b/ice-55128-356f27-358804.jpg?…",
      "imageCount": 15,
      "amenities": [
        "24hr front desk",
        "Air-conditioned",
        "Airport shuttle"
      ],
      "badges": [
        {
          "type": "freeWifi",
          "label": "Free WiFi"
        },
        {
          "type": "locationSpecific",
          "label": "Nearby Hyde Park"
        }
      ],
      "highlight": "Helpful staff, near museum, near station",
      "bestOption": {
        "provider": "Super.com",
        "price": {
          "amount": 366,
          "currency": "USD",
          "formatted": "$366"
        },
        "totalPrice": {
          "amount": 439,
          "currency": "USD",
          "formatted": "$439"
        },
        "rateType": "bestAvailable",
        "freebies": null,
        "taxEstimated": false,
        "instantBooking": true,
        "privateDeal": false
      },
      "optionCount": 7,
      "usualPrice": {
        "amount": 635,
        "currency": "USD",
        "formatted": "$635"
      },
      "viewRank": 1
    },
    {
      "id": "120441",
      "name": "Apex City of London Hotel",
      "description": "This smoke-free hotel features a restaurant, a fitness center, and a bar/lounge. WiFi in public areas is free. Additionally, a business center, conference space, and concierge services are onsite. \nApex City of London Hotel offers 209 air-conditioned accommodations with safes and bathrobes. 46-inch LCD televisions come with digital channels. Bathrooms include bathtubs or showers, slippers, designer toiletries, and complimentary toiletries. This London hotel provides complimentary wireless Internet access. Business-friendly amenities include desks, desk chairs, and phones. Additionally, rooms include hair dryers and irons/ironing boards. Housekeeping is offered daily and hypo-allergenic bedding can be requested. \nRecreational amenities at the hotel include a fitness center. Children under 16 years old are not allowed in the fitness facility without adult supervision.",
      "propertyType": {
        "code": "hotel",
        "name": "Hotel"
      },
      "stars": 4,
      "usesStarRating": true,
      "rating": {
        "score": 9,
        "label": "Wonderful",
        "reviewCount": 4525
      },
      "location": {
        "city": "London",
        "neighborhood": "City of London",
        "distance": "2.1 mi",
        "distanceFrom": "from city center",
        "lat": 51.510513,
        "lng": -0.07933438
      },
      "phone": "+44 207 702 2020",
      "image": "https://content.r9cdn.net/rimg/himg/6b/71/23/leonardo-120441-2563494-936545.jpg?…",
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
      "highlight": "Clean room, near museum, near station",
      "bestOption": {
        "provider": "Trip.com",
        "price": {
          "amount": 335,
          "currency": "USD",
          "formatted": "$335"
        },
        "totalPrice": null,
        "rateType": "exclusive",
        "freebies": [
          "Free cancellation"
        ],
        "taxEstimated": false,
        "instantBooking": true,
        "privateDeal": true
      },
      "optionCount": 9,
      "usualPrice": {
        "amount": 480,
        "currency": "USD",
        "formatted": "$480"
      },
      "viewRank": 2
    }
  ],
  "page": 2,
  "hasMore": true,
  "expiresIn": 3590,
  "totalResults": 7079,
  "nextToken": "eyJwIjozLCJzIjoiYjNjYTdiMWFlZWNlNDhhZjhmNGM2NjkwMDM3Yzc2ZjciLCJ2IjoxfQ",
  "destination": {
    "name": "London, England, United Kingdom",
    "shortName": "London",
    "cityId": "28501",
    "country": "United Kingdom",
    "countryCode": "GB"
  },
  "availableFilters": {
    "price": {
      "values": [
        30,
        38,
        47
      ],
      "formattedValues": [
        "$30",
        "$38",
        "$47"
      ],
      "counts": [
        1,
        0,
        3
      ],
      "averagePrice": {
        "amount": 392,
        "currency": "USD",
        "formatted": "$392"
      }
    },
    "amenities": {
      "options": [
        {
          "id": "nosmokerooms",
          "label": "Non-smoking rooms",
          "count": 6697,
          "icon": "smoking-na",
          "category": "general"
        },
        {
          "id": "wifi",
          "label": "Wi-Fi",
          "count": 6407,
          "icon": "wifi",
          "category": "internet"
        },
        {
          "id": "hairdryer",
          "label": "Hairdryer",
          "count": 5416,
          "category": "general"
        }
      ]
    },
    "ambiance": {
      "options": [
        {
          "id": "budget",
          "label": "Budget",
          "count": 2289
        },
        {
          "id": "familyfriendly",
          "label": "Family",
          "count": 1992
        },
        {
          "id": "golf",
          "label": "Golf",
          "count": 10
        }
      ]
    },
    "freebies": {
      "options": [
        {
          "id": "freeinternet",
          "label": "Free internet",
          "count": 5979,
          "icon": "freeinternet"
        },
        {
          "id": "freecancellation",
          "label": "Free cancellation",
          "count": 3295,
          "icon": "freecancellation"
        },
        {
          "id": "freeparking",
          "label": "Free parking",
          "count": 1287,
          "icon": "freeparking"
        }
      ]
    },
    "propertyType": {
      "options": [
        {
          "id": "apthotel",
          "label": "Aparthotel",
          "count": 118,
          "parent": "hotels"
        },
        {
          "id": "bb",
          "label": "Bed & Breakfast",
          "count": 49,
          "parent": "hotels"
        },
        {
          "id": "guesthouse",
          "label": "Guest house",
          "count": 356,
          "parent": "hotels"
        }
      ]
    },
    "bookingSites": {
      "options": [
        {
          "id": "Agoda.com",
          "label": "Agoda.com",
          "count": 2570
        },
        {
          "id": "Booking.com",
          "label": "Booking.com",
          "count": 5333
        },
        {
          "id": "Expedia",
          "label": "Expedia",
          "count": 2006
        }
      ]
    },
    "stars": {
      "options": [
        {
          "id": "0",
          "label": "0+",
          "count": 7079
        },
        {
          "id": "2",
          "label": "2",
          "count": 215
        },
        {
          "id": "3",
          "label": "3",
          "count": 673
        }
      ],
      "usesStarRatings": true
    },
    "rating": {
      "options": [
        {
          "id": "awful",
          "label": "0+",
          "count": 7079
        },
        {
          "id": "okay",
          "label": "6+",
          "count": 5661
        },
        {
          "id": "good",
          "label": "7+",
          "count": 4981
        }
      ]
    },
    "neighborhoods": {
      "options": [
        {
          "id": "224821",
          "label": "Abbey Wood",
          "count": 8,
          "description": "Green spaces, riverside paths, friendly pubs echo."
        },
        {
          "id": "225051",
          "label": "Aldgate",
          "count": 2,
          "description": "Historic gates, spice-scented cafés, glassy towers."
        },
        {
          "id": "224823",
          "label": "Angel",
          "count": 20,
          "description": "Bustling streets, independent cafés, street musicians bloom."
        }
      ]
    },
    "chains": {
      "options": [
        {
          "id": "br-11",
          "label": "Holiday Inn",
          "count": 1
        }
      ],
      "popular": [
        {
          "id": "157",
          "label": "Hotel Indigo",
          "type": "br"
        },
        {
          "id": "11",
          "label": "Holiday Inn",
          "type": "br"
        },
        {
          "id": "366",
          "label": "Radisson Hotel Group",
          "type": "br"
        }
      ]
    },
    "propertyNames": {
      "options": [
        {
          "id": "h-2558130",
          "label": "The Bryson Hotel",
          "count": 1
        }
      ],
      "popular": [
        {
          "id": "12222",
          "label": "The Tower Hotel, by Thistle",
          "type": "hotel"
        },
        {
          "id": "5965317",
          "label": "Zedwell Piccadilly Circus",
          "type": "hotel"
        },
        {
          "id": "73523",
          "label": "Royal National Hotel",
          "type": "hotel"
        }
      ]
    },
    "deals": {
      "options": [
        {
          "id": "memberrates",
          "label": "Member rates",
          "count": 117,
          "description": "Up to 30% off Member only rates."
        },
        {
          "id": "privatedeals",
          "label": "Private Deals",
          "count": 156,
          "description": "Up to 30% off  exclusive rates."
        }
      ]
    },
    "distance": {
      "values": [
        0,
        0,
        1
      ],
      "unit": "mi",
      "defaultDistance": -1,
      "referencePoint": "London (city center)",
      "cityName": "London",
      "lat": 51.49916450106749,
      "lng": -0.12525865742190945
    }
  }
}
```

_Trimmed: lists to 3 items, and query strings removed from URLs (shown as `?…`). A live `providerUrl` carries a signed token in that query string. The captured response is on [the canonical page](https://www.ktemia.com/docs/api/hotels/results/)._

Docs: https://www.ktemia.com/docs/api/hotels/results/
