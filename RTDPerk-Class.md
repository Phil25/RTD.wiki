Object oriented wrapper for perk management.

## Methods
Name | Description 
-|-
[RTDPerk](#rtdperk-) | Specifies a perk. The perk is defined by the perk's ID. Defines getters and setters for accessing all of the perk's properties.
[GetName](#getname-) | Gets name of the perk.
[SetName](#setname-) | Sets name of the perk.
[SetGood](#setgood-) | Sets whether the perk is good.
GetSound | Gets sound path of the perk.
SetSound | Sets sound path of the perk.
GetToken | Gets token of the perk.
SetClasses | Sets class flags the perk is applicable to.
SetWeaponClasses | Sets weapon classes the perk is applicable to.
SetTags | Set search tags of the perk.
GetPrefCell | Gets perk setting of type cell.
GetPrefFloat | Gets perk setting of type float.
GetPrefString | Gets perk setting of type char[].
SetPref | Sets settings of the perk.
GetInternalCall | Get internal call function name assigned to the perk.
SetInternalCall | Set internal call of the perk.
SetEnabled | Sets whether the perk is enabled
SetExternal | Sets whether the perk should call an external function.
SetCall | Sets external call of the perk.
Format | Formats specific perk properties into a buffer.

## Properties
Name | Description 
-|-
Valid | Check if the perk is valid.
Good | Retrieves or sets whether the perk is good.
Time | Retrieves or sets custom time of the perk.
Classes | Retrieves perk class flags.
WeaponClasses | Retrieves ArrayList of weapon classes the perk is applicable to.
Tags | Retrieves ArrayList of perk's tags.
Enabled | Retrieves or sets whether the perk is enabled.
External | Retrieves or sets whether the perk should call an external function.

***
***

# RTDPerk [^](#methods)
Specifies a perk. The perk is defined by the perk's ID. Defines getters and setters for accessing all of the perk's properties.

RTDPerk methodmap would most of the times be obtained through other natives or passed as an argument in a forward. You probably don't want to call this constructor at all.

For creating perks, use RTD2_ObtainPerk().
For finding perks, use RTD2_FindPerk() and RTD2_FindPerks().

RTDPerk is a cell under the hood, therefor doesn't need to be freed with delete or CloseHandle().
```c++
public RTDPerk(const char[] sToken)
```
### Parameters
* `const char[] sToken` — Token to bind the ID of.
> Returns RTDPerk object.

***

# GetName [^](#methods)
Get name of the perk.
```c++
public void GetName(char[] sBuffer, int iBufferLen)
```
### Parameters
* `char[] sBuffer` — Buffer to store the value.
* `int iBufferLen` — Maximum size of string buffer.
> No return.

***

# SetName [^](#methods)
Set name of the perk.
```c++
public void SetName(char[] sName)
```
### Parameters
* `char[] sName` — String to set the name to.
> Returns same RTDPerk object.

***

# SetGood [^](#methods)
Sets whether the perk is good.
> Prefer to use `Good` property if not chaining methods.
```c++
public void SetGood(bool bGood)
```
### Parameters
* `bool bGood` — Value to determine whether the perk is good.
> Returns same RTDPerk object.