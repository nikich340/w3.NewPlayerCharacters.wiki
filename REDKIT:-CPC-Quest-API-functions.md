* _latent quest function **NR_SetNewPlayerAppearance_Q**(playerType : ENR_PlayerType, headName : name, appearanceEntries : array<SNR_ApperanceEntry>)_

Changes player entity to specified `playerType`, set head to `headName` (for custom types) and loads apperance from `appearanceEntries` (for custom types), and returns control to questgraph only when everything is ready. It is recommended function in most cases.
***
* _latent quest function **NR_ChangePlayerLatent_Q**(newPlayerType : ENR_PlayerType)_

Changes player entity to specified `newPlayerType` and returns control to questgraph only when everything is ready. It is recommended to use `NR_SetNewPlayerAppearance_Q` instead, for specifying appearance too.
***
* _quest function **NR_SaveAppearanceSet_Q**()_

Saves current appearance set, so later player can load it back in player setup scene.
***
* _quest function **NR_SetPlayerTypeChangeLocked_Q**(locked : bool, reason : String)_

Adds/removes lock for player changing his type with player setup scene or hotkeys.
***
* _quest function **NR_ResetAllAppearanceHeadHair_Q**()_

Resets all player appearance, including items (for custom types). It means player will have only head loaded after this function.
***
* _quest function **NR_UpdateHead_Q**(headName : name)_

Updates head with specified head item name. It should start with `nr_` prefix. List of all heads is in `dlc\dlcnewreplacers\data\gameplay\items\nr_def_head_items.xml`