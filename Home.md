## Upgrade Data
The data asset for upgrade data can be found at `Mods/tlitookilakin.mus/Upgrades`.

The data consists of a string -> (string -> model) lookup. The outer key is the qualified item id of the upgrade item that is consumed. The inner key is the qualified item id of the item to be upgraded.

The model has the following fields:
|Name|Type|Description|
|----|----|-----------|
|ItemId|string|The qualified item id of the resulting item after upgrade|
|Condition|string|(Optional) A [game state query](https://stardewvalleywiki.com/Modding:Game_state_queries) which determines whether or not the upgrade can be applied|
|FailureMessage|string|(Optional) [Tokenizable](https://stardewvalleywiki.com/Modding:Tokenizable_strings) text which is displayed to the user when an upgrade cannot be applied because the condition is not met.|

An example edit using Content Patcher, which allows converting a carved pumpkin into a golden pumpkin using a gold upgrade.
```json
{
  "Action": "EditData",
  "Target": "Mods/tlitookilakin.mus/Upgrades",
  "TargetFields": ["(O)tlitookilakin.mus_goldUpgrade"],
  "Entries": {
    "(O)746": {
      "ItemId": "(O)373"
    }
  }
}
```

## Autogeneration
For mods with large numbers of machines, hand-writing upgrade data may be tedious and rote. To help with this, MUS offers a command to generate much of the required json for you, and copy it to the clipboard. It may not always be able to correctly detect upgrade trees, so it is recommended to review it for potential errors after use. It only works with big craftables currently, and requires ids to be prefixed with a mod id and upgrade tier name.

`mus_generate <modid> <type> ([tier_prefix] [tier_item])+`

`modid` is the unique id of your mod. `type` can be `raw` (plain json), `entry` (CP patch), or `field` (CP patch using TargetFields). `field` is recommended when using the default upgrades provided by MUS, to avoid overwriting edits from other mods.

`tier_prefix` and `tier_item` are optional. If omitted, it will use the upgrade tiers provided by MUS. (Steel, Gold, Diamond, Iridium, Radioactive, and Prismatic). If you would like to provide your own tiers, or have a different prefix scheme, you can provide prefixes and item ids in pairs, from lowest to highest tier in a chain. For example,

`mus_generate myModId field basic (O)myModId_basicUpgrade advanced (O)myModId_advancedUpgrade`

Please note that this command is considered a helper tool and not a core mod feature, and support for this feature will only cover game-breaking bugs.

## C# API
The C# API can be accessed through SMAPI via [this interface](https://github.com/tlitookilakin/MachineUpgradeSystem/blob/master/IMachineUpgradeAPI.cs) in the usual way. It includes xml docs explaining what the methods do and how to use them.
