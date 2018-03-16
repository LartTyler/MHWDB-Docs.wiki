- [Fields](#fields)

# Fields
|Field|Type|Description|
|:---|:---|:---|
|craftable|Boolean|Whether or not the item can be directly crafted|
|previous|Integer|The ID of the weapon the weapon upgrades from, or `null` if the weapon is at the top of the upgrade tree|
|branches|Array&lt;Integer&gt;|An array of weapon IDs that the weapon can upgrade into|