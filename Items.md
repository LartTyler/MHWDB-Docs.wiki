- [Endpoints](#endpoints)
- [Fields](#fields)
- [Example](#examples)
    - [Retrieve all items](#retrieve-all-items)
    - [Retrieve item by ID](#retrieve-item-by-id)
    - [Retrieve items containing the string "Deviljho"](#retrieve-items-containing-the-string-deviljho)

# Endpoints
|Endpoint|Description|
|:---|:---|
|/items|Returns a collection of all items.|
|/items/{id}|Returns an item matching the specified ID.|

# Fields
|Field|Type|Description|
|:---|:---|:---|
|id|Integer|The item's ID|
|name|String|The item's name|
|description|String|A description of the item|
|rarity|Integer|The item's rarity; a value of 0 indicates that the rarity is not yet available via the API|
|sellPrice|Integer|How much the item may be sold for; a value of 0 indicates the item may not be sold, or that the sell price is not yet available via the API|
|buyPrice|Integer|How much the item may be bought for; a value of 0 indicates the item may not be bought, or that the buy price is not yet available via the API|
|carryLimit|Integer|The maximum amount that may be in the player's inventory; a value of 0 means that the item has no carry limit|

# Examples
### Retrieve all items
```sh
curl -G https://mhw-db.com/items
```

Output:
```
[
  {
    "name": "Potion",
    "description": "Restores a small amount of health.",
    "rarity": 1,
    "sellPrice": 8,
    "buyPrice": 0,
    "carryLimit": 10,
    "id": 1
  },
  ...
]
```

### Retrieve item by ID
```sh
curl -G https://mhw-db.com/items/1
```

Output:
```json
{
  "name": "Potion",
  "description": "Restores a small amount of health.",
  "rarity": 1,
  "sellPrice": 8,
  "buyPrice": 0,
  "carryLimit": 10,
  "id": 1
}
```

### Retrieve items containing the string "Deviljho"
```sh
curl -G https://mhw-db.com/items \
--data-urlencode 'q={"name": {"$like": "%Deviljho%"}}'
```

Output:
```
[
  {
    "name": "Deviljho Scale",
    "description": "Rare Deviljho material. Mostly obtained by carving. Broadly used for many purposes.",
    "rarity": 0,
    "sellPrice": 0,
    "buyPrice": 0,
    "carryLimit": 0,
    "id": 516
  },
  ...
]
```