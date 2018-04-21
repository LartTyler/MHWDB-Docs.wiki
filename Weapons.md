- [Endpoints](#endpoints)
- [Fields](#fields)
    - [Slots](#slots)
    - [Crafting](#crafting)
    - [Material Cost](#material-cost)
    - [Sharpness Information](#sharpness-information)
    - [Weapon Types](#weapon-types)
- [Examples](#examples)
    - [Retrieve all weapons](#retrieve-all-weapons)
    - [Retrieve weapon by ID or slug](#retrieve-weapon-by-id-or-slug)
    - [Retrieve weapon by type](#retrieve-weapon-by-type)
    - [Retrieve weapons by minimum attack value](#retrieve-weapons-by-minimum-attack-value)
    - [Retrieve all fire element weapons](#retrieve-all-fire-element-weapons)
    - [Retrieve weapons with white sharpness](#retrieve-weapons-with-white-sharpness)
    - [Retrieve weapons that are craftable](#retrieve-weapons-that-are-craftable)
    - [Retrieve weapons that upgrade using Deviljho materials](#retrieve-weapons-that-upgrade-using-deviljho-materials)

# Endpoints
|Endpoint|Description|
|:---|:---|
|/weapons|Returns a collection of all weapons.|
|/weapons/{idOrSlug}|Returns a weapon with the specified ID or slug.|

# Fields
|Field|Type|Description|
|:---|:---|:---|
|id|Integer|The weapon's ID|
|slug|String|A human readable unique identifier|
|name|String|The weapon's name|
|type|Enum&lt;[WeaponType](#weapon-types)&gt;|The type of the weapon|
|rarity|Integer|The weapon's rarity level|
|slots|See [Slots](#slots)|Decoration slot information|
|attributes|See [Attributes](https://github.com/LartTyler/MHWDB-Docs/wiki/Attributes-Object)|An object describing the attributes of the weapon|
|crafting|See [Crafting](#crafting)|An object containing crafting information for this weapon|

## Slots
The `slots` field is an array of objects with the following structure.

|Field|Type|Description|
|:---|:---|:---|
|rank|Integer|The rank of the slot|

There may be between 0 and 3 items in the `slots` array, representing the slot layout of the slots on the armor.

## Crafting
|Field|Type|Description|
|:---|:---|:---|
|craftable|Boolean|Whether or not the item can be directly crafted|
|previous|Integer|The ID of the weapon the weapon upgrades from, or `null` if the weapon is at the top of the upgrade tree|
|branches|Array&lt;Integer&gt;|An array of weapon IDs that the weapon can upgrade into|
|craftingMaterials|Array&lt;[MaterialCost](#material-cost)&gt;|An array containing crafting cost information|
|upgradeMaterials|Array&lt;[MaterialCost](#material-cost)&gt;|An array containing upgrade cost information|

## Material Cost
A material cost object contains two fields, the `quantity` field which indicates how many of the item is needed, and the `item` field, which describes the needed item.

|Field|Type|Description|
|:---|:---|:---|
|quantity|Integer|The quantity of the material required|
|item|[Item](https://github.com/LartTyler/MHWDB-Docs/wiki/Items)|The item required|

## Sharpness Information
There are several attributes on weapons that are prefixed by "sharpness", followed by a color; one of red, orange, yellow, green, blue or white, in order of ascending sharpness. Each number can be between 0 and 100, and in total, they will never exceed 100.

## Weapon Types
A weapon type is one of the following values:

- great-sword
- long-sword
- sword-and-shield
- dual-blades
- hammer
- hunting-horn
- lance
- gunlance
- switch-axe
- charge-blade
- insect-glaive
- light-bowgun
- heavy-bowgun
- bow

# Examples
A full Weapon object will look something like this:
```
{
  "id": 878,
  "slug": "flammenkaefer",
  "name": "Flammenkaefer",
  "type": "insect-glaive",
  "rarity": 3,
  "attributes": {
    "attack": 403,
    "elementDamage": 210,
    "elementType": "Fire",
    "boostType": "Blunt Boost",
    "sharpnessRed": 30,
    "sharpnessOrange": 17,
    "sharpnessYellow": 8,
    "sharpnessGreen": 7
  },
  "crafting": {
    "craftable": true,
    "previous": 870,
    "branches": [
      879
    ],
    "craftingMaterials": [
      {
        "quantity": 5,
        "item": {
          "id": 265,
          "name": "Anjanath Fang",
          "description": "Anjanath material. Obtained by breaking its head. Sharp, used in many weapons.",
          "rarity": 0,
          "sellPrice": 0,
          "buyPrice": 0,
          "carryLimit": 0
        }
      },
      ...
    ],
    "upgradeMaterials": [
      {
        "quantity": 3,
        "item": {
          "id": 265,
          "name": "Anjanath Fang",
          "description": "Anjanath material. Obtained by breaking its head. Sharp, used in many weapons.",
          "rarity": 0,
          "sellPrice": 0,
          "buyPrice": 0,
          "carryLimit": 0
        }
      },
      ...
    ]
  }
}
```

### Retrieve all weapons
```sh
curl -G https://mhw-db.com/weapons
```

```
[
  {
    "id": 1,
    "slug": "buster-sword-1",
    "name": "Buster Sword 1",
    "type": "great-sword",
    "rarity": 1,
    "attributes": {
      "attack": 384,
      "sharpnessRed": 25,
      "sharpnessOrange": 12,
      "sharpnessYellow": 13
    },
    "crafting": {
      "craftable": true,
      "previous": null,
      "branches": [
        2
      ],
      "craftingMaterials": [
        {
          "quantity": 1,
          "item": {
            "id": 116,
            "name": "Iron Ore",
            "description": "Ore that can be smelted into metal and used for many different purposes.",
            "rarity": 0,
            "sellPrice": 0,
            "buyPrice": 0,
            "carryLimit": 0
          }
        }
      ],
      "upgradeMaterials": []
    }
  },
  ...
]
```

### Retrieve weapon by ID or slug
```sh
curl -G https://mhw-db.com/weapons/1
curl -G https://mhw-db.com/weapons/buster-sword-1
```

Output:
```json
{
  "id": 1,
  "slug": "buster-sword-1",
  "name": "Buster Sword 1",
  "type": "great-sword",
  "rarity": 1,
  "attributes": {
    "attack": 384,
    "sharpnessRed": 25,
    "sharpnessOrange": 12,
    "sharpnessYellow": 13
  },
  "crafting": {
    "craftable": true,
    "previous": null,
    "branches": [
      2
    ],
    "craftingMaterials": [
      {
        "quantity": 1,
        "item": {
          "id": 116,
          "name": "Iron Ore",
          "description": "Ore that can be smelted into metal and used for many different purposes.",
          "rarity": 0,
          "sellPrice": 0,
          "buyPrice": 0,
          "carryLimit": 0
        }
      }
    ],
    "upgradeMaterials": []
  }
}
```

### Retrieve weapon by type
```sh
curl -G https://mhw-db.com/weapons --data-urlencode 'q={"type": "insect-glaive"}'
```

Output:
```
[
  {
    "id": 831,
    "slug": "iron-blade-1",
    "name": "Iron Blade 1",
    "type": "insect-glaive",
    "rarity": 1,
    "attributes": {
      "attack": 248,
      "boostType": "Sever Boost",
      "sharpnessRed": 22,
      "sharpnessOrange": 13,
      "sharpnessYellow": 15
    },
    "crafting": {
      "craftable": true,
      "previous": null,
      "branches": [
        832
      ],
      "craftingMaterials": [
        {
          "quantity": 1,
          "item": {
            "id": 116,
            "name": "Iron Ore",
            "description": "Ore that can be smelted into metal and used for many different purposes.",
            "rarity": 0,
            "sellPrice": 0,
            "buyPrice": 0,
            "carryLimit": 0
          }
        }
      ],
      "upgradeMaterials": []
    }
  },
  ...
]
```

### Retrieve weapons by minimum attack value
```sh
curl -G https://mhw-db.com/weapons --data-urlencode 'q={"attributes.attack": {"$gte": 500}}'
```

Output:
```
[
  {
    "id": 4,
    "slug": "buster-blade-1",
    "name": "Buster Blade 1",
    "type": "great-sword",
    "rarity": 3,
    "attributes": {
      "attack": 576,
      "sharpnessRed": 17,
      "sharpnessOrange": 13,
      "sharpnessYellow": 20,
      "sharpnessGreen": 12
    },
    "crafting": {
      "craftable": false,
      "previous": 3,
      "branches": [
        5
      ],
      "craftingMaterials": [],
      "upgradeMaterials": [
        {
          "quantity": 2,
          "item": {
            "id": 118,
            "name": "Dragonite Ore",
            "description": "An ore that yields metal superior to that of Machalite. Invaluable for making durable armor.",
            "rarity": 0,
            "sellPrice": 0,
            "buyPrice": 0,
            "carryLimit": 0
          }
        },
        ...
      ]
    }
  },
  ...
]
```

### Retrieve all fire element weapons
```sh
curl -G https://mhw-db.com/weapons --data-urlencode 'q={"attributes.elementType": "fire"}'
```

Output:
```
[
  {
    "id": 31,
    "slug": "lava-blaze-1",
    "name": "Lava Blaze 1",
    "type": "great-sword",
    "rarity": 6,
    "attributes": {
      "attack": 768,
      "slotsRank2": 1,
      "slotsRank1": 1,
      "elementDamage": 270,
      "elementType": "Fire",
      "sharpnessRed": 25,
      "sharpnessOrange": 12,
      "sharpnessYellow": 13,
      "sharpnessGreen": 20,
      "sharpnessBlue": 5
    },
    "crafting": {
      "craftable": false,
      "previous": 28,
      "branches": [
        32
      ],
      "craftingMaterials": [],
      "upgradeMaterials": [
        {
          "quantity": 2,
          "item": {
            "id": 389,
            "name": "Lavasioth Fang+",
            "description": "Rare Lavasioth material. Obtained by breaking its head. Sharp, used in many weapons.",
            "rarity": 0,
            "sellPrice": 0,
            "buyPrice": 0,
            "carryLimit": 0
          }
        },
        ...
      ]
    }
  },
  ...
]
```

### Retrieve weapons with white sharpness
```sh
curl -G https://mhw-db.com/weapons --data-urlencode 'q={"attributes.sharpnessWhite": {"$exists": true}}'
```

Output:
```
[
  {
    "id": 86,
    "slug": "xeno-maliq",
    "name": "Xeno Maliq",
    "type": "great-sword",
    "rarity": 8,
    "attributes": {
      "attack": 816,
      "slotsRank3": 2,
      "elementDamage": 210,
      "elementType": "Dragon",
      "sharpnessRed": 32,
      "sharpnessOrange": 8,
      "sharpnessYellow": 15,
      "sharpnessGreen": 20,
      "sharpnessBlue": 10,
      "sharpnessWhite": 2
    },
    "crafting": {
      "craftable": false,
      "previous": 83,
      "branches": [],
      "craftingMaterials": [],
      "upgradeMaterials": [
        {
          "quantity": 4,
          "item": {
            "id": 441,
            "name": "Xeno'jiiva Claw",
            "description": "A rare Xeno'jiiva claw, said to cleave soul from flesh.",
            "rarity": 0,
            "sellPrice": 0,
            "buyPrice": 0,
            "carryLimit": 0
          }
        },
        ...
      ]
    }
  },
  ...
]
```

### Retrieve weapons that are craftable
```sh
curl -G https://mhw-db.com/weapons --data-urlencode 'q={"crafting.craftable": true}'
```

Output:
```
[
  {
    "id": 1,
    "slug": "buster-sword-1",
    "name": "Buster Sword 1",
    "type": "great-sword",
    "rarity": 1,
    "attributes": {
      "attack": 384,
      "sharpnessRed": 25,
      "sharpnessOrange": 12,
      "sharpnessYellow": 13
    },
    "crafting": {
      "craftable": true,
      "previous": null,
      "branches": [
        2
      ],
      "craftingMaterials": [
        {
          "quantity": 1,
          "item": {
            "id": 116,
            "name": "Iron Ore",
            "description": "Ore that can be smelted into metal and used for many different purposes.",
            "rarity": 0,
            "sellPrice": 0,
            "buyPrice": 0,
            "carryLimit": 0
          }
        },
        ...
      ],
      "upgradeMaterials": []
    }
  },
  ...
]
```

### Retrieve weapons that upgrade using Deviljho materials
```sh
curl -G https://mhw-db.com/weapons \
--data-urlencode 'q={"crafting.upgradeMaterials.item.name":{"$like": "%Deviljho%"}}'
```

Output:
```
[
  {
    "id": 1151,
    "slug": "anguish",
    "name": "Anguish",
    "type": "great-sword",
    "rarity": 7,
    "attributes": {
      "attack": 1104,
      "elementDamage": 240,
      "elementType": "Dragon",
      "sharpnessRed": 15,
      "sharpnessOrange": 30,
      "sharpnessYellow": 20,
      "sharpnessGreen": 15,
      "sharpnessBlue": 7
    },
    "crafting": {
      "craftable": false,
      "previous": 1150,
      "branches": [],
      "craftingMaterials": [],
      "upgradeMaterials": [
        {
          "quantity": 1,
          "item": {
            "id": 523,
            "name": "Deviljho Gem",
            "description": "A rare gem said to have formed iwithin Deviljho tissue. Used to dramaticaly improve gear.",
            "rarity": 0,
            "sellPrice": 0,
            "buyPrice": 0,
            "carryLimit": 0
          }
        },
        ...
      ]
    }
  },
  ...
]
```