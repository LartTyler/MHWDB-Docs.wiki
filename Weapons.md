- [Endpoints](#endpoints)
- [Fields](#fields)
    - [Weapon Types](#weapon-types)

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
|attributes|[Attributes](https://github.com/LartTyler/MHWDB-Docs/wiki/Attributes-Object)|An object describing the attributes of the weapon|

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