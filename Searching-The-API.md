# Searching
Any endpoint can be searched by passing a `q` parameter in the URL, i.e. `/skills?q=...`. The value of `q` should be a MongoDB-style [query document](https://docs.mongodb.com/manual/tutorial/query-documents/). For those that are not familiar with Mongo query documents, a short explanation can be found below.

# Query Document
A "query document" is simply a JSON object that defines fields and values to search by. For example, a request to
`http://mhw-db.com/skills?q={"name":"Poison%20Resistance"}` would return a collection containing all skills whose name matched the string "Poison Resistance" exactly.

You can also search fields that are related or nested in an object. A request to `http://mhw-db.com/skills?q={"ranks.level":3}` would return a collection containing all skills that have a rank of 3. A request to `http://mhw-db.com/armor?q={"attributes.defense":40}` would return all armor that has exactly 40 defense.

You can enhance your searches by using operators in your document, a list of which [can be found here](#operators). For example, a request to `http://mhw-db.com/armor?q={"attributes.defense":{"$gt":50}}` would return any armor with a defense that is greater than 50.

# Operators
An operator starts with a dollar sign, and allows you to perform more than just equality checks on data.

- [$and](#and)
- [$or](#or)
- [$gt](#gt)
- [$gte](#gte)
- [$lt](#lt)
- [$lte](#lte)
- [$eq](#eq)

## $and
The `$and` operator takes an array of query documents, each of which will be joined by an "AND" clause.

```json
{
  "$and": [
    {
      "rank": "high"
    },
    {
      "attributes.defense": 40
    }
  ]
}
```

The above document, applied to the `/armor` endpoint, would find only armor that has a `rank` equal to "high, and a defense attribute of 40.

By default, consecutive expressions are joined by an `$and` operator, so in most cases it's not necessary to use `$and` to join expressions. The above document could be shortened to the following, and would yield the same results.

```json
{
  "rank": "high",
  "attributes.defense": 40
}
```

## $or
The `$or` operator functions exactly like the [`$and operator`](#and), except it joins expressions using "OR".

```json
{
  "$or": [
    {
      "rank": "high"
    },
    {
      "attributes.defense": 40
    }
  ]
}
```

The example above would return all armor that is high rank, or has a defense attribute of 40.

## $gt
The `$gt` operator changes the field comparison to greater than.

```json
{
  "attributes.defense": {
    "$gt": 40
  }
}
```

The example above would return any armor where `attributes.defense > 40`.

## $gte
The `$gte` operator changes the field comparison to greater than or equal to.

```json
{
  "attributes.defense": {
    "$gte": 40
  }
}
```

The example above would return any armor where `attributes.defense >= 40`.

## $lt
The `$lt` operator changes the field comparison to less than.

```json
{
  "attributes.defense": {
    "$lt": 40
  }
}
```

The example above would return any armor where `attributes.defense < 40`.

## $lte
The `$lte` operator changes the field comparison to less than or equal to.

```json
{
  "attributes.defense": {
    "$lte": 40
  }
}
```

The example above would return any armor where `attributes.defense <= 40`.

## $eq
The `$eq` operator is a simple field equality check.

```json
{
  "attributes.defense": 40
}
```

The example above would return any armor where `attributes.defense = 40`.