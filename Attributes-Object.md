An attributes object is a collection of key-value pairs describing attributes in the game. When used on armor or weapons, for example, it describes the attributes attached to the item. When used on skill ranks, it describes which player attributes are changed by the skill.

# Example
```json
{
  "attributes": {
    "defense": 40,
    "resistFire": 10,
    "resistIce": -5
  }
}
```

# Possible Attributes
|Name|Type|Restrictions|
|:---|:---|:---|
|health|Integer|None|
|stamina|Integer|None|
|slotsRank1|Integer|[Armor](https://github.com/LartTyler/MHWDB-Docs/wiki/Armor) / [Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|slotsRank2|Integer|[Armor](https://github.com/LartTyler/MHWDB-Docs/wiki/Armor) / [Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|slotsRank3|Integer|[Armor](https://github.com/LartTyler/MHWDB-Docs/wiki/Armor) / [Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|requiredGender|String|[Armor](https://github.com/LartTyler/MHWDB-Docs/wiki/Armor) Only|
|sharpnessBonus|Integer|[Skills](https://github.com/LartTyler/MHWDB-Docs/wiki/Skills) Only|
|damage|Integer|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) / [Skills](https://github.com/LartTyler/MHWDB-Docs/wiki/Skills) Only|
|damageFire|Integer|[Skills](https://github.com/LartTyler/MHWDB-Docs/wiki/Skills) Only|
|damageWater|Integer|[Skills](https://github.com/LartTyler/MHWDB-Docs/wiki/Skills) Only|
|damageIce|Integer|[Skills](https://github.com/LartTyler/MHWDB-Docs/wiki/Skills) Only|
|damageThunder|Integer|[Skills](https://github.com/LartTyler/MHWDB-Docs/wiki/Skills) Only|
|damageDragon|Integer|[Skills](https://github.com/LartTyler/MHWDB-Docs/wiki/Skills) Only|