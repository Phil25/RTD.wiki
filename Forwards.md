### Contents
* [Action Type](#action-type-)
* [Regular](#regular-)
* [External Perk Management](#external-perk-management-)

## Action Type [^](#contents)
Name | Description
-|-
[RTD2_CanRollDice](#rtd2_canrolldice-) | Called to determine if the player can use the dice mod.
[RTD2_CanForcePerk](#rtd2_canforceperk-) | Called when a perk is about to be forced by an admin on a target.
[RTD2_CanRemovePerk](#rtd2_canremoveperk-) | Called when a perk is about to be removed by an admin from a target.

## Regular [^](#contents)
Name | Description
-|-
[RTD2_Rolled](#rtd2_rolled-) | Called when a perk has just been activated on a player.
[RTD2_Removed](#rtd2_removed-) | Called when a perk has just been removed from a player.

## External Perk Management [^](#contents)
Name | Description
-|-
[RTD2_OnRegOpen](#rtd2_onregopen-) | Called when RTD is ready handle perk registration.

***
***

## RTD2_CanRollDice [^](#action-type-)
Called every client roll to determine if the they can use the dice mod.
> `sm_forcertd` command and `RTD2_Force` native do not call this.
```c++
Action RTD2_CanRollDice(int client)
```
### Parameters
* `int client` — Client index.
> Return Plugin_Continue to allow, anything else denies access.

***

## RTD2_CanForcePerk [^](#action-type-)
Called when a perk is about to be forced by an admin (client) on a target (iTarget).
> Called **only** by `sm_forcertd` command and `RTD2_Force` native.
```c++
Action RTD2_CanForcePerk(int client, int iTarget, RTDPerk perk)
```
### Parameters
* `int client` — Admin client index.
* `int iTarget` — Target client index.
* `RTDPerk perk` — [RTDPerk](https://github.com/Phil25/RTD/wiki/rtdperk-class) object being forced..
> Return Plugin_Continue to allow, anything else denies the force.

***

## RTD2_CanRemovePerk [^](#action-type-)
Called when a perk is about to be removed by an admin (client) from a target (iTarget).
> Called **only** by `sm_removertd` command and `RTD2_Remove` native.
```c++
Action RTD2_CanRemovePerk(int client, int iTarget, RTDPerk perk)
```
### Parameters
* `int client` — Admin client index.
* `int iTarget` — Target client index.
* `RTDPerk perk` — [RTDPerk](https://github.com/Phil25/RTD/wiki/rtdperk-class) object being removed.
> Return Plugin_Continue to allow, anything else denies the removal.

***
***

## RTD2_Rolled [^](#regular-)
Called when a perk has just been activated on a player.
```c++
void RTD2_Rolled(int client, RTDPerk perk, int iDuration)
```
### Parameters
* `int client` — Client index.
* `RTDPerk perk` — [RTDPerk](https://github.com/Phil25/RTD/wiki/rtdperk-class) object.
* `int iDuration` — Duration in seconds, -1 if perk has no timer.

***

## RTD2_Removed [^](#regular-)
Called when a perk has just been removed from a player.
```c++
void RTD2_Removed(int client, RTDPerk perk, RTDRemoveReason reason)
```
### Parameters
* `int client` — Client index.
* `RTDPerk perk` — [RTDPerk](https://github.com/Phil25/RTD/wiki/rtdperk-class) object.
* `RTDRemoveReason reason` — [RTDRemoveReason](https://github.com/Phil25/RTD/wiki/enums#rtdremovereason-) enum.

***
***

## RTD2_OnRegOpen [^](#external-perk-management-)
Called when the plugin is ready to handle external perk registration.
> If your module registers any, RTD2_ObtainPerk() should **always** be executed in this forward
```c++
void RTD2_OnRegOpen()
```
### No parameters