- [Endpoints](#endpoints)
- [Fields](#fields)
    - [Armor Types](#armor-type)
    - [Armor Ranks](#armor-rank)
- [Examples](#examples)
    - [Retrieve all armor pieces](#retrieve-all-armor-pieces)
    - [Retrieve one armor piece by it's ID or slug](#retrieve-one-armor-piece-by-its-id-or-slug)
    - [Retrieve all high rank armor pieces](#retrieve-all-high-rank-armor-pieces)
    - [Retrieve all armor pieces with a base defense of 50 or more](#retrieve-all-armor-pieces-with-a-base-defense-of-50-or-more)
    - [Retrieve all armor with the "Master Mounter" skill](#retrieve-all-armor-pieces-with-the-master-mounter-skill)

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
|rarity|Integer|The armor piece's rarity|
|attributes|[Attributes](https://github.com/LartTyler/MHWDB-Docs/wiki/Attributes-Object)|An object describing how the armor affects player attributes|
|skills|Collection&lt;[SkillRank](https://github.com/LartTyler/MHWDB-Docs/wiki/Skill-Ranks)&gt;|A collection of skills that the armor provides|

A sample Armor object looks like this.

```json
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
  "rarity": 1,
  "id": 1,
  "slug": "leather-headgear",
  "attributes": {
    "defense": 2,
    "resistFire": 2
  }
}
```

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
### Retrieve all armor pieces:
```sh
curl -G https://mhw-db.com/armor
```

Output:
```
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
    "rarity": 1,
    "id": 1,
    "slug": "leather-headgear",
    "attributes": {
      "defense": 2,
      "resistFire": 2
    }
  },
  ...
]
```

### Retrieve one armor piece by it's ID or slug:
```sh
curl -G https://mhw-db.com/armor/1
curl -G https://mhw-db.com/armor/leather-headgear
```

Output:
```json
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
  "rarity": 1,
  "id": 1,
  "slug": "leather-headgear",
  "attributes": {
    "defense": 2,
    "resistFire": 2
  }
}
```

### Retrieve all high rank armor pieces:
```sh
curl -G https://mhw-db.com/armor \
  --data-urlencode 'q={"rank": "high"}'
```

Output:
```
[
  {
    "name": "Leather Headgear Alpha",
    "type": "head",
    "skills": [
      {
        "skill": 67,
        "level": 2,
        "description": "Extends the time until your stamina cap decreases by 60%.",
        "modifiers": [
          
        ],
        "id": 208,
        "slug": "hunger-resistance-rank-2"
      }
    ],
    "rank": "high",
    "rarity": 5,
    "id": 154,
    "slug": "leather-headgear-alpha",
    "attributes": {
      "defense": 32,
      "resistFire": 2
    }
  },
  ...
]
```

### Retrieve all armor pieces with a base defense of 50 or more:
```sh
curl -G https://mhw-db.com/armor \
  --data-urlencode 'q={"attributes.defense": {"$gte": 50}}'
```

Output:
```
[
  {
    "name": "Rath Heart Helm Alpha",
    "type": "head",
    "skills": [
      {
        "skill": 31,
        "level": 1,
        "description": "Poison buildup +5% Bonus: +10",
        "modifiers": [
          
        ],
        "id": 105,
        "slug": "poison-attack-rank-1"
      },
      {
        "skill": 69,
        "level": 1,
        "description": "Slightly extends evasion distance.",
        "modifiers": [
          
        ],
        "id": 215,
        "slug": "evade-extender-rank-1"
      }
    ],
    "rank": "high",
    "rarity": 6,
    "id": 361,
    "slug": "rath-heart-helm-alpha",
    "attributes": {
      "defense": 52,
      "resistFire": 3,
      "resistThunder": -3,
      "resistDragon": -4
    }
  },
  ...
]
```

### Retrieve all armor pieces with the "Master Mounter" skill
```sh
curl -G https://mhw-db.com/armor \
  --data-urlencode 'q={"skills.skill.name": "Master Mounter"}'
```

Output
```
[
  {
    "name": "Lumu Mail",
    "type": "chest",
    "skills": [
      {
        "skill": 49,
        "level": 1,
        "description": "Makes it easier to mount monsters and down mounted monsters.",
        "modifiers": [
          
        ],
        "id": 159,
        "slug": "master-mounter-rank-1"
      }
    ],
    "rank": "low",
    "rarity": 100,
    "id": 100,
    "slug": "lumu-mail",
    "attributes": {
      "defense": 20,
      "resistFire": -3,
      "resistWater": 2,
      "resistIce": 1
    }
  },
  ...
]
```