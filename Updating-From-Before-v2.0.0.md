> # You may skip this if you're not customizing perks in any way.
> ### Your custom perk config might not be compatible with version 2.0.0 and above. Please review the below configuration changes and update what's necessary. If you have any questions or problems, go ahead and ask on the [AlliedModders thread](https://forums.alliedmods.net/showthread.php?t=278579).

> **Before addressing the config**; Version 2.0.0 requires SourceMod 1.9 or higher. [View latest snapshots](http://www.sourcemod.net/downloads.php?branch=stable).

# Contents
* [Configuration Changelist](#configuration-changelist-)
* [TL;DR](#tldr-)
* [Examples](#examples-)
	* [Setting Flying's mode to 0](#setting-flyings-mode-to-0-)
	* [Disabling Fast Hands' increased reload rate](#disabling-fast-hands-increased-reload-rate-)

# Configuration Changelist [^](#contents)
* Perks are now identified by token, not by ID
	* Token is now the section name.
		* This is not the case in **default** config file, which shouldn't be touched.
	* ID is still present, cannot be changed.
	* ID is added automatically, by the order the perks appear in.

* `"settings"` is no longer a single value.
	* Each setting has its own name.
	* Settings is split into subfields.
		* ex. Fast Hands: instead of `"settings" "2.0, 2.0"`, it is now:
		```
		"settings"
		{
			"attack"	"2.0"
			"reload"	"2.0"
		}
		```
	* **Make sure to update each settings field in your custom config.**
	* This allows you to change individual settings per perk.
	* Defining a setting of incorrect name does not yeild an error.
		* Make sure you typed them in correctly.

* Perks are no longer addressed by their unique tag, be mindful of your **sm_rtd2_disabled** ConVar.

* `"class"` field is parsed differently, what you currently have should work.
	* Doesn't count any other characters than digits.
		* `"1, 2, 5, 8"` is the same as `"12 5 a8"`, or `"1258"`.
		* `"1258"` means Scout, Soldier, Heavy and Medic.
	* If you want all class it **must** be `""`, `"0"`, or `"511"`.
		* Putting a 0 anywhere along with other digits doesn't cut it anymore.

* `"tags"` are now separated by comma, just like weapon classes.

* Removed cvars: **sm\_rtd2\_repeat** & **sm\_rtd2\_repeatgreat**
* Added cvars: **sm\_rtd2\_repeat\_player** & **sm\_rtd2\_repeat\_perk**

* Made **Timebomb** and **Fire Timebomb** timed perks (were a bit hacked instant-type perks)
	* Ticks setting is specified as their time.
	* Time defaults to 10.
	* Cannot be forcefully removed when the pre-explosion sound is going off.

* (For devs) deprecated the following natives:
	* RTD2\_GetClientPerkId, use RTD2\_GetClientPerk
	* RTD2\_ForcePerk, use RTD2\_Force
	* RTD2\_RollPerk, use RTD2\_Roll
	* RTD2\_RemovePerk, use RTD2\_Remove
	* RTD2\_GetPerkOfString, use RTD2\_FindPerk or RTD2\_FindPerks
	* RTD2\_RegisterPerk, use RTD2\_MakePerk
	* RTD2\_SetPerkByToken, RTD2\_SetPerkById and RTD2\_DefaultCorePerk, use RTD2\_SetPerk\*

# TLDR [^](#contents)
* Perks in custom config are identified by token, not ID.
* `settings` is now a subsection per each perk. Check how it's handled in the default config to deal with it.
* `class` is parsed more loosely but what you currently have should work.
* `tags` are now separated by comma, not a vertical line.
* Perks are no longer addressed by their unique tag, be mindful of your **sm_rtd2_disabled** ConVar.
* **Timebomb** & **Fire Timebomb** are now timed perks instead of instant ones. Their time property manages the legacy ticks setting.

# Examples [^](#contents)
### Setting Flying's mode to 0 [^](#contents)
* ***OLD***
```
"4" // flying's ID
{
    "settings"    "0" // set settings string to 0
}
```
* ***NEW***
```
"flying" // flying's token
{
    "settings" // setting subsection
    {
        "mode"    "0" // set mode to 0
    }
}
```
### Disabling Fast Hands' increased reload rate [^](#contents)
* ***OLD***: Override `settings`, keep attack speed default, while changing the reload speed
```
"43"
{
    "settings"    "2.0, 1.0"
}
```
* ***NEW***: Override `reload` field only.
```
"fasthands"
{
    "settings"
    {
        "reload"    "1"
    }
}
```