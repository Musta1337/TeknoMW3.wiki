<h1 align="center"><br>Client-Side<br></h1>

## Update servers are currently unavailable / I can't press Play / Error when updating / Etc.
- **Notice**
  - This happens when you can't connect to the server that uses the Launcher to verify and download the TeknoMW3 files.
    - This doesn't mean that the in-game server list and stuff won't necessarily work.
- **Solution 1**
  - Download [TeknoMW3 - 2.8.0.4b - Farewell Release](../wiki/Frequently-Asked-Questions#where-can-i-download-the-latest-version-of-teknomw3) in case you haven't done it before.
    * It's the full update, for cases like this where the Launcher can't verify and download the files.
  - Be patient and wait ([GIF](https://gfycat.com/healthyinferiorarabianhorse)).
- **Solution 2**
  - Same as Solution 1, but then download and use the [Old Launcher](https://teknogods.com/wp-content/TeknoMW3_Client_Launcher_for_2.8.0.4b.7z) ([Mirror](../blob/master/TeknoMW3/Old-TeknoMW3-Client-Launcher-2804b-Hotfix.zip)).
    - 
- **Solution 3**
  - Critical Situation: Use this solution if the listed above solutions doesn't work.
    - Rename `TeknoMW3C.dll` to `steam_api.dll` (make a backup of this file) and make changes in [teknogods.ini](../wiki/Frequently-Asked-Questions#what-do-the-options-in-teknogodsini-mean) as you like and run game from `iw5mp.exe` instead of TeknoMW3 Launcher.

## TeknoMW3_Client_Launcher.exe stopped working after pressing play
- **Solution 1**
  - Go to game directory and make folder named `dw` and another folder called `players2` and try to run the game.
- **Solution 2**
  - Download the [Hotfix Launcher for TeknoMW3](https://teknogods.com/wp-content/TeknoMW3_Client_Launcher_for_2.8.0.4b.7z) and install in game directory.
    - Although the best (and recommended) option is for you to use the [New TeknoMW3 Client Launcher](../wiki/Frequently-Asked-Questions#where-can-i-download-the-latest-version-of-teknomw3).
- **Solution 3**
  - Critical Situation: Use this solution if the listed above solutions doesn't work.
    - Rename `TeknoMW3C.dll` to `steam_api.dll` (make a backup of this file) and make changes in [teknogods.ini](../wiki/Frequently-Asked-Questions#what-do-the-options-in-teknogodsini-mean) as you like and run game from `iw5mp.exe` instead of TeknoMW3 Launcher.

## My FPS and FOV values aren't saved
- **Solution 1**
  - Download the [Hotfix Launcher for TeknoMW3](https://teknogods.com/wp-content/TeknoMW3_Client_Launcher_for_2.8.0.4b.7z) and install in game directory.
    - Although the best (and recommended) option is for you to use the [New TeknoMW3 Client Launcher](../wiki/Frequently-Asked-Questions#where-can-i-download-the-latest-version-of-teknomw3).
- **Solution 2**
  - Open your [teknogods.ini](../wiki/Frequently-Asked-Questions#what-do-the-options-in-teknogodsini-mean) and edit the value for `FOV=XXX` and `Maxfps=XXX`, then save and close the file.

## When I start the game, I get an error saying that some .DLL file is missing on my computer / Couldn't load localization.txt / Couldn't load image xxx
- You must repair your game with Steam (read [this](../wiki/How-to-verify-my-game-files-with-Steam) if you don't know how to do it), then you must reapply [Update 1.4.382](../wiki/Update-1.4.382) and TeknoMW3.

## When I start the game, I get an error message "The application could not start correctly" and/or the Launcher is freezed showing this message "Patching Con_Maxfps"
- You probably forgot to install [Update 1.4.382](../wiki/Update-1.4.382), so you will have to do the solution of the previous problem.

## When I join a server, I'm instantly kicked by "Invalid connection." / "Try removing your hacks." / "Try using official TeknoMW3 files."
- Verify your game files with Steam (read [this](../wiki/How-to-verify-my-game-files-with-Steam) if you don't know how)
- Reapply [Update 1.4.382](../wiki/Update-1.4.382) (preferably, try to find a better link)
- Reinstall [TeknoMW3](../wiki/Frequently-Asked-Questions#where-can-i-download-the-latest-version-of-teknomw3) (make sure you're using the official and updated files)
- Remove your `teknogods.ini` before starting the game

## As soon as I open the Launcher, it's crashed.
- Assuming you have the latest version of TeknoMW3, do you have any `d3d9.dll` in your game folder? You may be trying to use ReShade, SweetFX or others and they're the cause.

## When I want to open the game using the Launcher, I get the error "Could not write to process memory. Error was: 487"
- We're not 100% sure what's causing this problem, but you can try this:
  - Rename `steam_api.dll` to `steam_api.dll.bak`
  - Rename `TeknoMW3C.dll` to `steam_api.dll`
  - Start (from now) the `iw5mp.exe` (to return everything to the way it was before, you must follow the same steps but in reverse)
    - Any change you want to make (name, title, FPS, FOV, etc) you must manually edit your `teknogods.ini`. You can read this for more information: [What do the options in teknogods.ini mean?](../wiki/Frequently-Asked-Questions#what-do-the-options-in-teknogodsini-mean)

## Wrong teknogods.ini file!
- Open your `teknogods.ini` and save your `ID=XXXXXXXXXX`
- Remove your `teknogods.ini` and restart the Launcher (and configure everything) to regenerate the file; then close it.
- Open your `teknogods.ini` and put the `ID=XXXXXXXXXX` that you've saved, then save and close the file; and try again.
  - If the problem persists, try doing everything again but without putting your old `ID=XXXXXXXXXX` (all your statistics will be reset).

## The game starts, but all I get is a black screen.
- Assuming you have your [base game](../wiki/How-to-verify-my-game-files-with-Steam), [Update 1.4.382](../wiki/Update-1.4.382) and [TeknoMW3](../wiki/Frequently-Asked-Questions#where-can-i-download-the-latest-version-of-teknomw3) files OK: Try updating your video card drivers.

## I can't find a game / I don't see the server list
- TeknoMW3 doesn't have the Matchmaking system implemented, so searching for game like you do in Steam / Console won't work.
  - TeknoMW3 only uses Dedicated Servers and the Server List. To enable this, you should read this: [How to enable the server list?](../wiki/How-to-enable-the-server-list)

## There isn't servers in the Server List!
- It may be that the TeknoMW3 Master Server is down, so you should wait (it will be reported in [Discord](../blob/master/README.md#teknomw3-links) when it comes back and all).
  - Make sure you are in the **Internet** tab in the server list.
  - Be sure to reset the **Filters** in the server list.
  - Clean your DNS (the big `ipconfig /flushdns` in Windows, find out how to do it if you don't know how).
  - It can also be TeknoMW3 is using the wrong Internal IPv4, you can read this to try to solve it: [What do the options in teknogods.ini mean?](../wiki/Frequently-Asked-Questions#what-do-the-options-in-teknogodsini-mean)

## I join and my friend is kicked from the server
- They may have the same ID.
  - One of you go to your main TeknoMW3 folder, look for a file called `teknogods.ini`, open it with Notepad and change the `ID=` line with a different letter/number (or two) to fix it; save the file and then close it.

## My game's crashed!
- Please make sure that your clantag and title don't contain spaces (or special characters, only alphanumeric).
  - **SHOULDN'T HAPPEN ANYMORE, IT'S AN OLD ERROR.**
- If the problem occurs when you try to connect to a server, it's possible that your player's data has been corrupted by a malicious server. Rename the `players2` folder and try again; if the problem has been fixed, this means that your old player's data has been damaged and unfortunately you have lost all unlocks/XP, etc.

## I try to create a class, and all weapons are  black / grey
- Your `localized_ui_mp.ff` file (found in `\zone\spanish` (or whatever language you have the game in)) isn't version 1.4.382, so you'll need to get it in [version 1.4.382](../wiki/Update-1.4.382) (and in your language) to fix the problem.
  - You can find this file for the game in **English**: [\zone\english\localized_ui_mp.ff](../wiki/Update-1.4.382)
  - You can find this file for the game in **German**: [\zone\german\localized_ui_mp.ff](../wiki/Update-1.4.382)
  - You can find this file for the game in **Italian**: [\zone\italian\localized_ui_mp.ff](../wiki/Update-1.4.382)
  - For the **other languages**, you can try this: [How can I play TeknoMW3 in any language?](../wiki/Update-1.4.382#how-can-i-play-teknomw3-in-any-language)
    - And yes, you will have to search for this file in Google (or another search engine).

## Matchmaking doesn't work
- TeknoMW3 doesn't have the Matchmaking system implemented, so searching for game like you do in Steam / Console won't work.
  - TeknoMW3 only uses Dedicated Servers and the Server List. To enable this, you should read this: [How to enable the server list?](../wiki/How-to-enable-the-server-list)

## I'm kicked from the server by "Impure client detected. Invalid IWD files referenced! iw_xx.iwd"
- This's due to an incorrect version of the file mentioned in the error message; it's in your `main` folder. Repair your game files with [Steam](../wiki/How-to-verify-my-game-files-with-Steam) and reinstall [TeknoMW3](../wiki/Client). Make sure that the [Update 1.4.382](../wiki/Update-1.4.382) you're using doesn't contain that file.

## I can't play Singleplayer (SP) / Special Operations (SO)
- TeknoMW3 hasn't support for both of them...at least, for now. :P
  - You can use [TeknoMW3 2.92](../wiki/TeknoMW3-2.92) in the meantime.

## I get an error saying "Your data is corrupt or not downloaded correctly"
- This's due to corrupted files that store your statistics and other data from your profile. Unfortunately you will have to delete them and start from scratch.
  - In the `dw` folder, delete everything (except the two `.dat` files that're to keep your History and Favorites on the server list).
  - In the `players2` folder, delete all `.stat` (if you have them) and `.iw5` files.
  - Now start the game again and it should work properly. If you want to unlock All, you can read this: [How can I unlock all?](../wiki/Frequently-Asked-Questions#how-can-i-unlock-all)

## My mouse is laggy and jumps around sometimes
There're many things that can help. Try all fixes before you revert something, some people change everything and still got the bug, some tried only a few fixes and it worked.

1. Open your `\players2\config_mp.cfg` and make sure these values're set:
```c
seta r_autopriority "0"
seta cl_mouseAccel "0"
seta m_filter "0"
seta m_forward "0.25"
seta m_pitch "0.022"
seta m_side "0.25"
seta m_yaw "0.022"
```
2. Go into your ingame graphic options and use fullscreen (not windowed fullscreen) and disable Sync Every Frame (VSync)
3. Disable mouse acceleration in windows settings - [Tutorial](https://www.tomshardware.com/news/how-to-disable-mouse-acceleration-windows,36886.html)
4. Go into the mouse software if you got one (use Google to find out if there is a software for mouse) and change your **Polling Rate** to **125**

## I get the "Disk Read Error" when I click on Server List
- Open your `dw` folder in the game directory and delete all `.dat` files.

## Error 1017: Invalid Connection (invalid prestige level)
- Open your `dw` folder in the game directory and delete all `.stat` files.


<h1 align="center"><br>Server-Side<br></h1>

## My server stops working
- Check that you've the correct files for the [base game](../wiki/How-to-verify-my-game-files-with-Steam), [version 1.4.382](../wiki/Update-1.4.382) and [TeknoMW3](../wiki/Frequently-Asked-Questions#where-can-i-download-the-latest-version-of-teknomw3).
    - If it's still crashing, then a Script may be the cause (so you'll have to check one by one).

## My Server does not show in the Server List
- Your server is most likely behind a NAT. This means that the packets sent to your IP are delivered to your home router and then discarded because nothing is listening on the port the packet is directed to. To fix this, you will need to [forward your router's ports](https://www.pcworld.com/article/244314/how_to_forward_ports_on_your_router.html).
- Another cause could be an improperly configured firewall; you can try disabling Windows Firewall to see if this is the reason. Please remember that permanently disabling it is a bad idea; you should add an appropriate exception for `TeknoMW3_Server_Launcher.exe` and `iw5mp_server.exe`.
- Lastly, make sure that you're using the most recent version of TeknoMW3. Please note that if no servers at all can be seen in the browser, it's most likely a problem with the TeknoMW3's Master Server, not your dedicated server or network configuration.

## My server is crashed when I kick a player
- It's a bug, you must add the following command to your **server.cfg**: `seta sv_clanWebsite ""`

## When I start my server, it says "Discovering external IP address..." and then the address 127.0.0.1 is displayed.
- Make sure you use the latest version of TeknoMW3.
  - If the previous option hasn't worked, and you've nothing blocking TeknoMW3...read this: [What do the options in teknogods.ini mean?](../wiki/Frequently-Asked-Questions#what-do-the-options-in-teknogodsini-mean)

## When I try to connect to my server, I get this message: Unable to connect to host
- Make sure that your server is visible in the Server List ([My Server does not show in the Server List](../wiki/Troubleshooting#my-server-does-not-show-in-the-server-list)), solving that's the best known way to fix this error.
- If the problem persists, change the `net_port` and `net_masterServerPort` (you will have to open these ports in your Router, allow in the Firewall, etc.).
- If the problem still persists...try disabling all the Scripts, maybe some of them are causing the problem.
  - If the problem persists, I recommend you go to the [Discord](../blob/master/README.md#teknomw3-links) and ask for support (or post a thread in the Forum)...and explain that you have already tried all the steps.

## When someone dies on my server, it shuts down and all players are kicked with this message: Error getting persistent data. See console.
- This is because your `patch_mp.ff` (found in `\zone\spanish`; or the language you've the game) isn't [version 1.4.382](../wiki/Update-1.4.382); so you should get that file (or look for a better link).

## Some players are kicked when someone else joins to the game with this message: Server Disconnected
- They may have the same ID.
  - One of you go to your main TeknoMW3 folder, look for a file called `teknogods.ini`, open it with Notepad and change the `ID=` line with a different letter/number (or two) to fix it; save the file and then close it.

## When I set the maps mp_moab (Gulch) / mp_boardwalk (Boardwalk), I get this error: animation xx not defined in anim tree yy
```
// animation xx not defined in anim tree yy
- Sanctuary ......: mp_meteora
- Oasis ..........: mp_qadeem
- Getaway ........: mp_hillside_ss
- Vortex .........: mp_six_ss
- Boardwalk ......: mp_boardwalk
- Gulch ..........: mp_moab

// Server Shutdown
- Decommission ...: mp_shipbreaker
```
- The Server only needs the `iw5mp_server.exe` of [version 1.4.382](../wiki/Update-1.4.382), the rest of the files must be the latest version of the base game.

## When I start my server, I get it: failed to create ban database 'bans.db'
- It's an old bug, caused by the current (at its time) version of TeknoMW3.
  - You must create an empty folder named `TeknoBanManager` where you have your dedicated server.


<h1 align="center"><br>Client and Server Side<br></h1>

## I'm still waiting for the new version of TeknoMW3! -.-"
- Well, keep waiting like everybody else.
  - Remember that this project is being developed by very few, added to the fact that they use their free time (which can be little) and that you have to test that everything works...and if something fails, find what fails, correct it, blablabla...I think there is no need to explain. e,é

## When I start the game, I get an error saying that "MSVCRT.dll" or "MSVCP120.dll" is missing on my computer.
- You must download and install the [Visual C++ 2013 Redistributable Packages (x86)](https://www.microsoft.com/en-US/download/details.aspx?id=40784)

## I can't find Update 1.4.382
- Read this: [Downloading the 1.4.382 Patch](../wiki/Update-1.4.382)
