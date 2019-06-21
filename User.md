# Inventory

```js
const options = {
  username,
  status,
  pagination,
  sort,
}

client.getInventory(options)
```

param | required | type | -
--- | --- | --- | ---
`options` | *false* | object | See below

key | required | type | default | -
--- | --- | --- | --- | ---
username | *true* | string | - |
status | *false* | string | - | Must be `All`, `Deleted`, `Draft`, `Expired`, `For Sale`, `Sold`, `Suspended` or `Violation`
pagination | *false* | object | - | See [paginate](https://github.com/aknorw/discojs/wiki/Utils#paginate)
sort | *false* | object | - | See [sort](https://github.com/aknorw/discojs/wiki/Utils#sort) - by `listed` (default), `price`, `item`, `artist`, `label`, `catno`, `audio`, `status` or `location`

[See on Discogs API documentation](https://www.discogs.com/developers/#page:marketplace,header:marketplace-inventory)

# Identity

## Get identity

```js
client.getIdentity()
```

[See on Discogs API documentation](https://www.discogs.com/developers/#page:user-identity,header:user-identity-identity)

## Profile

[See on Discogs API documentation](https://www.discogs.com/developers/#page:user-identity,header:user-identity-profile)

### Get profile

```js
client.getProfile(username)
```

param | required | type | -
--- | --- | --- | ---
`username` | *true* | string |

### Edit profile

```js
const data = {
  name,
  homepage,
  location,
  profile,
  currency,
}

client.editProfile(username, data)
```

param | required | type | -
--- | --- | --- | ---
`username` | *true* | string |
`data` | *true* | object | See below

key | required | type | default | -
--- | --- | --- | --- | ---
name | *false* | string | - |
homepage | *false* | string | - |
location | *false* | string | - |
profile | *false* | string | - |
currency | *false* | string | - | Must be a [supported currency](https://github.com/aknorw/discojs/wiki/Static-methods#get-supported-currencies)

## Submissions

```js
client.getSubmissionsForUser(username, pagination)
```

param | required | type | -
--- | --- | --- | ---
`username` | *true* | string |
`pagination`| *false* | object | See [paginate](https://github.com/aknorw/discojs/wiki/Utils#paginate)

[See on Discogs API documentation](https://www.discogs.com/developers/#page:user-identity,header:user-identity-user-submissions)

## Contributions

```js
client.getContributionsForUser(username, pagination, sort)
```

param | required | type | -
--- | --- | --- | ---
`username` | *true* | string |
`pagination`| *false* | object | See [paginate](https://github.com/aknorw/discojs/wiki/Utils#paginate)
`sort` | *false* | object | See [sort](https://github.com/aknorw/discojs/wiki/Utils#sort) - by `label` (default), `artist`, `title`, `catno`, `format`, `rating`, `year` or `added`

[See on Discogs API documentation](https://www.discogs.com/developers/#page:user-identity,header:user-identity-user-contributions)

# Collection

## Folders

### List folders

```js
client.listFoldersForUser(username)
```

param | required | type | -
--- | --- | --- | ---
`username` | *true* | string |

[See on Discogs API documentation](https://www.discogs.com/developers/#page:user-collection,header:user-collection-collection-get)

### Get folder

```js
client.getFolderForUser(username, folderId)
```

param | required | type | -
--- | --- | --- | ---
`username` | *true* | string |
`folderId` | *true* | int |

[See on Discogs API documentation](https://www.discogs.com/developers/#page:user-collection,header:user-collection-collection-folder-get)

### Edit folder

```js
client.editFolderForUser(username, folderId, name)
```

param | required | type | -
--- | --- | --- | ---
`username` | *true* | string |
`folderId` | *true* | int |
`name` | *true* | string |

[See on Discogs API documentation](https://www.discogs.com/developers/#page:user-collection,header:user-collection-collection-folder-post)

### Remove folder

```js
client.removeFolderForUser(username, folderId)
```

param | required | type | -
--- | --- | --- | ---
`username` | *true* | string |
`folderId` | *true* | int |

[See on Discogs API documentation](https://www.discogs.com/developers/#page:user-collection,header:user-collection-collection-folder-delete)

### Create folder

```js
client.createFolderForUser(username, name)
```

param | required | type | -
--- | --- | --- | ---
`username` | *true* | string |
`name` | *true* | string |

[See on Discogs API documentation](https://www.discogs.com/developers/#page:user-collection,header:user-collection-collection-post)

### Get items in folder

```js
client.getItemsInFolderForUser(username, folderId, pagination, sort)
```

param | required | type | -
--- | --- | --- | ---
`username` | *true* | string |
`folderId` | *true* | int |
`pagination`| *false* | object | See [paginate](https://github.com/aknorw/discojs/wiki/Utils#paginate)
`sort` | *false* | object | See [sort](https://github.com/aknorw/discojs/wiki/Utils#sort) - by `label`, `artist`, `title`, `catno`, `format`, `rating`, `year` or `added`

[See on Discogs API documentation](https://www.discogs.com/developers/#page:user-collection,header:user-collection-collection-items-by-folder)

## Custom fields

```js
client.getCustomFields(username)
```

param | required | type | -
--- | --- | --- | ---
`username` | *true* | string |

[See on Discogs API documentation](https://www.discogs.com/developers/#page:user-collection,header:user-collection-list-custom-fields)

## Collection value

```js
client.getValue(username)
```

param | required | type | -
--- | --- | --- | ---
`username` | *true* | string |

[See on Discogs API documentation](https://www.discogs.com/developers/#page:user-collection,header:user-collection-collection-value)

# Wantlist

## Get wantlist

```js
client.getWantlist(username, pagination)
```

param | required | type | -
--- | --- | --- | ---
`username` | *true* | string |
`pagination`| *false* | object | See [paginate](https://github.com/aknorw/discojs/wiki/Utils#paginate)

[See on Discogs API documentation](https://www.discogs.com/developers/#page:user-wantlist,header:user-wantlist-wantlist)

## Add to wantlist

```js
const options = {
  username,
  releaseId,
  notes,
  rating,
}

client.addToWantlist(options)
```

param | required | type | -
--- | --- | --- | ---
`options` | *true* | object | See below

key | required | type | default | -
--- | --- | --- | --- | ---
username | *true* | string | - |
releaseId | *true* | int | - |
notes | *false* | string | - |
rating | *false* | int | 0 | From 0 to 5

[See on Discogs API documentation](https://www.discogs.com/developers/#page:user-wantlist,header:user-wantlist-add-to-wantlist)

## Remove from wantlist

```js
client.removeFromWantlist(username, releaseId)
```

param | required | type | -
--- | --- | --- | ---
`username` | *true* | string |
`releaseId`| *true* | int |

[See on Discogs API documentation](https://www.discogs.com/developers/#page:user-wantlist,header:user-wantlist-add-to-wantlist-delete)

# Lists

```js
client.getListsForUser(username, pagination)
```

param | required | type | -
--- | --- | --- | ---
`username` | *true* | string |
`pagination`| *false* | object | See [paginate](https://github.com/aknorw/discojs/wiki/Utils#paginate)

[See on Discogs API documentation](https://www.discogs.com/developers/#page:user-lists,header:user-lists-user-lists)