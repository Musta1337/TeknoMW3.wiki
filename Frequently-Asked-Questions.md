## When will the new version of TeknoMW3 be released?
- Never, TeknoMW3 has been canceled (hey...for now). :P

## Where can I download the latest version of TeknoMW3?
- You can use the [New TeknoMW3 Client Launcher](../blob/master/TeknoMW3/TeknoMW3%20-%20Client%20Launcher.7z) to always get the latest version.
  - But here's the latest version: [TeknoMW3 (v2.8.0.5b)](https://mega.nz/#!Up1DTKqa!O_0IB8F6-hJSFjG8aClw_5rduwkvm4d33ydtXNkCmdg)

## Where can I download Patch 1.4.382?
- Remember that TeknoMW3 doesn't support piracy, this means that we won't be able to give you the base game files, DLCs, Patch 1.4.382, etc.
  - But you can read this: [Downloading the 1.4.382 Patch](https://forum.teknomw3.pw/showthread.php?tid=37) ([Mirror](https://web.archive.org/web/20190103072314/https://forum.teknomw3.pw/showthread.php?tid=37))

## Why can't you host or share files from Patch 1.4.382, the base game, etc?
- Because it could constitute copyright infringement and allow Activision to persecute us for criminal acts (and most likely shut us down).
  - This's exactly what happened with the FourDeltaOne (4D1) project, which made game files available to everyone.

## How can I repair/verify my game files with Steam?
- Read this: [How to verify my game files with Steam?](https://forum.teknomw3.pw/showthread.php?tid=46) ([Mirror](https://web.archive.org/web/20190103072319/https://forum.teknomw3.pw/showthread.php?tid=46))

## Will TeknoMW3 support Special Operations, Chaos Mode, etc?
- No, TeknoMW3 has been cancelled (hey...for now). :P
  - You can use [TeknoMW3 2.92](../wiki/TeknoMW3-2.92) in the meantime.

# How do I create my Dedicated Server?
- [How to install TeknoMW3 Server](../wiki/Server)
  - And for Linux (Ubuntu) read this: [Install TeknoMW3 on the Server (Linux - Ubuntu)](#)

## Why doesn't my Dedicated Server appear in TeknoMW3?
- Your ports are closed.
- Do you have a Firewall blocking the connection
- You've got something wrong configured.
- You've bad base game / TeknoMW3 files.
  - Honestly, there can be several factors. :P

## My administrator privileges disappear. Do I have to add someone as admin every day or what?
- Some scripts identify you by your IP/HWID, which could change after rebooting your Router or PC.
  - There's not much you can do about it, I'm sorry (you should contact the script creator and ask him for help).

## My server stops working. Why?
- Check that you've the correct files for the base game, version 1.4.382 and TeknoMW3.
    - If it's still crashing, then a Script may be the cause (so you'll have to check one by one).

## I can't find a game / I don't see the server list
- TeknoMW3 doesn't have the Matchmaking system implemented, so searching for game like you do in Steam / Console won't work.
  - TeknoMW3 only uses Dedicated Servers and the Server List. To enable this, you should read this: [How to enable the server list?](https://forum.teknomw3.pw/showthread.php?tid=45) ([Mirror](https://web.archive.org/web/20190103072322/https://forum.teknomw3.pw/showthread.php?tid=45))

## There isn't servers in the Server List!
- It may be that the TeknoMW3 Master Server is down, so you should wait (it will be reported in Discord when it comes back and all).
  - Make sure you are in the **Internet** tab in the server list.
  - Be sure to reset the **Filters** in the server list.
  - Clean your DNS (the big `ipconfig /flushdns` in Windows, find out how to do it if you don't know how).
  - It can also be TeknoMW3 is using the wrong Internal IPv4, you can read this to try to solve it: [What do the options in teknogods.ini mean?](../wiki/Frequently-Asked-Questions#what-do-the-options-in-teknogodsini-mean)

## I have been banned from the X server. What is your website?
- We don't keep track of websites or server activities. If you want to get an unban you'll have to find their site from what they posted on the server or use Google. Many of the clans use "enjin", so you can try it there too.
- The users of the TeknoMW3 Discord and Forum, especially Staff and Admins, are not affiliated with or responsible for any servers in the game. Only the server owner or the clan who is hosting the servers is responsible for actions taken there. To contact them in case of a ban or something else, try finding the specific Discord server or Website and don't ask here for help.

## I join and my friend is kicked from the server?
- They may have the same ID.
  - One of you go to your main TeknoMW3 folder, look for a file called **teknogods.ini**, open it with Notepad and change the `ID=` line with a different letter/number (or two) to fix it; save the file and then close it.

# How do I create an InfinityScript?
- [Getting started writing plugins with InfinityScript 1.1](https://forum.teknomw3.pw/showthread.php?tid=13)
- [Getting started writing plugins with InfinityScript 1.5](https://forum.teknomw3.pw/showthread.php?tid=16)
- [OLD] [Getting started with writing InfinityScript plugins](https://forum.teknogods.com/viewtopic.php?f=76&t=11470)
- [OLD] [Compiling InfinityScript plugins](https://forum.teknogods.com/viewtopic.php?f=59&t=13184)

# My guns are grey / black. What can I do?
- Your **localized_ui_mp.ff** file (found in `\zone\spanish` (or whatever language you have the game in)) isn't version 1.4.382, so you'll need to get it in version 1.4.382 (and in your language) to fix the problem.
  - You can find this file for the game in **English**: [\zone\english\localized_ui_mp.ff](../wiki/Update-1.4.382)
  - You can find this file for the game in **German**: [\zone\german\localized_ui_mp.ff](#../wiki/Update-1.4.382
  - You can find this file for the game in **Italian**: [\zone\italian\localized_ui_mp.ff](../wiki/Update-1.4.382)
  - For the **other languages**, you can try this: [How can I play TeknoMW3 in any language?](../wiki/Update-1.4.382#how-can-i-play-teknomw3-in-any-language)
    - And yes, you will have to search for this file in Google (or another search engine).

## How can I unlock all?
- You must use the [New TeknoMW3 Client Launcher](../blob/master/TeknoMW3/TeknoMW3%20-%20Client%20Launcher.7z), which incorporates the Unlock All option. Then put it where you have the game (replacing the old TeknoMW3_Client_Launcher.exe), and run it.
1. Select **Settings**, edit **Unlock all - Level** and **Unlock All - Prestige**, and finally click **Save** to save the Level and Prestige you want to have in the game; now click **Play**.
2. When you are in the game, you must click **PLAY** and wait for him to finish "connecting to online services".
3. Minimize the game, and in the Launcher (which's still open) you must click **Unlock All**.
4. Now you can go back to the game to edit your classes, title, emblem, etc.

### NOTE
For now this option is **bugged**, and although everything is unlocked...there're two things that aren't done instantly:\
\- **Title** / **Emblem**\
\- **Weapon Level**\
\
**The first one** is solved easy, you enter **Prestige Shop** and buy **Regular package**, **Hardened package** and **Veteran package**.\
**The second** is more tedious, since the weapon you appear with when you play will automatically have its maximum level.\
&nbsp;&nbsp;\* For example: MP7 and MP9 -> Join a game -> Select MP7 and MP9 class -> Spawn -> Ready, I already have MP7 and MP9 with their highest level.

## How can I reset my statistics and/or delete my profile?
- You must delete the **dw** folder (or inside it, delete all **.stat** files).
- You must delete the **players2** folder (or inside it, delete all **.iw5** files).
- **[OPTIONAL]** You must delete the **teknogods.ini** file (or inside it, change the value of your **ID**).

## How can I select my Title from the Launcher?
- Unfortunately there is no "Preview" of the **Clan Title** number that we can assign from the Launcher. So my recommendation is to put the game in **Window Mode** (with or without borders) and use the Table below as a reference. :P
- Remember that the **Clan Title** goes from 0 - 511, if you count from number 1 (like in the table), you'll have to **subtract 1** from the final number to make it the correct one.
  - For example: The **Spanish Flag** is on Page 23 and is **Number 477**, but in the **Clan Title** of the Launcher I must put **476**. :c!

| Page 1/25 | Page 1/25 | Page 1/25 |
| :---:     | :---:     | :---:     |
| 01        | 08        | 15        |
| 02        | 09        | 16        |
| 03        | 10        | 17        |
| 04        | 11        | 18        |
| 05        | 12        | 19        |
| 06        | 13        | 20        |
| 07        | 14        | 21        |

  - Ah, yes. You can look at this link as a reference in case you don't want to do "many" calculus: [Playercard/Modern Warfare 3 Titles](http://callofduty.wikia.com/wiki/Playercard/Modern_Warfare_3_Titles)

## How can I select my Emblem from the Launcher?
- Unfortunately there is no "Preview" of the **Clan Emblem** number that we can assign from the Launcher. So my recommendation is to put the game in **Window Mode** (with or without borders) and use the Table below as a reference. :P
- Remember that the **Clan Emblem** goes from **0 - 350**, if you count from number 1 (like in the table), you'll have to **subtract 1** from the final number to make it the correct one.
  - For example: The **CoD 4: MW Logo** is on Page 1 and is **Number 43**, but in the **Clan Emblem** of the Launcher I must put **42**. :c!

| Page 1/7 | Page 1/7 | Page 1/7 | Page 1/7 | Page 1/7 | Page 1/7 | Page 1/7 | Page 1/7 | Page 1/7 | Page 1/7 |
| :---:    | :---:    | :---:    | :---:    | :---:    | :---:    | :---:    | :---:    | :---:    | :---:    |
| 01       | 06       | 11       | 16       | 21       | 26       | 31       | 36       | 41       | 46       |
| 02       | 07       | 12       | 17       | 22       | 27       | 32       | 37       | 42       | 47       |
| 03       | 08       | 13       | 18       | 23       | 28       | 33       | 38       | 43       | 48       |
| 04       | 09       | 14       | 19       | 24       | 29       | 34       | 39       | 44       | 49       |
| 05       | 10       | 15       | 20       | 25       | 30       | 35       | 40       | 45       | 50       |

  - Ah, yes. You can look at this link as a reference in case you don't want to do "many" calculus: [Playercard/Modern Warfare 3 Emblems](http://callofduty.wikia.com/wiki/Playercard/Modern_Warfare_3_Emblems)

## What do the options in teknogods.ini mean?
- The **teknogods.ini** is generated once you open the game, although there are some "hidden" options.
  - You may need to edit these options because Launcher doesn't work for you or some other reason. :P
```ini
[Settings]
Name=
ID=
FOV=90
HPAllowed=true
Clantag=
Title=
ClanTile=
ClanEmblem=
Maxfps=91
[Network]
NetworkInterface=255
NetworkInterfaceList=[0 = 192.168.1.100; 1 = 5.245.99.104; 255 (default) = ANY IP]
GlobalBans=false
On‌lineMode=true
#ExternalIP=203.279.200.211
#MasterServer=mw3master.teknogods.com:27017


# The NUMBER SIGN / HASHTAG / "#" indicates that this line is a comment and will not be read (therefore, if you don't remove this symbol at the start of "ExternalIP", it will not take the IP you put).
# Name = The name you want to have in the game (15 characters maximum).
# ID = Your unique ID that is generated automatically (8 characters, alphanumeric).
# FOV = The Field of View you want to have in the game (65-90).
# HPAllowed = Enable or Disable the Optional Patches.
# Clantag = The Clan Tag you want to have in the game (4 characters maximum).
# Title = The text that you want to have in your Title in the game (25 characters maximum).
# ClanTile = The Title you want to have in the game (0-511).
# ClanEmblem = The Emblem that you want to have in the game (0-350).
# Maxfps = Limit of FPS you want to have in the game (46-500) - I recommend you enter the result of 1000/X (1000/4 = 250 FPS, for example).
# NetworkInterface = Use the Internal IPv4 defined in "NetworkInterfaceList".
# NetworkInterfaceList = All the Internal IPv4 that has detected in your PC (in MY case: "0" corresponds to Ethernet - "1" corresponds to Hamachi - "255" will take any IP, most likely the one with the lowest Metric).
# GlobalBans = "false" disables the Global Ban List - "true" enables the Global Ban List.
# On‌lineMode = "false" your server will not appear on the Master Server - "true" your server will appear on the Master Server.
# ExternalIP = If modifying the two previous commands doesn't resolve that your server isn't taking its External IP properly, you can define it here.
# MasterServer = Master Server IP:Port (don't touch, don't uncomment, NOTHING) . _  .
```
