## Upgrade Data
The data asset for upgrade data can be found at `Mods/tlitookilakin.mus/Upgrades`.

The data consists of a string -> (string -> model) lookup. 

The outer key is the qualified item id of the upgrade item that is consumed. 

The inner key is the qualified item id of the item to be upgraded.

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