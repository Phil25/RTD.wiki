# Defines

## ROLLFLAG [➚](https://github.com/Phil25/RTD/blob/master/scripting/include/rtd2.inc#L69-L74)
Used during rolls for selecting perks for clients.
```
#define ROLLFLAG_NONE			0
#define ROLLFLAG_OVERRIDE_DISABLED	(1 << 0)	/* Accept disabled perks */
#define ROLLFLAG_OVERRIDE_CLASS		(1 << 1)	/* If client is specified, ignore their class */
#define ROLLFLAG_OVERRIDE_LOADOUT	(1 << 2)	/* Ignore whether the client has irrelevant loadout */
#define ROLLFLAG_IGNORE_PERK_REPEATS	(1 << 3)	/* Ignore whether the perk was rolled recently */
#define ROLLFLAG_IGNORE_PLAYER_REPEATS	(1 << 4)	/* Ignore whether the client has rolled the perk recently */
```