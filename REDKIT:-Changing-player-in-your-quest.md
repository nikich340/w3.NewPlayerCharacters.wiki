**1.** Create custom quest file.

**2.** After some pause trigger, you want the player to be changed. Change will cause noticeable lag, so it's better to do during blackscreen, use `Script [FadeOutQuest]` + `Pause [delay]` blocks sequence.

**3.** Use `Script [NR_SetNewPlayerAppearance_Q]` block to actually do player change. Parameters:
* **playerType** - select vanilla or custom player type
* **headName** - head name for custom type (should start with `nr_` prefix), list of all heads is in `dlc\dlcnewreplacers\data\gameplay\items\nr_def_head_items.xml`
* appearanceEntries - array of `SNR_ApperanceEntry` structs, contains `slot` (you can choose any matching RSlot) and `templatePath` (absolute path to w2ent). Note that for entities with coloringEntries special copies are in `dlc\dlcnewreplacers\data\entities\colorings`.

Best way imho is to select appearance in game scene, then copy all params from game/editor logs as I showed in video guide.

**4.** Don't forget to get out from blackscreen with `Script [FadeInQuest]` + `Pause [delay]` blocks sequence.

**Optionally**, you may want to lock player changing with `Script [NR_SetPlayerTypeChangeLocked_Q], locked = true` to avoid player changing his type manually. Don't forget to unlock it later with `Script [NR_SetPlayerTypeChangeLocked_Q], locked = false`.

It is also a good idea to save current apperance set with `Script [NR_SaveAppearanceSet_Q]` (if player is using custom type already, to let him return back to his appearance later).

Here you can check [list of all CPC Quest API functions](https://github.com/nikich340/w3.NewPlayerCharacters/wiki/REDKIT:-CPC-Quest-API-functions).