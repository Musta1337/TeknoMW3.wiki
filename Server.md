## Requirements
- **Read before you do, so you don't make errors.**
- Internet connection (not required for a physical LAN).
- A copy of the **[Call of Duty: Modern Warfare 3](../wiki/Base-Game---DLC)**.
  - DLCs aren't obligatory, unless you want to play something from a DLC.
- The `iw5mp_server.exe` file from **[Update 1.4.382](../wiki/Update-1.4.382)**.
- Allow `TeknoMW3_Server_Launcher.exe` and `iw5mp_server.exe` in **Windows Firewall** (and any other Firewall you've in use).
- Open the necessary ports in your Router.
  - You will have to find out how to do it, something like `Linksys E900 open ports` on Google (where `Linksys E900` would be the name of your Router). But here's a [Possible guide](https://www.pcworld.com/article/244314/how-to-forward-ports-on-your-router.html) (and [another possible guide](https://portforward.com/help/call-of-duty-modern-warfare-3/)).

### Note
- **TeknoMW3** doesn't support **piracy**, this means:
  - We can' t give you game files (like [Update 1.4.382](../wiki/Update-1.4.382)).
  - We won't help you if you've used a pirate copy (the game is [free on Steam](../wiki/Base-Game---DLC). Why do you need to use _[Lowlife repackers profiting of other peoples work].ru?_)
- You must open the port you use with the command `net_port` (default: 27016) to allow players to connect to your server.
- You must open the port you use with the command `net_masterServerPort` (default: 27017) to allow your server to appear in the list of servers.
- TeknoMW3 isn't officially compatible with **Linux**, but you can Hex-Edit the `iw5mp_server.exe` to use the `TeknoMW3S.dll` instead of `steam_api.dll` (they almost always save it with the name `iw5mp_server_wine.exe`, and this is to **NOT** have to use the **TeknoMW3_Server_Launcher.exe**).
  - You can read **[this guide for Ubuntu](../wiki/Server-Ubuntu)**.

## Installation Process
1. Download and install the **[Base Game](../wiki/Base-Game---DLC)**.
2. Go to where you have the base game (`\steamapps\common\Call of Duty Modern Warfare 3`) and copy the entire folder. Then paste it somewhere else.
    - A simple path, like: `C:\Games\CoD MW 3` This is where you'll install everything (step 3 onwards).
3. Copy the `iw5mp_server.exe` file from **[Update 1.4.382](../wiki/Update-1.4.382)**, and paste it in your game folder.
    - I recommend you to make a backup of the original file you're going to edit/replace.
4. Download the **[TeknoMW3 (v2.8.0.5b)](../wiki/Frequently-Asked-Questions#where-can-i-download-the-latest-version-of-teknomw3)** and paste it in your game folder.
5. Delete your `admin` and `players2` folder, then download and extract the [TeknoMW3-Dedicated-Server-CFG.zip](../blob/master/Server/TeknoMW3-Dedicated-Server-CFG.zip) in your game folder.
    - Remember that you can create your own `.dsr` inside the game: [Setting up a DSR in the game](https://gfycat.com/obviousraredrake)
6. Configure everything as you like, run `Start-Dedicated-Server.bat` and enjoy!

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


// Removing a player's temporary/permanent ban
// Tip: type unban in the server console to find out how to use this command
unban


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