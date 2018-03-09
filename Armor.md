- [Endpoints](#endpoints)
- [Fields](#fields)

# Endpoints
|Endpoint|Description|
|:---|:---|
|/armor|Returns a collection of all armor pieces.|
|/armor/{idOrSlug}|Returns an armor piece matching the specified ID or slug.|

# Fields
|Field|Type|Description|
|:---|:---|:---|
|id|Integer|The armor piece's ID|
|slug|String|A human readable unique identifier|
|name|String|The name of the armor piece|
|type|Enum&lt;[ArmorType](#armor-type)&gt;|The type of the armor piece|
|rank|Enum&lt;[ArmorRank](#armor-rank)&gt;|The rank of the armor piece|
|attributes|[Attributes](https://github.com/LartTyler/MHWDB-Docs/wiki/Attributes-Object)|An object describing how the armor affects player attributes|
|skills|Collection&lt;[SkillRank](https://github.com/LartTyler/MHWDB-Docs/wiki/Skill-Ranks)&gt;|A collection of skills that the armor provides|

## Armor Type
Armor type can be one of the following values:

- head
- chest
- gloves
- waist
- legs

## Armor Rank
Armor rank can be one of the following values:

- low
- high