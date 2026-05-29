## Table of contents
- [Prerequisites](#Prerequisites)
- [Troubleshooting](#Troubleshooting)

## Prerequisites

To run Windows games, you must have the following installed on your system:
- `wine`: By default, Minigalaxy expects an executable named `wine` in its `PATH`.  
  It is possible to use another `wine` variant or implementation (like Proton or UMU), but this requires advanced configuration.
- `winetricks`: This is optional, but very helpful for a lot of games.
- `wine-mono`: Mono (the linux implementation of .NET-Framework) isn't needed by a lot of games, but wine can be very persistent in asking about it when starting a prefix.
- To install them, Minigalaxy must be configured to show windows games

It is also helpful to have a basic understanding of [Wine](https://gitlab.winehq.org/wine/wine/-/wikis/Wine-User's-Guide#using-wine).

## Troubleshooting

Always try to remove unnecessary complexity first:

1. Make sure to use the most recent version of Minigalaxy.
2. When using the Minigalaxy flatpak, install and run it from a native package or from sources directly instead.  
   This step often gets games able to run which didn't work before.  
   Reason: The flatpak adds an additional layer of sandboxing and issues with libraries.
3. If you have installed any DLC, please uninstall the game and re-install it. Do not reinstall the DLC and try again.
4. If you manipulated the file system path to the game e.g. with with links, or renamed any content of the game's install dir, do a fresh install.
5. Make sure that the file system where the game is installed supports soft links, e.g. `ext3` or `ext4`.  
   Reason: This is a hard requirement - Minigalaxy makes use of links to set up the wine prefix.
   
Once you have made sure that the minimal basic structure is as expected, you can try to find the cause of your issue.  
If you have detected the issue and can't fix it on your side, please create a ticket and supply as much of the following information as possible:

- The game name and version
- The output of `ls -l ~/GOG Games/<game-name>`
- Any file named `goggame-xxxx.info`.
- Start Minigalaxy with the environment `MG_DEBUG=1` and repeat your test while writing the output to a file,  
  e.g. use `MG_DEBUG=1 minigalaxy > install-game-fails.log`, then try to install the game that fails.  
  Then upload that log file to your issue.

Issues with Windows games can generally be grouped into 3 categories: Installation, Launching and Running.  
This distinction is important because the way to fix it is different in each category. 

### Installation issues

#### Corrupted downloads

The most probable cause of installation issues is a corrupted download which can happen if you download a very large game over a span of multiple days.
Minigalaxy should be able to detect corruption and re-download the problematic files on its own. 

But it is also possible to enforce a full redownload by manually deleting any partial downloads:

If you have the option 'keep installers' enabled, the downloaded files are located in:  
`~/GOG Games/installer/<game-name>` (default)

Otherwise, the default temporary download location is `~/.cache/minigalaxy/download/<game-name>`.

When a game's download directory is deleted, Minigalaxy will fully restart all file downloads for the game.  

If the corruption error doesn't disappear even after multiple restarts of the download, the cause is more likely to be faulty hardware:

- HDD / SSD failure
- RAM failure or incompatibility with the board/bios
- Network issues, either hardware based or caused by proxies etc.
- Very rarely there might also be an issue with the CPU failing in some calculations

#### The installation is stuck

Minigalaxy tries to launch the original offline installer as provided by GOG with `wine`.
Depending on the game and your machine, the progress bar of the main installer can remain unchanged for a long time. 
As long as the 'ads' shown in the installer still keep changing, the process itself should not be stuck or frozen.

Occasionally, additionally required software like DirectX will be installed by the main installer after it is done.  
This is a situation which was known to freeze Minigalaxy in the past because wine sometimes produced more output than Minigalaxy
was able to buffer. This should be fixed.  
If it still happens and your version of Minigalaxy is up-to-date, please create an issue with your game and a log excerpt.

### Launching issues

Launching is the process when Minigalaxy tries to locate the executable to start and the arguments needed, which will then be passed to the OS. Analysing launching issues only makes sense when the installation was successful and complete.

Issues here happen when there is a problem with the `goggame-xxx.info` file in the game directory, or when it doesn't exist in the first place.  
Minigalaxy has a few fallback mechanisms where it searches for a `.lnk` file or the `.exe` directly (while excluding some well-known invalid names).  
However, this also doesn't work in all situations, as some games might have several `.exe` files and Minigalaxy doesn't always know which one to take.

If the game you want to start happens to be one of the few exceptions and a wrong executable is launched (or none at all),
please create an issue.

Optionally, you can try a workaround to trick Minigalaxy.  
This works when there is no `exe` file in the game's root directory: 
1. Locate the real executable yourself
2. In a terminal, enter the game's main directory,  
   e.g. `[~] cd ~/GOG Games/<game-name>`
3. Create a link in the root directory to the real executable,  
   e.g. `[~/GOG Games/<game-name>] ln -s bin/launcher.exe run-game.exe`
   
This will not work when there are multiple `exe` files in the game's root directory because Minigalaxy does not check the files in any deterministic order.

### Issues with running a game

When Minigalaxy was able to correctly **start** the game (and wine) process, the game might still fail to run or crash.

These kinds of issues can't be dealt with by Minigalaxy because these happen when the game's wine prefix is missing some configuration or dependency.

Fixing issues here often requires a combination of research and trial-and-error with applying range of different winetricks.

What is needed here is highly dependent on the system's wine installation (or variant chosen) and - possibly optional - additional libraries:
- The wine version in general
- Bitness of the build. 32bit, 64bit with "old" WoW mode or with the new "experimental" WoW mode. The "old" WoW build requires 64bit AND 32bit libraries on the system when 32bit games shall be run. The new mode theoretically only need 64bit, but seems to have issue with very old games (16bit era).
- Installed gstreamer plugins. This depends on bitness and media files used by the game.

#### Common fixes for 'vanilla' wine

For a lot of games, a quick google search can bring first hints about necessary tricks or workarounds. Check results from **winehq** and **protondb** first (some 'protontricks' are basically winetricks and can be applied just the same).

- Make sure to install all gstreamer plugins, including the "bad" ones. Depending on the wine build, in both 32bit and 64bit.
- `winetricks dxvk`: Starting with wine version ~9 or higher, this is often enough to get most modern games running. Be aware, however, that this could be considered to be a hack which might get you banned from MP games, according to [the author of DXVK](https://github.com/doitsujin/dxvk#online-multi-player-games).
- Sometimes, the media decoding in wine and gstreamer doesn't work or is missing codecs. In these situations it might help to install the codecs in the wine prefix instead. Winetricks to try for that are:  
  * `allcodecs` as a convenient, but possibly unnecessarily large "fix-all" (contains all except windows media wma/wmv)

(This section is still WIP)