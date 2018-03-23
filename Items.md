- [Endpoints](#endpoints)
- [Fields](#fields)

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