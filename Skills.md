# Skills
- [Endpoints](#endpoints)
- [Definition](#definition)

# Endpoints
|Endpoint|Description|
|:---|:---|
|/skills]|Returns a collection of all skills.|
|/skills/{idOrSlug}|Returns a skill matching the specified ID or slug.|

# Definition
|Field|Type|Description|
|:---|:---|:---|
|id|Integer|The skill's ID|
|slug|String|A human readable unique identifier|
|name|String|The skill's name|
|ranks|Collection&lt;[SkillRank](https://github.com/LartTyler/MHWDB-Docs/wiki/Skill-Ranks)&gt;|A collection of available ranks for the skill, in ascending level order|