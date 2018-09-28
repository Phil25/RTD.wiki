# ROLLFLAG [➚](https://github.com/Phil25/RTD/blob/master/scripting/include/rtd2.inc#L69-L74)
Used during rolls for selecting perks for clients.

```c++
#define ROLLFLAG_NONE			0
#define ROLLFLAG_OVERRIDE_DISABLED	(1 << 0)	/* Accept disabled perks */
#define ROLLFLAG_OVERRIDE_CLASS		(1 << 1)	/* If client is specified, ignore their class */
#define ROLLFLAG_OVERRIDE_LOADOUT	(1 << 2)	/* Ignore whether the client has irrelevant loadout */
#define ROLLFLAG_IGNORE_PERK_REPEATS	(1 << 3)	/* Ignore whether the perk was rolled recently */
#define ROLLFLAG_IGNORE_PLAYER_REPEATS	(1 << 4)	/* Ignore whether the client has rolled the perk recently */
```

# RTDCall
Prototype for external perk calls.

```c++
typedef RTDCall = function void(int client, RTDPerk perk, bool bEnable)
```
### Parameters
* `int client` — Client index to operate the perk on.
* `RTDPerk perk` — [RTDPerk](https://github.com/Phil25/RTD/wiki/rtdperk-class) object.
* `bool bEnable` — Whether the perk should be applied or removed.
### Example usage
```c++
public void MyPerkCall(int client, RTDPerk perk, bool bEnable){
    if(bEnable)
        PrintToChat(client, "Enabling perk %d", perk.Id);
    else
        PrintToChat(client, "Disabling perk %d", perk.Id);
}
```
> Client and perk are guaranteed to be valid.