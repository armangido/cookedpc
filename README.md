# Ni Zhan client v155

In preparation for beta testing the server and see 
which natives crashes and gets hit so it can be 
ported faithfully from the v155
The full game client, version 1.0.1.155, split into 7-Zip files.

**Download: https://github.com/armangido/cookedpc/releases/tag/v155**

- `NiZhan_Client.7z.001`: launcher, program files, movies and settings
- `CookedPC_*.7z.*`: game data (maps, characters, weapons and so on)

## Easy install (recommended)

1. Download only [Install.bat](https://github.com/armangido/cookedpc/releases/download/v155/Install.bat).
2. Double-click it. If Windows warns about an unknown publisher, click **More info > Run anyway**.
3. Press Enter to use the folder it suggests, or type another one. It finds a disk with enough space by itself. If you already have the game, type its folder instead.
4. Press Enter for English, or type **N** for Chinese.
5. Wait until it says **Done**, then start the game with the **Ni Zhan** shortcut on your desktop, or type `Ni Zhan` in Windows search.

It downloads about 59 GB, checks every file and unpacks it for you. You need Windows 10 or newer and about 110 GB of free space.

**If it stops, run `Install.bat` again and choose the same folder.** It continues where it left off. Don't delete the `_download` folder until it is done.

## English with automatic updates

- **New install:** press Enter when `Install.bat` asks about English.
- **You already have the game:** download [Install.bat](https://github.com/armangido/cookedpc/releases/download/v155/Install.bat) again, run it, type your game folder and press Enter for **1** (English). It does not download the game again.

After that, always start the game with the **Ni Zhan** shortcut. It gets new translations first and then opens the game. If you start `TCLS\Client.exe` yourself, the game works but does not get new translations.

To go back to Chinese, run `Install.bat` again and choose **2**.

## Manual install

You need about 165 GB of free space: 59 GB for the download and 106 GB for the game.

1. Download **every** file from the release into one folder.
2. Install [7-Zip](https://www.7-zip.org/).
3. Make a new empty folder for the game, for example `D:\NiZhan`.
4. In the download folder, select all the files that end in `.7z.001`, then right-click > 7-Zip > Extract files...
5. Choose your game folder, and untick the option that adds a separate subfolder for each archive.
6. Start the game with `TCLS\Client.exe`.

You only open the `.001` files. 7-Zip finds `.002`, `.003` and so on by itself.

When it is done, the game folder should contain `TCLS`, `Binaries` and `TGame`, and `TGame` should contain `CookedPC`.

## Check your download (optional)

`SHA256SUMS.txt` lists the SHA-256 of every file. If 7-Zip reports an error, download the damaged file again.
