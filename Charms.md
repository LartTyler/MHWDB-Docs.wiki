- [Endpoints](#endpoints)
- [Fields](#fields)

# Endpoints
|Endpoint|Description|
|:---|:---|
|/charms|Returns a collection of all charms.|
|/charms/{idOrSlug}|Returns a charm matching the specified ID or slug.|

# Fields
|Field|Type|Description|
|:---|:---|:---|
|id|Integer|The charm's ID|
|slug|String|A human readable unique identifier|
|name|String|The name of the charm|
|skills|Collection&lt;[SkillRank](https://github.com/LartTyler/MHWDB-Docs/wiki/Skill-Ranks)&gt;|A collection of skill ranks that the charm provides|