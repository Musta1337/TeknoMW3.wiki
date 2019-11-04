## Requirements
The Client and the Server need to meet the same requirements in order to have TeknoMW3 and have it run without problems.
- Internet connection
- A copy of the [Call of Duty: Modern Warfare 3](https://store.steampowered.com/app/115300/) (DLCs aren't required to have TeknoMW3, but if you have them, better).
  - Remember that you can use the [Call of Duty: Modern Warfare 3 - Dedicated Server](https://forum.teknomw3.pw/showthread.php?tid=46) ([Mirror](https://web.archive.org/web/20190103072319/https://forum.teknomw3.pw/showthread.php?tid=46)) in case you don't have the game purchased (both for the Client and for the Server).
- The files of [version 1.4.382](../wiki/Update-1.4.382) of the base game (if you get these files in Spanish, you must have your base game in Spanish. If you get them in English, in English...and so on).
- Open the necessary ports in your Cable-Modem / Router (you will have to find out how to do it, something like "Linksys E900 open ports"...where Linksys E900 would be the name of your Router).
- Allow **TeknoMW3_Server_Launcher.exe** and **iw5mp_server.exe** in Windows Firewall (and any other Firewall you've in use).
- Read everything so you don't make mistakes.

### Note
- Remember that TeknoMW3 doesn't support piracy. If you got the game or its DLCs by other methods, you will not be able to receive support.
- ❗ The Server only needs the **iw5mp_server.exe** of [version 1.4.382](../wiki/Update-1.4.382), the rest of the files aren't needed (backup the original file).
- You may need to delete (or rename) your **admin** folder and use everything in the **players2** folder (or viceversa).
- You must open the port you use with the command `net_port` (default: 27016) to allow players to connect to your server.
- You must open the port you use with the command `net_masterServerPort` (default: 27017) to allow your server to appear in the list of servers.
- TeknoMW3 is not officially compatible with **Linux**, but you can Hex-Edit the **iw5mp_server.exe** to use the **TeknoMW3S.dll** instead of **steam_api.dll** (they almost always save it with the name **iw5mp_server_wine.exe**, and this is to **NOT** have to use the **TeknoMW3_Server_Launcher.exe**). After that you'll have to use something like [Wine](https://www.winehq.org/) and [Mono](https://wiki.winehq.org/Mono).

## Installation Process
Assuming you already have the base game, its DLCs (optional) and the v1.4.382 files...you can continue reading. :P

1. Go to where you have the base game (`\steamapps\common\Call of Duty Modern Warfare 3`) and copy the entire folder. Then paste it somewhere else (`C:\Games\CoD MW 3`, for example).
2. Copy the files from [v1.4.382](../wiki/Update-1.4.382) and paste them where you put your CoD: MW 3 (`C:\Games\CoD MW 3`, for example).
3. Download the [TeknoMW3 (v2.8.0.5b)](../wiki/Frequently-Asked-Questions#where-can-i-download-the-latest-version-of-teknomw3) and paste it where you put your CoD: MW 3 (`C:\Games\CoD MW 3`, for example).
4. Delete your **admin** and **players2** folder, then download and extract the [TeknoMW3-Dedicated-Server-CFG.7z](../blob/master/Server/TeknoMW3-Dedicated-Server-CFG.7z) in the game folder.
5. Configure everything as you like, run **Start-Dedicated-Server.bat** and enjoy!

## Launch Parameters
There are several parameters that you can use with Server. The Parameters are as listed below:

| Parameters | Description | Default |
| --- | --- | --- |
| -enable_b3 | Enables B3 | Disabled |
| -secure_b3 | Adds security for B3 | Disabled |
| -enable_rcon | Enable Server Rcon (required for B3) | Disabled |
| -no_integrity | Skips SHA-256 Map checks | Disabled |
| -enable_slow_motion | Slow Motion Killcam | Disabled |
| +set dedicated | Server Visibility ("1" = Dedicated LAN Server \| "2" = Dedicated Internet Server) | "1" |
| +set net_ip | Internal IPv4 that the server will use | "localhost" |
| +set net_port | Secure Game Port | "27016" |
| +set net_masterServerPort | Master Server (server browser) Port | "27017" |
| +set net_queryPort | Open Game Port (Visible server game port) | "27015" |
| +set net_authPort | Authentication Port (used for B3 as well) | "8766" |
| +set sv_config | Specify the Server Configuration file | "server.cfg" |
| +start_map_rotate | Start the rotation, and, therefore, the server. | Disabled |

## Basic Commands
```c
// Start the rotation, and, therefore, the server.
start_map_rotate


// Shows the list of players and other server data
status


// Kick a player by his Client Number
// Example without reason: dropclient 1
// Example with reason: dropclient 1 "Reason"
dropclient
kickclient


// Kick a player by his Name
// Example without reason: drop "Name"
// Example with reason: drop "Name" "Reason"
drop
kick


// Ban a player by his Client Number
// Example without reason: banclient 1
// Example with reason: banclient 1 "Reason"
banclient


// Ban a player by his Name
// Example without reason: ban "Name"
// Example with reason: ban "Name" "Reason"
ban


// Shuts down the server
killserver


// Switch to a specific map
// Example to Dome: map mp_dome
map


// Restart the Current Map
map_restart


// Restart the Current Map, but without reloading it
fast_restart


// Closes the server
quit


// Shows detailed information about a player
// Example: dumpuser "Name"
dumpuser


// Loads an InfinityScript found in the "scripts" folder. It will take effect when you change the map!
// Example: loadScript "MyPlugin.dll"
loadScript


// Unload an InfinityScript that has been previously loaded. It will take effect when you change the map!
// Example: unloadScript "MyPlugin.dll"
unloadScript
```

## Colors
You can put your name, clantag, server name, etc. in one of the 12 possible colors.
- `^1` - Red
- `^2` - Green
- `^3` - Yellow
- `^4` - Blue
- `^5` - Sky Blue
- `^6` - Pink
- `^7` - White (default)
- `^8` - Default Map Color
- `^9` - Map Dependent Color
- `^0` - Black
- `^;` - Yale Blue
- `^:` - Orange