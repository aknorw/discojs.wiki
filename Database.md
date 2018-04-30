# Search

```js
client.searchDatabase(options, pagination)
```

param | required | type | -
--- | --- | --- | ---
`options` | *false* | object | See below
`pagination`| *false* | object | See [paginate](https://github.com/aknorw/discojs/wiki/Utils#paginate)

[See on Discogs API documentation](https://www.discogs.com/developers/#page:database,header:database-search)

## Search options

```js
client.searchDatabase({
  query,
  type,
  title,
  releaseTitle,
  credit,
  artist,
  anv,
  label,
  genre,
  style,
  country,
  year,
  format,
  catno,
  barcode,
  track,
  submitter,
  contributor,
})
```

key | type | -
--- | --- | ---
query | string |
type | string | One of `release`, `master`, `artist`, `label`
title | string |
releaseTitle | string |
credit | string |
artist | string |
anv | string |
label | string |
genre | string |
style | string |
country | string |
year | string or int |
format | string |
catno | string |
barcode | string |
track | string |
submitter | string |
contributor | string |

# Releases

## Get release

```js
client.getRelease(releaseId, currency)
```

param | required | type | -
--- | --- | --- | ---
`releaseId` | *true* | int |
`currency`| *false* | string | Must be a [supported currency](https://github.com/aknorw/discojs/wiki/Static-methods#get-supported-currencies)

[See on Discogs API documentation](https://www.discogs.com/developers/#page:database,header:database-release)

## Search release

```js
client.searchRelease(query, options, pagination)
```

param | required | type | -
--- | --- | --- | ---
`query` | *true* | string |
`options` | *false* | object | See [search options](https://github.com/aknorw/discojs/wiki/Database#search-options)
`pagination` | *false* | object | See [paginate](https://github.com/aknorw/discojs/wiki/Utils#paginate)

# Masters

## Get master release

```js
client.getMaster(masterId)
```

param | required | type
--- | --- | ---
`masterId` | *true* | int

[See on Discogs API documentation](https://www.discogs.com/developers/#page:database,header:database-master-release)

## List versions for master release

```js
client.getVersionsForMaster(masterId, pagination)
```

param | required | type | -
--- | --- | --- | ---
`masterId` | *true* | int |
`pagination` | *false* | object | See [paginate](https://github.com/aknorw/discojs/wiki/Utils#paginate)

[See on Discogs API documentation](https://www.discogs.com/developers/#page:database,header:database-master-release-versions)

# Artists

## Get artist

```js
client.getArtist(artistId)
```

param | required | type
--- | --- | ---
`artistId` | *true* | int

[See on Discogs API documentation](https://www.discogs.com/developers/#page:database,header:database-artist)

## List releases for artist

```js
client.getReleasesForArtist(artistId, pagination, sort)
```

param | required | type | -
--- | --- | --- | ---
`artistId` | *true* | int |
`pagination` | *false* | object | See [paginate](https://github.com/aknorw/discojs/wiki/Utils#paginate)
`sort` | *false* | object | See [sort](https://github.com/aknorw/discojs/wiki/Utils#sort) - by `year` (default), `title` or `format`

[See on Discogs API documentation](https://www.discogs.com/developers/#page:database,header:database-artist-releases)

## Search artist

```js
client.searchArtist(query, options, pagination)
```

param | required | type | -
--- | --- | --- | ---
`query` | *true* | string |
`options` | *false* | object | See [search options](https://github.com/aknorw/discojs/wiki/Database#search-options)
`pagination` | *false* | object | See [paginate](https://github.com/aknorw/discojs/wiki/Utils#paginate)

# Labels

## Get label

```js
client.getLabel(labelId)
```

param | required | type
--- | --- | ---
`labelId` | *true* | int

[See on Discogs API documentation](https://www.discogs.com/developers/#page:database,header:database-label)

## List releases for label

```js
client.getReleasesForLabel(labelId, pagination)
```

param | required | type | -
--- | --- | --- | ---
`labelId` | *true* | int |
`pagination` | *false* | object | See [paginate](https://github.com/aknorw/discojs/wiki/Utils#paginate)

[See on Discogs API documentation](https://www.discogs.com/developers/#page:database,header:database-all-label-releases)

## Search label

```js
client.searchLabel(query, options, pagination)
```

param | required | type | -
--- | --- | --- | ---
`query` | *true* | string |
`options` | *false* | object | See [search options](https://github.com/aknorw/discojs/wiki/Database#search-options)
`pagination` | *false* | object | See [paginate](https://github.com/aknorw/discojs/wiki/Utils#paginate)
