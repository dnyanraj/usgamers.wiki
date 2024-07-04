## First Time Setup
(~20 minutes). This setup heavily refers [this guide](https://hub.tcno.co/games/cs2/dedicated_server/).

### Generate Game Login Token (Steam Server ID)
Go to [Manage Game Servers](https://steamcommunity.com/dev/managegameservers) (must be logged into Steam). Use `App ID – 730`, Memo - `<server name>` and click Create. Note down the Server ID. We will use this to replace `<SERVER_ID>` in the next step.

### Create Server Launch File
- Locate your game files - Open Steam > Library > Right Click CS2 > Manage > Browse Local Files. Opens Windows Explorer. Go to `game > bin > win64`. Make sure this location has `cs.exe` file. It should look like this - `<game install directory>\game\bin\win64\cs2.exe`.
- Make sure file extensions are visible (in Windows Explorer click View > Show > File Name Extensions). Create an empty `start_server.bat` file.
- Edit the file and put the following code in it.
```
cd "C:\Program Files (x86)\Steam\steamapps\common\Counter-Strike Global Offensive\game\bin\win64"
start /wait cs2.exe -dedicated -console -secure +game_type 0 +game_mode 0 +sv_setsteamaccount <SERVER_ID> +map de_dust2 +exec server.cfg
```
- Localize the highlighted text
  - Update the `<game install directory>` path to your local game files
  - Update `<SERVER_ID>` to your Game Login Token

### Create Config File 
- Go to `<game install directory>\game\csgo\cfg\`. Create an empty `server.cfg` file.
- Edit the file and put the following parameters in it. Mind the double quotes. Update the hostname.
```
// Basics
hostname "dEEB0D's server" // Hostname for server.
sv_lan "0" // Show online
sv_cheats "0"

// Performance
sv_maxrate "0" // Max bandwidth rate allowed on server, 0 == unlimited
sv_minrate "0" // Min bandwidth rate allowed on server, 0 == unlimited
sv_parallel_sendsnapshot "1" // Enables multi-threading.
sv_clockcorrection_msecs "15" // Server tries to keep each players m_nTickBase within this many msecs of the server absolute tickcount
sv_hibernate_when_empty "0" // Put server into extremely low CPU usage mode when no clients connected
```

### Update Default Config File Parameters
- Go to `<game install directory>\game\csgo\cfg\`.
- Based on our group’s preference, update the following 2 default configuration files permanently – `gamemode_competitive.cfg`, `gamemode_casual.cfg`. Most common configuration preferences are as follows (no quotes),
```
bot_difficulty 3
bot_quota 10
bot_quota_mode fill // normal, fill, competitive
mp_death_drop_grenade 2 // 0=none, 1=best, 2=current or best
mp_death_drop_gun 1 // 0=none, 1=best, 2=current or best
mp_forcecamera 1 // Set to 1 for team only spectating
mp_friendlyfire 0
mp_startmoney 16000
mp_maxmoney 16000
mp_maxrounds 10
mp_roundtime 5
mp_roundtime_hostage 5
mp_roundtime_defuse 5
mp_warmuptime 300		
mp_warmuptime_all_players_connected 300
```
- (Optional) If playing deathmatch, based on our group’s preference, update the following default configuration file permanently – `gamemode_deathmatch.cfg`. Most common configuration preferences are as follows (no quotes),
```
bot_difficulty 3
bot_quota 10
bot_quota_mode fill // normal, fill, competitive
mp_death_drop_grenade 0 // 0=none, 1=best, 2=current or best
mp_death_drop_gun 0 // 0=none, 1=best, 2=current or best
mp_forcecamera 1 // Set to 1 for team only spectating
mp_friendlyfire 0
mp_startmoney 0
mp_maxmoney 0
mp_roundtime 10
mp_roundtime_hostage 10
mp_roundtime_defuse 10
mp_warmuptime 300		
mp_warmuptime_all_players_connected 300
```

## Launching Server
Make sure Hamachi is ON. Adjust any configuration files as needed. Run `start_server.bat`. Game modes for quick reference,
```
Casual: game_type 0 game_mode 0
Competitive: game_type 0 game_mode 1
Deathmatch: game_type 1 game_mode 2
```

## In-Game Console Commands
These commands don’t work in the in-game console (launched with `~`). Run the following commands as needed, in the server console (the one launched by running the `start_server.bat` file). Locate the correct console window by minimizing the game window using the windows key.
```
mp_restartgame <seconds> // restart current game
mp_warmup_end // immediately end warmup
changelevel <map_name> // change map
mp_c4timer <seconds> // change defusal timer
```

## Favorite Maps
```
ar_pool_day
cs_italy
cs_office
de_ancient
de_anubis
de_dust2
de_inferno
de_mirage
de_nuke
de_overpass
de_thera
de_vertigo
```

## References
1. [CS2 Game Modes](https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive/Game_Modes)
2. [CS2 Maps](https://developer.valvesoftware.com/wiki/Counter-Strike_2/Maps)


