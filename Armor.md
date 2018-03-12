- [Endpoints](#endpoints)
- [Fields](#fields)
    - [Armor Types](#armor-type)
    - [Armor Ranks](#armor-rank)
- [Examples](#examples)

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
An armor type is one of the following values:

- head
- chest
- gloves
- waist
- legs

## Armor Rank
An armor rank is one of the following values:

- low
- high

# Examples
**Retrieve all armor pieces:**
```sh
curl -G https://mhw-db.com/armor
```

Output:
```json
[
  {
    "name": "Leather Headgear",
    "type": "head",
    "skills": [
      {
        "skill": 67,
        "level": 1,
        "description": "Extends the time until your stamina cap decreases by 30%.",
        "modifiers": [
          
        ],
        "id": 207,
        "slug": "hunger-resistance-rank-1"
      }
    ],
    "rank": "low",
    "id": 1,
    "slug": "leather-headgear",
    "attributes": {
      "defense": 2,
      "resistFire": 2
    }
  },
  // ...
]
```