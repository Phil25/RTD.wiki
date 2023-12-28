# Contents
* [Commands List](#commands-list-)
* [sm_rtd](#sm_rtd-)
* [sm_perks](#sm_perks-)
* [sm_forcertd](#sm_forcertd-)
* [sm_removertd](#sm_removertd-)
* [sm_rtds, sm_rtdsearch](#sm_rtds-sm_rtdsearch-)
* [sm_reloadrtd](#sm_reloadrtd-)
* [sm_updatertd](#sm_updatertd-)

# Commands List [^](#contents)
[] — optional

Command | Parameters | Flag
-|-|-
[`sm_rtd`](#sm_rtd-) | - | -
[`sm_perks`](#sm_perks-) | - | -
[`sm_forcertd`](#sm_forcertd-) | _\<player(s)\> [perk query] [duration]_ | slay
[`sm_timertd`](#sm_timertd-) | _\<player(s)\> [duration]_ | slay
[`sm_removertd`](#sm_removertd-) | _\<player(s)\> [reason]_ | slay
[`sm_rtds` `sm_rtdsearch`](#sm_rtds-sm_rtdsearch-) | _\<query\> [format]_ | slay
[`sm_reloadrtd`](#sm_reloadrtd-) | - | config
[`sm_updatertd`](#sm_updatertd-) | - | root

***
***

## `sm_rtd` [^](#commands-list-)
Used to roll. Roll is also triggered by typing `rtd` in chat.

## `sm_perks` [^](#commands-list-)
Display a menu with descriptions of all core perks.

## `sm_forcertd` [^](#commands-list-)
Force perk on a player. If _[perk]_ not given, invalid or vague a roll is initiated.

## `sm_timertd` [^](#commands-list-)
Check player(s) remaining perk time, or add/subtract seconds if _[duration]_ is specified.

## `sm_removertd` [^](#commands-list-)
Remove perk from a player.

## `sm_rtds`, `sm_rtdsearch` [^](#commands-list-)
Print perk IDs and names to your console. _[format]_ defaults to `"$Id$. $Perk$"`.

## `sm_reloadrtd` [^](#commands-list-)
Reload config files.

## `sm_updatertd` [^](#commands-list-)
Checks and downloads RTD updates. Does nothing without [Updater](https://forums.alliedmods.net/showthread.php?t=169095) installed.