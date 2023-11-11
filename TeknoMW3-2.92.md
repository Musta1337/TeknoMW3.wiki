<blockquote>
<p>⚠️<b>Notice</b><br>
<b>-</b> TeknoMW3 no longer provides support for this version.<br>
&nbsp;&nbsp;<b>*</b> But it's the latest version that has support for SP / SO.<br>
<b>-</b> You will be able to play, but we are not obliged to help you.<br>
<b>-</b> We recommend to install TeknoMW3 Multiplayer.
</p>
</blockquote>

## Note
- **TeknoMW3 does not support piracy**, this means:
  - We do not provide any game files.
  - We only support original game files from Steam. We will not help you, if you downloaded the game from any other sources than Steam.

## TeknoMW3 2.92 (2.9.2.0)
- If you only want to play **Singleplayer** (SP), **Special Operations** (SO) and/or **Cooperative** (SO only), follow the instructions below.
- If you want to play **Multiplayer** (MP), install [TeknoMW3 Multiplayer](../wiki/Client).
  - Use separate folders for Multiplayer (MP) and Singleplayer (SP/SO) installations.

## Requirements
- An installation of **[Call of Duty: Modern Warfare 3](../wiki/Base-Game---DLC)**.
  - DLC's aren't required, unless you want to play something from a DLC.
- The `iw5sp.exe` file from **Update 1.9.446**. We do **not** provide this file, so it's up to you to have it.
- Allow `iw5sp.exe` through the Windows Firewall (and any other Firewall).
- If you want to play with another person who is not connected to the same network/router as you (not LAN), then the Host must forward the selected port (alternatively, use software like Hamachi/Radmin to simulate a LAN).


## Installation
1. Download and install the **[Base Game](../wiki/Base-Game---DLC)**.
    - You may need to manually install the **[Visual C++ 2008 Redistributable](https://download.microsoft.com/download/5/D/8/5D8C65CB-C849-4025-8E95-C3966CAFD8AE/vcredist_x86.exe)** (`vcredist_x86.exe`) and **[DirectX](https://www.microsoft.com/en-US/download/details.aspx?id=35)** (`DXSETUP.exe`) from the `Redist` folder.
2. Go to where you have the base game installed (`\steamapps\common\Call of Duty Modern Warfare 3`) and copy the entire game folder to a different location.
    - For example: `C:\Games\TeknoMW3-SP`. This is where you will install everything (step 3 onwards).
3. Copy the `iw5sp.exe` file from **Update 1.9.446** and paste it into your game folder.
    - It's recommended to create a backup of the original file that you are going to replace.
4. Download **[TeknoMW3 - 2.92](https://github.com/Musta1337/TeknoMW3/raw/master/TeknoMW3/2.92/TeknoMW3-292.zip)** and extract the files into your game folder.
5. Run **TeknoMW3.exe** and continue with the [Configuration](../wiki/TeknoMW3-2.92#configuration).

## Configuration
### As Host
- **IP Address and Port (MP only)**: In the first field, enter your own **Internal IPv4** (e.g. `192.168.1.100`). In the second field, enter a **Port** that isn't in use (e.g. `27016`).
- **Settings**: Enter your player name (alphanumeric characters only) and the Field of View (FOV).
- **Coop**: Click on `Start as host` to open your game. Once inside the game, click on **TeknoGods Coop**. Now the **Client** can start to connect. Configure everything as you like and click `START OP` when you and the Client are ready.

### As Client
- **IP Address and Port (MP only)**: In the first field, enter the **Internal IPv4** (e.g. `192.168.1.100`) **of the Host** in the case of LAN, or the **External IPv4** (e.g. `216.58.202.35`) **of the Host** in the case of Internet (not LAN). In the second field, enter the **Port of the Host** (e.g. `27016`).
- **Settings**: Enter your player name (alphanumeric characters only) and the Field of View (FOV).
- **Coop**: Click on `Start as client` to open your game. Once the Host tells you that everything is ready, click on `TeknoGods Coop` and it will connect you to the Host (if everything goes well, of course).