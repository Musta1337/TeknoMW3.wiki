<blockquote>
<p><b>⚠️ Notice</b><br>
<b>-</b> This hasn't been 100% tested.<br>
&nbsp;&nbsp;<b>*</b> It should work fine.<br>
<b>-</b> The idea is that you can have your copy of the game on Steam and TeknoMW3 without problems.<br>
&nbsp;&nbsp;<b>*</b> Nothing about having 2 copies of the base game (one for Steam and one for TeknoMW3).</p>
</blockquote>

## Requirements
- **Read before you do, so you don't make errors.**
- Have installed [Link Shell Extension](https://schinagl.priv.at/nt/hardlinkshellext/linkshellextension.html).
  - Obviously, you can use other programs that do the same or do everything in the _Command Prompt_ using `MKLINK`.
- A clean copy of the [Call of Duty: Modern Warfare 3](../wiki/Base-Game---DLC) on Steam.
  - DLCs aren't obligatory, you could even install them in TeknoMW3 (avoiding problems in Steam, in case you haven't bought them).
- Having an idea of [How to install TeknoMW3 Client](../wiki/Client).
- Have an idea of the files to be edited/replaced.

## Installation / Configuration Process
1. Go to where you have the base game (`\steamapps\common\Call of Duty Modern Warfare 3`) and make a folder named `TeknoMW3`.
2. Inside the `TeknoMW3` folder, you will have to install the [New TeknoMW3 Client Launcher](../wiki/Frequently-Asked-Questions#where-can-i-download-the-latest-version-of-teknomw3) as well as the [Update 1.4.382](../wiki/Update-1.4.382).
3. In the base game folder, you select everything except:
    - iw5mp.exe
    - iw5mp_server.exe
    - admin
    - main
    - players2
    - zone
      - And some other file/folder that shouldn't be read/modified by TeknoMW3 (for example, I don't know if Steam uses a folder named `dw` like TeknoMW3).
4. Right click and select **Pick Link Source**.
5. Inside the `TeknoMW3` folder, right click, select **Drop As...** and finally **Symbolic Link**.
6. Now create a `main` folder, another `zone` and within this `spanish` (or whatever language you have the base game in).
7. Inside the `main` folder of the base game, you select everything except:
    - demo
    - localized_spanish_iw00.iwd (in case you do the **Manual Mode** of the [How can I play TeknoMW3 in any language?](../wiki/Update-1.4.382#how-can-i-play-teknomw3-in-any-language) Because you should copy it, paste it into `TeknoMW3\main` and edit it there).
      - And some other file/folder that shouldn't be read/modified by TeknoMW3 (I don't think there's any).
8. Right click and select **Pick Link Source**.
9. Inside the `main` folder of `TeknoMW3`, right click, select **Drop As...** and finally **Symbolic Link**.
10. Inside the `zone\spanish` folder of the base game, you select everything except:
    - localized_ui_mp.ff
      - And some other file/folder that shouldn't be read/modified by TeknoMW3 (I don't think there's any).
11. Right click and select **Pick Link Source**.
12. Inside the `zone\spanish` folder of `TeknoMW3`, right click, select **Drop As...** and finally **Symbolic Link**.
13. If everything is OK, you can now start **TeknoMW3** and make this one work without problems.
    - And after closing TeknoMW3, you can start your game in **Steam** without any problem. :P 