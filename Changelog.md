# Contents
Version | Release Date
-|-
[2.0.0](#200-) | In pre-release
-|-
[1.02](#102-) | 5 May 2016
[1.01](#101-) | 27 Apr 2016
[1.0](#10-) | 27 Apr 2016
-|-
[0.99](#099-) | 24 Apr 2016
[0.98](#098-) | 22 Apr 2016
[0.97](#097-) | 6 Apr 2016
[0.96](#096-) | 3 Apr 2016
[0.95](#095-) | 26 Mar 2016
[0.94](#094-) | 12 Mar 2016
[0.93](#093-) | 2 Mar 2016
[0.92](#092-) | 7 Feb 2016
[0.911](#0911-) | 5 Feb 2016
[0.91](#091-) | 4 Feb 2016
[0.9](#09-) | 3 Feb 2016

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

***

# 1.02 [^](#contents)
> ### 5 May 2016
* Fixed sm_rtd2_team not working correctly.
* ATTENTION: Functionality of this ConVar is now inverted: 1 - only BLU, 2 - only RED. 0 will still allow both teams.
* Added a ConVar for controlling chat messages: sm_rtd2_chat:
	* This is a binary ConVar, you need to add/subtract values to edit it.
	* 1 - RTD ad at round start
	* 2 - Perk applications for rollers
	* 4 - Perk applications for others
	* 8 - Perk removals for rollers
	* 16 - Perk removals for others
	* 32 - Reasons for being unable to roll
	* EXAMPLE: "42" Show applications and removals for the roller only and also display reasons for being unable to roll. (2 + 8 + 32)
	* EXAMPLE: "62" Show all the messages, except the ad. (2 + 4 + 8 + 16 + 32)

***

# 1.02 [^](#contents)
> ### 5 May 2016

***

# 1.01 [^](#contents)
> ### 27 Apr 2016

***

# 1.0 [^](#contents)
> ### 27 Apr 2016

***

# 0.99 [^](#contents)
> ### 24 Apr 2016

***

# 0.98 [^](#contents)
> ### 22 Apr 2016

***

# 0.97 [^](#contents)
> ### 6 Apr 2016

***

# 0.96 [^](#contents)
> ### 3 Apr 2016

***

# 0.95 [^](#contents)
> ### 26 Mar 2016

***

# 0.94 [^](#contents)
> ### 12 Mar 2016

***

# 0.93 [^](#contents)
> ### 2 Mar 2016

***

# 0.92 [^](#contents)
> ### 7 Feb 2016

***

# 0.911 [^](#contents)
> ### 5 Feb 2016

***

# 0.91 [^](#contents)
> ### 4 Feb 2016

***

# 0.9 [^](#contents)
> ### 3 Feb 2016