# Paginate

For methods that accept pagination parameters, the `pagination` object should look like the following:

```js
const paginationOpt = {
  page,
  perPage,
}
```

key | type | default | -
--- | --- | --- | ---
page | int | 1 | Must be > 0
perPage | int | 50 | Must be > 0 and <= 100

# Sort

For methods that accept sort parameters, the `sort` object should look like the following:

```js
const sortOpt = {
  by,
  order,
}
```

key | type | default | -
--- | --- | --- | ---
by | string | - | Depends on the method
order | string | `asc` | `asc` or `desc`
