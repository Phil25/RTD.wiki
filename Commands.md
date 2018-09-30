\* — optional

Command | Flag | Description | Parameters 
-|-|-|-
`sm_rtd` | - | Used to roll. Roll is also triggered by typing rtd in chat. | - 
`sm_perks` | - | Display a menu with descriptions of all core perks. | - 
`sm_forcertd` | slay | Force perk on a player. | _\<player\> \<perk\>* \<duration\>*_
└───────────── | ⟶ | If _\<perk\>_ invalid or vague a roll is initiated. | |
`sm_removertd` | slay | Remove perk from a player. | _\<player\> \<reason\>*_
`sm_rtds` `sm_rtdsearch` | slay | Print perk IDs and names to your console. | _\<query\> \<format\>*_
└───────────── | ⟶ | _\<format\>_ defaults to `"$Id$. $Perk$"` | |
`sm_reloadrtd` | config | Reload config files | -
`sm_updatertd` | root | Checks and downloads RTD updates. Requires [Updater](https://forums.alliedmods.net/showthread.php?t=169095). | - |