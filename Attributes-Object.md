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
|attack|Integer|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|affinity|Integer|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|damageType|See [Damage Types](#damage-types)|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|elderseal|See [Elderseal Types](#elderseal-types)|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|elementType|See [Element Types](#element-types)|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|elementDamage|Integer|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|elementHidden|Boolean|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|elementType2|See [Element Types](#element-types)|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) with dual elements only|
|elementDamage2|Integer|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) with dual elements only|
|elementHidden2|Boolean|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) with dual elements only|
|sharpnessRed|Integer|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|sharpnessOrange|Integer|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|sharpnessYellow|Integer|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|sharpnessGreen|Integer|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|sharpnessBlue|Integer|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|sharpnessWhite|Integer|[Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|boostType|See [Boost Types](#boost-types)|Insect Glaive [Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|shellingType|See [Shelling Types](#shelling-types)|Gunlance [Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|phialType|See [Phial Types](#phial-types)|Switch Axe and Charge Blade [Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|coatings|An array of [Coating Types](#coating-types)|Bow [Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|ammoCapacities|See [Ammo Capacities](#ammo-capacities)|Bowgun [Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|deviation|See [Deviation](#deviations)|Bowgun [Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|specialAmmo|See [Special Ammo Types](#special-ammo-types)|Bowgun [Weapons](https://github.com/LartTyler/MHWDB-Docs/wiki/Weapons) Only|
|defense|Integer|**Deprecated!** This field will be removed on May 5th, 2018. Use the [`defense`](https://github.com/LartTyler/MHWDB-Docs/wiki/Armor#fields) field on Armor instead|
|resistFire|Integer|**Deprecated!** This field will be removed on May 5th, 2018. Use the [`resistances`](https://github.com/LartTyler/MHWDB-Docs/wiki/Armor#fields) field on Armor instead|
|resistWater|Integer|**Deprecated!** This field will be removed on May 5th, 2018. Use the [`resistances`](https://github.com/LartTyler/MHWDB-Docs/wiki/Armor#fields) field on Armor instead|
|resistIce|Integer|**Deprecated!** This field will be removed on May 5th, 2018. Use the [`resistances`](https://github.com/LartTyler/MHWDB-Docs/wiki/Armor#fields) field on Armor instead|
|resistThunder|Integer|**Deprecated!** This field will be removed on May 5th, 2018. Use the [`resistances`](https://github.com/LartTyler/MHWDB-Docs/wiki/Armor#fields) field on Armor instead|
|resistDragon|Integer|**Deprecated!** This field will be removed on May 5th, 2018. Use the [`resistances`](https://github.com/LartTyler/MHWDB-Docs/wiki/Armor#fields) field on Armor instead|

---

## Ammo Capacities
Ammo capacities are an object whose key is the ammo type, and value is an array of capacities for each level of the ammo. Possible ammo types are:

- normal
- pierce
- spread
- sticky
- cluster
- recover
- paralysis
- sleep
- exhaust
- flaming
- water
- freeze
- thunder
- dragon
- slicing
- wyvern
- demon
- armor
- tranq

## Boost Types
A boost type is one of the following values:

- Sever Boost
- Speed Boost
- Element Boost
- Health Boost
- Stamina Boost
- Blunt Boost

## Coating Types
A coating type is one of the following values:

- Close Range
- Paralysis
- Poison
- Sleep
- Blast
- Power

## Damage Types
A damage type is one of the following values:

- blunt
- piercing
- slashing

## Deviations
A deviation may be one of the following values:

- None
- Low
- Average
- High

## Elderseal Types
An elderseal type may be one of the following values:

- low
- average
- high

## Element Types
An element type is one of the following values:

- Fire
- Water
- Ice
- Thunder
- Dragon
- Poison
- Paralysis
- Sleep
- Blast

## Phial Types
A phial type is one of the following values:

- Impact Phial
- Element Phial 
- Power Phial

It may also be one of the following values, suffixed by a number (i.e. "Dragon Phial 300").

- Dragon Phial
- Exhaust Phial
- Para Phial
- Poison Phial

## Shelling Types
A shelling type is one of the following values, followed by a level indicator in the form "Lv#" (i.e. "Lv1").

- Normal
- Long
- Wide

## Special Ammo Types
A special ammo type may be one of the following values:

- Wyvernblast
- Wyvernheart
- Wyvernsnipe