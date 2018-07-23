## Setup for Server

You can setup TeknoMW3 Dedicated server very easily. There are several Requirements that you should keep in mind and those are listed below:

* Connection to Internet
* A Copy of [Call of Duty: Modern Warfare 3](https://store.steampowered.com/app/115300/Call_of_Duty_Modern_Warfare_3/) with 1.4.382 game version.

### Note
You can use [Call of Duty: Modern Warfare 3 - Dedicated Server](https://steamdb.info/app/42750/) files. You can find Call of Duty: Modern Warfare 3 - Dedicated Server in Steam Tools Library. Tekno will not provide game files for 1.4.382 version of game. So you have to find your own files.

### Installation Process
* Make a copy of Game folder.
* Install 1.4.382 version patch.
* Download a copy of TeknoMW3 Client [Here](https://teknogods.com/wp-content/TeknoMW3_2.8.0.4.7z).
* Download Launcher Hotfix [Here](https://teknogods.com/wp-content/TeknoMW3_Client_Launcher_for_2.8.0.4b.7z).
* Put TeknoMW3 Files in copied game folder. 

###  Server Configuration
* Go to Admin folder, open `server.cfg` and edit the file accordingly.
  * You can add some dvar in server.cfg that TeknoMW3 Support.
  ```
  seta sv_clanWebsite "https://www.yourclanwebsite.com"
  seta sv_Discord "https://discord.gg/k5ghe7q"
  seta sv_serverFullMsg "Some message when the server is full.\nPlease join our server."
  seta sv_maxping "999"
  ```
* Edit `default.dspl`

  **Format:** mapname,dsrname,priority

  **Example:** mp_dome,ffa_default,1

* Startup Script/Bat file (More Information below)

  Running `TeknoMW3_ServerLauncher.exe` with a script and parameters.

* Starting up server!

  You can now run your server with `TeknoMW3_ServerLauncher.exe` and once the process it running, write `start_map_rotate`

* Using Infintity Script(Optional)

  You can use InfinityScript for several reasons listed below
  * Administration Tool
  * GSEFunctions
  * Server Modification

  For using InfinityScript, you can make an InfinityScript and run it by putting the script file in Scripts folder and and renaming it with suffix `.auto.dll` to start it with server.

## Startup Script
You can use a startup script / .bat file to start your server. Example startup file start.bat is as listed below:
```
@echo off
title Server Startup Script
color 0a 
:top
For /f "tokens=1-2 delims=/:" %%a in ("%TIME%") do (set mytime=%%a%%b)
echo [%mytime%] Server has been started!
start /wait TeknoMW3_Server_Launcher.exe +set sv_config "server.cfg" +set net_queryPort "27232" +set net_port "27234" +set net_masterServerPort "27236" +set net_authPort "27038" -no_integrity +start_map_rotate -enable_b3 -secure_b3 -enable_rcon
echo [%mytime%] Server Stoped, restarting!
goto top
```
You can use this script to run server with Parameters (Listed Below).

## Parameters 
There are several parameters that you can use with Server. The Parameters are as listed below:

| Parameters | Description | Default |
| --- | --- | --- |
| +set sv_config | Name of config that will be used. | server.cfg |
| +set net_queryPort | Server Query Port | 27015 |
| +set net_authPort | Server Authentication Port(used for b3 as well.) | 8766 |
| +set net_masterServerPort | Server Master Server Port | 27017 |
| +set net_port | Server game port | 27016 |
| +set dedicated | Determine server visibility (1 = LAN, 2 = Internet (default) ) | 1 |
| -enable_b3 | Enables b3 | disabled |
| -secure_b3 | Added Security for b3 | disabled |
| -enable_rcon | Enable Server Rcon (Required for b3) | disabled |
| -no_integrity | Skip SHA256 Map Checks | disabled |
| -enable_slow_motion | Slow Motion KillCam  | disabled |