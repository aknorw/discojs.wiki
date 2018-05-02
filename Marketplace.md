# Listings

[See on Discogs API documentation](https://www.discogs.com/developers/#page:marketplace,header:marketplace-listing)

## Get listing

```js
client.getListing(listingId, currency)
```

param | required | type | -
--- | --- | --- | ---
`listingId` | *true* | int |
`currency`| *false* | string | Must be a [supported currency](https://github.com/aknorw/discojs/wiki/Static-methods#get-supported-currencies)

## Edit listing

```js

const data =  {
  releaseId,
  condition: {
    release,
    sleeve,
  },
  price,
  comments,
  allowOffers,
  status,
  externalId,
  location,
  weight,
  formatQty,
}

client.editListing(listingId, data, currency)
```

param | required | type | -
--- | --- | --- | ---
`listingId` | *true* | int |
`data` | *true* | object | See below
`currency`| *false* | string | Must be a [supported currency](https://github.com/aknorw/discojs/wiki/Static-methods#get-supported-currencies)

key | required | type | default | -
--- | --- | --- | --- | ---
releaseId | *true* | int | - |
condition.release | *true* | string | - | Must be a [release condition](https://github.com/aknorw/discojs/wiki/Static-methods#get-release-conditions)
condition.sleeve | *false* | string | - | Must be a [sleeve condition](https://github.com/aknorw/discojs/wiki/Static-methods#get-sleeve-conditions)
price | *true* | float | - |
comments | *false* | string | - |
allowOffers | *false* | boolean | `false` | -
status | *true* | string | `For Sale`| Must be `For Sale` or `Draft`
externalId | *false* | string | - |
location | *false* | string | - |
weight | *false* | float | `auto` |
formatQty | *false* | float | `auto` |

## Remove listing

```js
client.removeListing(listingId)
```

param | required | type | -
--- | --- | --- | ---
`listingId` | *true* | int |

## Create listing

```js
const data = {
  releaseId,
  condition: {
    release,
    sleeve,
  },
  price,
  comments,
  allowOffers,
  status,
  externalId,
  location,
  weight,
  formatQty,
}

client.createListing(data)
```

param | required | type | -
--- | --- | --- | ---
`data` | *true* | object | See below

key | required | type | default | -
--- | --- | --- | --- | ---
releaseId | *true* | int | - |
condition.release | *true* | string | - | Must be a [release condition](https://github.com/aknorw/discojs/wiki/Static-methods#get-release-conditions)
condition.sleeve | *false* | string | - | Must be a [sleeve condition](https://github.com/aknorw/discojs/wiki/Static-methods#get-sleeve-conditions)
price | *true* | float | - |
comments | *false* | string | - |
allowOffers | *false* | boolean | `false` | -
status | *true* | string | `For Sale`| Must be `For Sale` or `Draft`
externalId | *false* | string | - |
location | *false* | string | - |
weight | *false* | float | `auto` |
formatQty | *false* | float | `auto` |

# Orders

[See on Discogs API documentation](https://www.discogs.com/developers/#page:marketplace,header:marketplace-order)

## List orders

```js
const options = {
  status,
  pagination,
  sort,
}

client.listOrders(options)
```

param | required | type | -
--- | --- | --- | ---
`options` | *false* | object | See below

key | required | type | default | -
--- | --- | --- | --- | ---
status | *false* | string | `All` | Must be an order status
`pagination` | *false* | object | - | See [paginate](https://github.com/aknorw/discojs/wiki/Utils#paginate)
`sort` | *false* | object | - | See [sort](https://github.com/aknorw/discojs/wiki/Utils#sort) - by `id` (default), `buyer`, `created`, `status` or `last_activity`

## Get order

```js
client.getOrder(orderId)
```

param | required | type | -
--- | --- | --- | ---
`orderId` | *true* | int |

## Edit order

```js
const data = {
  status,
  shipping,
}

client.editOrder(orderId, data)
```

param | required | type | -
--- | --- | --- | ---
`orderId` | *true* | int |
`data` | *false* | object | See below

key | required | type | default | -
--- | --- | --- | --- | ---
status | *false* | string | - | Must be an order status
shipping | *false* | number | - |

## List order messages

```js
client.listMessagesForOrder(orderId)
```

param | required | type | -
--- | --- | --- | ---
`orderId` | *true* | int |

## Send order message

```js
const options = {
  message,
  status,
}

client.sendMessageForOrder(orderId, options)
```

param | required | type | -
--- | --- | --- | ---
`orderId` | *true* | int |
`options` | *false* | object | See below

key | required | type | default | -
--- | --- | --- | --- | ---
message | *false* | string | - |
status | *false* | string | - | Must be an order status

# Fees

```js
client.getFee(price, currency)
```

param | required | type | -
--- | --- | --- | ---
`price` | *true* | float |
`currency`| *false* | string | Must be a [supported currency](https://github.com/aknorw/discojs/wiki/Static-methods#get-supported-currencies)

[See on Discogs API documentation](https://www.discogs.com/developers/#page:marketplace,header:marketplace-fee-with-currency)

# Price suggestions

```js
client.getPriceSuggestions(releaseId)
```

param | required | type | -
--- | --- | --- | ---
`releaseId` | *true* | int |

[See on Discogs API documentation](https://www.discogs.com/developers/#page:marketplace,header:marketplace-price-suggestions)
