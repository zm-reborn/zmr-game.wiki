# Classes

## Player
### [CZMPlayer](https://github.com/zm-reborn/zmr-game/blob/master/mp/src/game/server/zmr/zmr_player.h) : CHL2_Player

Essentially a copy of CHL2MPPlayer with our stuff put on top.
### Send Table
- [DT_ZM_PlyLocal](https://github.com/zm-reborn/zmr-game/blob/master/mp/src/game/shared/zmr/zmr_playerlocaldata.cpp) (m_ZMLocal)
    - m_fWeaponSlotFlags - int - What weapons the player is currently holding. See [ZMWEAPONSLOT_*](https://github.com/zm-reborn/zmr-game/blob/master/mp/src/game/shared/zmr/zmr_shareddefs.h)
    - m_nResources - int - Player's resources
    - m_flFlashlightBattery - float - Flashlight battery (0->100)

## Gamerules
### [CZMRules](https://github.com/zm-reborn/zmr-game/blob/master/mp/src/game/shared/zmr/zmr_gamerules.h) : CHL2MPRules

### Send Table
- [DT_ZM_Rules](https://github.com/zm-reborn/zmr-game/blob/master/mp/src/game/shared/zmr/zmr_gamerules.cpp)
    - m_nZombiePop - int - Current zombie population. Unlike in ZM 1.2.1, zombie pop is shared.
    - m_nRounds - int - How many 'valid' rounds have been played.


## Zombies
### [CZMBaseZombie](https://github.com/zm-reborn/zmr-game/blob/master/mp/src/game/server/zmr/npcs/zmr_zombiebase.h) : CAI_BaseNPC

### Send Table
- [DT_ZM_BaseZombie](https://github.com/zm-reborn/zmr-game/blob/master/mp/src/game/server/zmr/npcs/zmr_zombiebase.cpp)
    - m_iSelectorIndex - int - Entity index of who currently has the zombie selected. NOT an entity handle. Should always be a player.
    - m_flHealthRatio - float - Health ratio. NPC max health isn't networked to clients, hence we network the ratio to display the health for ZM. (0->1)

# Other info

- To get player's participation (Prefer ZM, Human only, etc.) get it through userinfo as **zm_cl_participation**-convar

# SourcePawn Usage

```SourcePawn
// Set so that nobody has the zombie selected
SetEntProp( zombie, "m_iSelectorIndex", 0 );

// Set client's flashlight battery to full and max out resources.
SetEntPropFloat( client, "m_flFlashlightBattery", 100.0f );
SetEntProp( client, "m_nResources", 5000 );

// Set ZM's zombie pop to 0.
GameRules_SetProp( "m_nZombiePop", 0 );
// Set number of rounds (shown on the scoreboard) to 0
GameRules_SetProp( "m_nRounds", 0 );
```