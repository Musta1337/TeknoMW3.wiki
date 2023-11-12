<h1 align="center"><br>Client-Side<br></h1>

## When I start the game, I get an error saying that some .DLL file is missing on my computer / Couldn't load localization.txt / Couldn't load image xxx
- You must repair your game with Steam (read [this](../wiki/How-to-verify-my-game-files-with-Steam) if you don't know how to do it).

## When I start the game, I get an error message "The application could not start correctly" and/or the Launcher is freezed showing this message "Patching Con_Maxfps"
- You must repair your game with Steam (read [this](../wiki/How-to-verify-my-game-files-with-Steam) if you don't know how to do it).

## The game starts, but all I get is a black screen.
- Assuming you followed the [installation instructions](../wiki/Client) correctly and your game files are not broken: Try updating your video card drivers.

## I can't find a game / I don't see the server list
- TeknoMW3 doesn't have the Matchmaking system implemented, so searching for game like you do in Steam / Console won't work.
  - TeknoMW3 only uses Dedicated Servers and the Server List. To enable this, you should read this: [How to enable the server list?](../wiki/How-to-enable-the-server-list)

## There isn't servers in the Server List!
- It may be that the TeknoMW3 Master Server is down, so you should wait (it will be reported in [Discord](../blob/master/README.md#teknomw3-links) when it comes back and all).
  - Make sure you are in the **Internet** tab in the server list.
  - Be sure to reset the **Filters** in the server list.
  - Clean your DNS (the big `ipconfig /flushdns` in Windows, find out how to do it if you don't know how).
  - Join the [TeknoMW3 Discord](../blob/master/README.md#teknomw3-links) and ask for support.

## I join and my friend is kicked from the server
- They may have the same ID.
  - One of you go to your TeknoMW3 game folder, then go to the "TeknoMW3" folder, look for a file called `teknogods.ini`, open it with Notepad and change the `ID=` line with a different letter/number (or two) to fix it; save the file and then close it.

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
  - You can use [TeknoMW3 2.92](../wiki/TeknoMW3-2.92) (it works, but it's not supported anymore).

## I get an error saying "Your data is corrupt or not downloaded correctly"
- This is due to corrupted files that store your statistics and other data from your profile. Unfortunately you will have to delete them and start from scratch.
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
- Make sure that you have the correct files for the [base game](../wiki/How-to-verify-my-game-files-with-Steam) and a proper installation for the [TeknoMW3 Server](../wiki/Server).
    - If it's still crashing, then a Script may be the cause (so you'll have to check one by one).

## My Server does not show in the Server List
- Your server is most likely behind a NAT. This means that the packets sent to your IP are delivered to your home router and then discarded because nothing is listening on the port the packet is directed to. To fix this, you will need to [forward your router's ports](https://www.pcworld.com/article/244314/how_to_forward_ports_on_your_router.html).
- Another cause could be an improperly configured firewall; you can try disabling Windows Firewall to see if this is the reason. Please remember that permanently disabling it is a bad idea; you should add an appropriate exception for `iw5mp_server.exe` in the Firewall.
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
  - If the problem persists, join the [TeknoMW3 Discord](../blob/master/README.md#teknomw3-links) and ask for support.

## When someone dies on my server, it shuts down and all players are kicked with this message: Error getting persistent data. See console.
- This is because your `patch_mp.ff` (found in `\zone\spanish`; or the language you've the game) isn't [version 1.4.382](../wiki/Update-1.4.382); so you should get that file (or look for a better link).

## Some players are kicked when someone else joins to the game with this message: Server Disconnected
- They may have the same ID.
  - One of you go to your TeknoMW3 game folder, then go to the "TeknoMW3" folder, look for a file called `teknogods.ini`, open it with Notepad and change the `ID=` line with a different letter/number (or two) to fix it; save the file and then close it.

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


<h1 align="center"><br>Client and Server Side<br></h1>

## When I start the game, I get an error saying that "MSVCRT.dll" or "MSVCP120.dll" is missing on my computer.
- You must download and install the [Visual C++ 2013 Redistributable Packages (x86)](https://www.microsoft.com/en-US/download/details.aspx?id=40784)

## I can't find Update 1.4.382
- Read this: [Downloading the 1.4.382 Patch](../wiki/Update-1.4.382)
