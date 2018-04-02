- [Endpoints](#endpoints)
- [Fields](#fields)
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

A sample ArmorSet object looks like this.

```json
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
    {
      "name": "Leather Mail",
      "type": "chest",
      "skills": [
        
      ],
      "rank": "low",
      "armorSet": 1,
      "rarity": 1,
      "id": 2,
      "slug": "leather-mail",
      "attributes": {
        "defense": 2,
        "resistFire": 2
      }
    },
    {
      "name": "Leather Gloves",
      "type": "gloves",
      "skills": [
        
      ],
      "rank": "low",
      "armorSet": 1,
      "rarity": 1,
      "id": 3,
      "slug": "leather-gloves",
      "attributes": {
        "defense": 2,
        "resistFire": 2
      }
    },
    {
      "name": "Leather Belt",
      "type": "waist",
      "skills": [
        
      ],
      "rank": "low",
      "armorSet": 1,
      "rarity": 1,
      "id": 4,
      "slug": "leather-belt",
      "attributes": {
        "defense": 2,
        "resistFire": 2
      }
    },
    {
      "name": "Leather Trousers",
      "type": "legs",
      "skills": [
        
      ],
      "rank": "low",
      "armorSet": 1,
      "rarity": 1,
      "id": 5,
      "slug": "leather-trousers",
      "attributes": {
        "defense": 2,
        "resistFire": 2
      }
    }
  ],
  "id": 1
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
```json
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