- [Endpoints](#endpoints)
- [Fields](#fields)

# Endpoints
|Endpoint|Description|
|:---|:---|
|/decorations|Returns a collection of all decorations.|
|/decorations/{idOrSlug}|Returns a decoration matching the specified ID or slug.|

# Fields
|Field|Type|Description|
|:---|:---|:---|
|id|Integer|The decoration's ID|
|slug|String|A human readable unique identifier|
|name|String|The name of the decoration|
|rarity|Integer|The decoration's rarity level|
|slot|Integer|The decoration slot that the decoration fits into|
|skill|Integer|The ID of the skill that the decoration provides|