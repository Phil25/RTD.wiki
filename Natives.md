### Contents
* [Client-Perk Interaction](#client-perk-interaction-)
* [Perk Queries](#perk-queries-)
* [External Perk Management](#external-perk-management-)
* [Used by RTDPerk Class](#used-by-rtdperk-class-)
* [Deprecated](#deprecated-)

## Client-Perk Interaction [^](#contents)
Name | Description
-|-
[RTD2_GetClientPerk](#rtd2_getclientperk-) | Returns player's current RTDPerk. Can be used to check if the player is in roll.
[RTD2_GetClientPerkTime](#rtd2_getclientperktime-) | Returns time in seconds the player has left to the perk end.
[RTD2_Force](#rtd2_force-) | Forces a perk on a player.
[RTD2_Roll](#rtd2_roll-) | Rolls a perk with given data.
[RTD2_Remove](#rtd2_remove-) | Removes current perk from the client.

## Perk Queries [^](#contents)
Name | Description
-|-
[RTD2_FindPerk](#rtd2_findperk-) | Finds a perk by token or ID, where token is prioritized.
[RTD2_FindPerks](#rtd2_findperks-) | Finds perks by token, ID or tags.

## External Perk Management [^](#contents)
Name | Description
-|-
[RTD2_ObtainPerk](#rtd2_obtainperk-) | Gets a perk by token, or registers one if not found.
[RTD2_IsRegOpen](#rtd2_isregopen-) | Returns whether perks can be registered.
[RTD2_DisableModulePerks](#rtd2_disablemoduleperks-) | Disables all the perks that were registered by the plugin this native is called from, and sets all overriden core perks back to the default state.
[RTD2_CanPlayerBeHurt](#rtd2_canplayerbehurt-) | A miscellaneous native which returns whether the client can be hurt.

## Used by RTDPerk Class [^](#contents)
Instead of using any of these, you should prefer the ones provided by [RTDPerk Class](https://github.com/Phil25/RTD/wiki/rtdperk-class) instead.

Name | Description
-|-
[RTD2_GetPerkAny](#rtd2_getperkany-) | Gets perk property of type any or Handle.
[RTD2_SetPerkAny](#rtd2_setperkany-) | Sets perk property of type any.
[RTD2_GetPerkString](#rtd2_getperkstring-) | Gets perk property of type char[].
[RTD2_SetPerkString](#rtd2_setperkstring-) | Sets perk property of type char[].
[RTD2_SetPerkCall](#rtd2_setperkcall-) | Set the function to call when perk should operate on client.
[RTD2_GetPerkPrefCell](#rtd2_getperkprefcell-) | Gets perk setting of type cell.
[RTD2_GetPerkPrefFloat](#rtd2_getperkpreffloat-) | Gets perk setting of type float.
[RTD2_GetPerkPrefString](#rtd2_getperkprefstring-) | Gets perk setting of type char[].
[RTD2_SetPerkPref](#rtd2_setperkpref-) | Sets perk property of type char[].
[RTD2_Format](#rtd2_format-) | Format specific perk properties into a buffer.

## Deprecated [^](#contents)
Do not use these ever or your computer will explode.

Name | Description | Replaced By
-|-|-
RTD2_GetClientPerkId | Returns player's current perk index. Meant to check if player is using RTD. | RTD_GetClientPerk
RTD2_ForcePerk | Forces a perk on a player. | RTD2_Force
RTD2_RollPerk | Rolls a perk with given data. | RTD2_Roll
RTD2_RemovePerk | Removes current perk from the client. | RTD2_Remove
RTD2_GetPerkOfString | Gets the perk's index by either the actual index, perk's token or a single tag. | RTD2_FindPerk
RTD2_RegisterPerk | Registers a perk from a different plugin to the core. | RTD2_ObtainPerk
RTD2_SetPerkByToken | Enables/disables perk by token. | RTD2_SetPerk*
RTD2_SetPerkById | Enables/disables perk by ID. | RTD2_SetPerk*
RTD2_DefaultCorePerk | Set back perk's call to default one. | RTD2_SetPerk*