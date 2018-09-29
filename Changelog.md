# Contents
Version | Release Date
-|-
[2.0.0](#200-) | In pre-release

***
***

# 2.0.0 [^](#contents)
> ### Pre-release
* **Requires SourceMod 1.9 or above**.
	* View latest stable snapshots [here](http://www.sourcemod.net/downloads.php?branch=stable).
* Major rework of the internals:
	* Easy on memory (compared to previous versions).
	* Optimized various algorithms throughout the plugin.
	* Easier to maintain and update.
* **IMPORTANT** — New config structure:
	* Makes previous versions' custom configs **not compatible**.
	* View [[this page|updating-from-before-v2.0.0]] for non backwards compatible changes.
* New field in the config — `call`:
	* Used to specify which internal function to call during perk's execution.
	* For example, you can make Godmode call Increased Speed instead.
	* You may supply different settings to the same call.
* Perks can be forced on bots.
* Stripped `sm_forcertd` of the 4th parameter (override class restriction).
* Edited `sm_rtds` & `sm_rtdsearch`:
	* Limited to only a single word search as 1st argument.
	* Added formatting rules as 2nd argument.
		* Specify the way searched perks are displayed by supplying own specifiers.
		* View [this](https://github.com/Phil25/RTD/wiki/rtdperk-class#format-) for example specifiers.
		* Defaults to `"$Id$. $Name$"`.
* Fixed **Tiny Mann** not changing voice scale in some cases.
* Removed ConVars: **sm\_rtd2\_repeat** & **sm\_rtd2\_repeatgreat**
* Added ConVars: 
	* **sm\_rtd2\_repeat\_player** — How many perks are **not** allowed to repeat, per player.
	* **sm\_rtd2\_repeat\_perk** — How many perks are **not** allowed to repeat, globally.
* 8 new perks added:
	* **Spring Shoes** — Uncontrollable jumping.
	* **Lag** — I'm sorry for making this.
	* **Drug Bullets** — Give your enemies a little bit of juice.
	* **Long Melee** — Hit enemies from much further away.
	* **Hat Throw** — Finally a good use for hats.
	* **Madaras Whistle** — Summon an alligator under yourself.
	* **Sickness** — Violent coughing.
	* **Wasted Roll** — You guessed it.
* [Devs] Redesigned the API:
	* View [[this page|updating-from-before-v2.0.0]] for list of deprecated natives.
	* View [[API Documentation|api-documentation]] for references and examples.