### Contents
* [Action Type](#action-type-)
* [Regular](#regular-)
* [External Perk Management](#external-perk-management-)

## Action Type
Name | Description
-|-
RTD2_CanRollDice | Called to determine if the player can use the dice mod.
RTD2_CanForcePerk | Called when a perk is about to be forced by an admin on a target.
RTD2_CanRemovePerk | Called when a perk is about to be removed by an admin from a target.

## Regular
Name | Description
-|-
RTD2_Rolled | Called when a perk has just been activated on a player.
RTD2_Removed | Called when a perk has just been removed from a player.

## External Perk Management
Name | Description
-|-
RTD2_OnRegOpen | Called when RTD is ready handle perk registration.