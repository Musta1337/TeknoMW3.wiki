# Notice
- These instructions explain **how to download MW3 using the Steam Console**.
- Note: **Call of Duty: Modern Warfare 3 - Dedicated Server** is available for free via Steam.

# Requirements
- **Steam must be installed.**
- You must be **logged in** to your Steam account.

# Summary
This guide covers:
1. **Opening the Steam Console**
2. **Downloading MW3 using the Steam Console**
3. **Merging the MW3 game files** to create a functional MW3 installation
4. **Installing TeknoMW3**

# 1. Opening the Steam Console
- Press ``Win + R`` on your keyboard to open the **Run dialog**, then enter ``steam://open/console`` to open the **Steam Console**.
- Alternatively, enter ``steam://open/console`` into your web browser's address bar.
- The **Steam Console** will open **inside the Steam application**.

# 2. Downloading MW3 using the Steam Console
- In the **Steam Console window** that opened, **enter the following commands one after another** to download the MW3 game files:

```
download_depot 42750 42682 2661317971072643596
```
```
download_depot 42750 42683 1595601894688570808
```
```
download_depot 42750 42751 9089183337461621316
```

- Important Notes:
    - Paste each `download_depot` command individually into the Steam Console.
    - The Steam Console does not show the download progress. **You will only see a message once a depot finishes downloading** (e.g., `Depot download complete : ...`).
    - **The total download (~14 GB) is finished only after you see three completion messages** (one for each depot).
        - Depending on your download speed, **it will take a while before you receive all completion messages**.
    - If a download fails, simply re-enter the command for that specific depot.
    - Once all three downloads are complete (**once you have received three completion messages**), proceed to the next step, where a script will automatically merge the downloaded game files to create a functional MW3 installation.
    
# 3. Merging the MW3 game files
- Before continuing, **make sure all three downloads from the previous step are finished**.
- Download the [MERGE-MW3-FILES.bat](https://github.com/Musta1337/TeknoMW3/raw/refs/heads/master/Resources/Tools/MERGE-MW3-FILES.zip) script file and **run it as Administrator to merge the downloaded game files**.
    - This script automatically merges all the downloaded game files into ``C:\Call of Duty Modern Warfare 3`` to create a functional MW3 installation.
        - Optional: To change the game's final location, edit the destination path in the script file before running it.
    - The merging process should only take a few seconds.
- **Once the script finishes, MW3 will be ready for the [TeknoMW3 installation](#4-installing-teknomw3).**

# 4. Installing TeknoMW3
- **To play TeknoMW3:** Go to [How to play TeknoMW3](Client#how-to-install-teknomw3) and continue with the installation instructions there (continue with step 2).
    - You just have to put the [TeknoMW3 Client Launcher](https://github.com/Musta1337/TeknoMW3/raw/master/TeknoMW3/TeknoMW3_Client_Launcher.exe) into your MW3 game folder and run it.
- **To host a TeknoMW3 Server:** Go to [How to set up a TeknoMW3 Server](Server#requirements) and continue with the installation instructions there (continue with step 2).
    - To set up a **TeknoMW3 Server on Linux**, follow [this guide](Server-Ubuntu#note).
