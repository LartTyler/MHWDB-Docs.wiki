- [Endpoints](#endpoints)
- [Fields](#fields)
    - [Set Bonus](#set-bonus)
    - [Set Bonus Rank](#set-bonus-rank)
- [Examples](#examples)
    - [Retrieve all armor sets](#retrieve-all-armor-sets)
    - [Retrieve an armor set by it's ID](#retrieve-an-armor-set-by-its-id)
    - [Retrieve all high rank armor sets](#retrieve-all-high-rank-armor-sets)

# Endpoints
|Endpoint|Description|
|:---|:---|
|/armor/sets|Returns a collection of all armor sets.|
|/armor/sets/{id}|Returns an armor set matching the specified ID.|

# Fields
|Field|Type|Description|
|:---|:---|:---|
|id|Integer|The ID of the armor set|
|name|String|The name of the armor set|
|rank|See [Armor Rank](https://github.com/LartTyler/MHWDB-Docs/wiki/Armor#armor-rank)|The rank of the armor set|
|pieces|Array&lt;[Armor](https://github.com/LartTyler/MHWDB-Docs/wiki/Armor)&gt;|An array of armor pieces that are part of the set|
|bonus|[SetBonus](#set-bonus) object or `null`|An object describing any skills granted by the armor set|

## Set Bonus
|Field|Type|Description|
|:---|:---|:---|
|id|Integer|The ID of the set bonus|
|name|String|The name of the set bonus|
|ranks|Array&lt;[SetBonusRank](#set-bonus-rank)&gt;|An array of skills granted by the set bonus|

## Set Bonus Rank
|Field|Type|Description|
|:---|:---|:---|
|pieces|Integer|The number of armor pieces needed to activate the skill|
|skill|[SkillRank](https://github.com/LartTyler/MHWDB-Docs/wiki/Skill-Ranks)|The skill granted by the rank of the set bonus|

A sample ArmorSet object looks like this (some fields are truncated).

```
{
  "id": 20,
  "name": "Anja",
  "rank": "low",
  "pieces": [
    {
      "id": 84,
      "slug": "anja-helm",
      "name": "Anja Helm",
      "type": "head",
      "rank": "low",
      "rarity": 3,
      "armorSet": 20,
      "attributes": {
        "defense": 20,
        ...
      },
      "skills": [
        {
          "id": 80,
          "slug": "fire-attack-rank-1",
          "level": 1,
          "description": "Fire attack +30",
          "modifiers": {
            "damageFire": 30
          },
          "skill": 26,
          "skillName": "Fire Attack"
        }
      ],
      "assets": {
        "imageMale": "https://assets.mhw-db.com/armor/...",
        "imageFemale": "https://assets.mhw-db.com/..."
      }
    },
    ...
  ],
  "bonus": {
    "id": 1,
    "name": "Anjanath Power",
    "ranks": [
      {
        "pieces": 3,
        "skill": {
          "id": 311,
          "slug": "adrenaline-rank-1",
          "level": 1,
          "description": "Temporarily reduces stamina depletion when health is at 40% or lower.",
          "modifiers": [],
          "skill": 112,
          "skillName": "Adrenaline"
        }
      }
    ]
  }
}
```

# Examples
### Retrieve all armor sets
```sh
curl -G https://mhw-db.com/armor/sets
```

Output:
```
[
  {
    "name": "Leather",
    "rank": "low",
    "pieces": [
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
        "armorSet": 1,
        "rarity": 1,
        "id": 1,
        "slug": "leather-headgear",
        "attributes": {
          "defense": 2,
          "resistFire": 2
        }
      },
      ...
    ],
    "id": 1
  },
  ...
]
```

### Retrieve an armor set by it's ID
```sh
curl -G https://mhw-db.com/armor/sets/1
```

Output:
```
{
  "name": "Leather",
  "rank": "low",
  "pieces": [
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
      "armorSet": 1,
      "rarity": 1,
      "id": 1,
      "slug": "leather-headgear",
      "attributes": {
        "defense": 2,
        "resistFire": 2
      }
    },
    ...
  ],
  "id": 1
}
```

### Retrieve all high rank armor sets
```sh
curl -G https://mhw-db.com/armor/sets --data-urlencode 'q={"rank": "high"}'
```

Output:
```
[
  {
    "name": "Leather Alpha",
    "rank": "high",
    "pieces": [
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
        "armorSet": 34,
        "rarity": 5,
        "id": 154,
        "slug": "leather-headgear-alpha",
        "attributes": {
          "defense": 32,
          "resistFire": 2
        }
      },
      ...
    ],
    "id": 34
  },
  ...
]
```