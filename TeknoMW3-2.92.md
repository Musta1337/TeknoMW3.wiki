<blockquote>
<p>⚠️<b>Notice</b><br>
<b>-</b> TeknoMW3 no longer provides support for this version.<br>
&nbsp;&nbsp;<b>*</b> But it's the last version where it has support for the SP / SO.<br>
<b>-</b> You will be able to play, but we're not obliged to help you, there will be no bug fixes, etc.</p>
</blockquote>

## TeknoMW3 2.92 (2.9.2.0)
- If you only want to play **Singleplayer** (SP), **Special Operations** (SO) and/or **Cooperative** (SO only), you can use **TeknoMW3 2.92**.
- If you want to play **Multiplayer** (MP), you must use [TeknoMW3 2.8.0.4](../wiki/Client).
  - You can't have both at the same time, but you can try this: [Make TeknoMW3 2.92 and TeknoMW3 2.8.0.4 coexist
](../wiki/TeknoMW3-2.92#make-teknomw3-292-and-teknomw3-2804-coexist).

## Requirements
- **Read before you do, so you don't make errors.**
- Internet connection (not required for a physical LAN).
- A copy of the **[Call of Duty: Modern Warfare 3](../wiki/Base-Game---DLC)**.
  - DLCs aren't obligatory, unless you want to play something from a DLC.
- The `iw5sp.exe` file from **Update 1.9.446**.
- Allow `TeknoMW3.exe` and `iw5sp.exe` in **Windows Firewall** (and any other Firewall you've in use).

### Note
- **TeknoMW3** doesn't support **piracy**, this means:
  - We can' t give you game files (like Update 1.9.446).
  - We won't help you if you've used a pirate copy (the game is [free on Steam](../wiki/Base-Game---DLC). Why do you need to use _[Lowlife repackers profiting of other peoples work].ru?_).

## Installation Process
1. Download and install the **[Base Game](../wiki/Base-Game---DLC)**.
    - You may need to manually install the **[Visual C++ 2008 Redistributable](https://www.microsoft.com/en-US/download/details.aspx?id=29)** (`vcredist_x86.exe`) and **[DirectX](https://www.microsoft.com/en-US/download/details.aspx?id=35)** (`DXSETUP.exe`) from the `Redist` folder.
2. Go to where you have the base game (`\steamapps\common\Call of Duty Modern Warfare 3`) and copy the entire folder. Then paste it somewhere else.
    - A simple path, like: `C:\Games\CoD MW 3` This is where you'll install everything (step 3 onwards).
3. Copy the `iw5sp.exe` file from **Update 1.9.446**, and paste them in your game folder.
    - I recommend you to make a backup of the original file you're going to edit/replace.
4. Download the **[TeknoMW3 - 2.92](../blob/master/TeknoMW3//2.92/TeknoMW3-292.zip)** and paste it in your game folder.
5. Run **TeknoMW3.exe** and continue with the [Configuration Process](../wiki/TeknoMW3-2.92#configuration-process).

## Configuration Process
### As Host
- **IP Address and Port (MP only)**: In the first field, you must put your _Internal IPv4_ (`192.168.1.100` for example). In the second field, you must put a _Port_ that isn't in use (`27016` for example).
- **Settings**: Here you must put the name you want to have in the game (alphanumeric characters only, please) and the Field of View (FOV).
- **Coop**: Here you must click on _Start as host_ to open your game. Once inside, you should click on _TeknoGods Coop_ and ready (now the client can connect). Configure everything as you like and click _START OP_ when you and the client are ready.

### As Client
- **IP Address and Port (MP only)**: In the first field, you must put the  _Internal IPv4_ (`192.168.1.100` for example) of the Host in the case of LAN or the _External IPv4_ (`216.58.202.35` for example) of the Host in the case of Internet (not LAN). In the second field, you must put the _Port_ of the Host (`27016` for example).
- **Settings**: Here you must put the name you want to have in the game (alphanumeric characters only, please) and the Field of View (FOV).
- **Coop**: Here you must click on _Start as client_ to open your game. Once the Host tells you that it has everything ready, you must click on _TeknoGods Coop_ and it will connect you to the Host (if everything goes well, of course).

## Make TeknoMW3 2.92 and TeknoMW3 2.8.0.4 coexist
<blockquote>
<p>⚠️<b>Notice</b><br>
<b>-</b> The best option is that you learn to have <a href="../wiki/Steam-and-TeknoMW3-using-Symbolic-Link">Steam and TeknoMW3 using Symbolic Link</a>.<br>
<b>-</b> You might want to backup your <b>teknogods.ini</b>, <b>players2\settings_c.zip.iw5</b> and <b>players2\settings_s.zip.iw5</b>.<br>
&nbsp;&nbsp;<b>*</b> Because both versions use these files.<br>
<b>-</b> If you have two separate copies (one for 2.92 and one for 2.8.0.4), you shouldn't do anything.<br>
&nbsp;&nbsp;<b>*</b> It's the best option, unless you don't have too much disk space.</p>
</blockquote>

#### 🛠️ Manual Mode
1. Create a folder named `TeknoMW3-Backup` where you have the game (and TeknoMW3 2.8.0.4) installed.
2. In this folder, create a folder named `MP` and another named `SPSO`.
3. Inside the folder `MP`, you must put the `TeknoMW3.dll` of the **TeknoMW3 2.8.0.4**.
4. Inside the folder `SPSO`, you must put the `TeknoMW3.dll` of the **TeknoMW3 2.92**.
5. Each time you want to start one or the other, you should copy its respective `TeknoMW3.dll` and paste it into the game folder.

#### 🤖 Semi-Auto Mode
1. You have to do the same as above ([Manual Mode](../wiki/TeknoMW3-2.92#%EF%B8%8F-manual-mode)), but the last step will be replaced with a **Batch**. :P
2. Opens Notepad or another text editor.
3. Copy and edit (the `:: Paths` part only) this code:
```batch
:: ---------------- Ignore this ----------------
@ECHO OFF
TITLE TeknoMW3 Launcher
:: ---------------------------------------------
@SETLOCAL ENABLEEXTENSIONS
@CD /D "%~dp0"
:: ---------------------------------------------


:: Paths
:: Edit "C:\Games\CoD MW 3" by the path where you have the CoD: MW 3
SET IW5=C:\Games\CoD MW 3


:: ---------------------------------------------
:: Ignore this too...
:: Unless you know what you're doing.
:: ---------------------------------------------
:Menu
CLS
ECHO.
ECHO //////////////////////////////////////////////
ECHO ////               TeknoMW3               ////
ECHO //////////////////////////////////////////////
ECHO.
ECHO [ 1 ] Launch Singleplayer / Special Operations
ECHO [ 2 ] Launch Multiplayer
ECHO.
ECHO.
SET /P VER="What do you want to do? "
IF NOT %VER%=="" SET VER=%VER:~0,1%
IF %VER%==1 GOTO SPSO
IF %VER%==2 GOTO MP
GOTO Menu
:: ----------------- Option 1 ------------------
:SPSO
CLS
ECHO.
ECHO //////////////////////////////////////////////
ECHO ////                WARNING               ////
ECHO //////////////////////////////////////////////
ECHO.
ECHO Starting the Singleplayer / Special Operations
ECHO You must not close this window
ECHO.
ECHO.
CD /D "%IW5%"
COPY /V /Y "%IW5%\TeknoMW3-Backup\SPSO\TeknoMW3.dll" "%IW5%\TeknoMW3.dll"
TeknoMW3.exe
COPY /V /Y "%IW5%\TeknoMW3-Backup\MP\TeknoMW3.dll" "%IW5%\TeknoMW3.dll"
EXIT
:: ----------------- Option 2 ------------------
:MP
CLS
ECHO.
ECHO //////////////////////////////////////////////
ECHO ////                WARNING               ////
ECHO //////////////////////////////////////////////
ECHO.
ECHO Starting the Multiplayer
ECHO You can close this window after launching the Launcher
ECHO.
ECHO.
CD /D "%IW5%"
COPY /V /Y "%IW5%\TeknoMW3-Backup\MP\TeknoMW3.dll" "%IW5%\TeknoMW3.dll"
TeknoMW3_Client_Launcher.exe
EXIT
```
4. Save it where you have the game (and TeknoMW3 2.8.0.4) installed with the name `TeknoMW3-Client.bat` (for example).
5. Start the `TeknoMW3-Client.bat`, type the number of the TeknoMW3 you want to start (`1` for **2.92** and `2` for **2.8.0.4**) and press <kbd>Enter</kbd>.

<blockquote>
<p>⚠️<b>Notice</b><br>
<b>-</b> The <b>Batch</b> for the <b>SP / SO</b> causes that, when <b>TeknoMW3.exe</b> ends at 100% (it shouldn't even appear in the process list), it will copy the <b>TeknoMW3.dll</b> from 2.8.0.4.<br>
&nbsp;&nbsp;<b>*</b> I do it like this in case you only want to use this .bat only to play SP / SO, while for the MP you will still run your TeknoMW3_Client_Launcher.exe.</p>
</blockquote>