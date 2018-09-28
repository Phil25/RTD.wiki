# Contents
* [Perk registration and callback](#perk-registration-and-callback-)

# Perk registration and callback [^](#contents)
```c++
public void OnPluginStart(){
    if(RTD2_IsRegOpen())
        RegisterPerk();
}

public void OnPluginEnd(){
    RTD2_DisableModulePerks();
}

public void RTD2_OnRegOpen(){
    RegisterPerk();
}

void RegisterPerk(){
    RTD2_ObtainPerk("mytoken")
        .SetName("My Perk Name")
        .SetGood(true)
        .SetSound("path/to/activation/sound.mp3")
        .SetClasses("2, 3, 5")
        .SetWeaponClasses("shotgun")
        .SetTags("soldier, pyro, heavy, shotgun, good")
        .SetPref("damage", "2")
        .SetCall(MyPerk_Call);
}

public void MyPerk_Call(int client, RTDPerk perk, bool bEnable){
    if(bEnable)
        PrintToChat(client, "Your shotgun damage was increased by %.2f!", perk.GetPrefFloat("damage"));
    else
        PrintToChat(client, "Your shotgun damage was set back to normal.");
}
```