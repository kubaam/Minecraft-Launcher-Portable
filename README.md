# Minecraft Launcher Portable

A small Windows batch script that downloads the official Minecraft launcher into a folder and keeps the game data beside it, for players who want Minecraft on a USB drive or in one movable folder.

[![License: MIT](https://img.shields.io/github/license/kubaam/Minecraft-Launcher-Portable)](LICENSE)
[![Stars](https://img.shields.io/github/stars/kubaam/Minecraft-Launcher-Portable)](https://github.com/kubaam/Minecraft-Launcher-Portable/stargazers)

## Quick start

```bat
git clone https://github.com/kubaam/Minecraft-Launcher-Portable.git
cd Minecraft-Launcher-Portable
.\Minecraft-Launcher-Portable.bat
```

No Git? Use **Code > Download ZIP**, extract it, and double-click `Minecraft-Launcher-Portable.bat`.

Press **Y** to download the launcher, then **Y** again to start it. You need your own Minecraft account.

## What it does

- Creates the `GameData` folders if they are missing.
- Offers to download `Minecraft.exe` from Mojang's server (`launcher.mojang.com`) if it is not there yet.
- Asks before it launches, then starts the launcher with `--workDir` set to the portable data folder.

The script itself does not change the registry or ask for administrator rights.

## Folder layout

```
your-folder\
  Minecraft-Launcher-Portable.bat
  GameData\
    Minecraft\Minecraft.exe      the launcher
    AppData\.minecraft\          game data folder passed to the launcher
```

- **Move to another PC:** close Minecraft and copy the whole folder.
- **Back up:** copy `GameData\AppData\.minecraft`.
- **Download the launcher again:** delete `GameData\Minecraft\Minecraft.exe` and run the script.

## Requirements

- Windows with PowerShell, which Windows 10 and 11 include
- An internet connection for the first download, and for the files the launcher itself fetches

## Limits

- `GameData` is created in the current directory. Double-clicking uses the script's own folder; from a terminal, `cd` to that folder first.
- Only the game folder is redirected. Anything the launcher or Windows stores elsewhere, such as in your user profile, stays on that PC.
- The script does not check a checksum or signature for the downloaded file.
- It does not import an existing `%APPDATA%\.minecraft` folder. To bring your worlds, copy its `saves` folder into `GameData\AppData\.minecraft`.

## Troubleshooting

**The window closes immediately.** Check the folder path for parentheses, such as `Minecraft (1)`. They break the script. Rename the folder and try again.

**"Download failed".** Check your connection, and make sure the folder is writable and its path has no apostrophe. You can also save [Minecraft.exe](https://launcher.mojang.com/download/Minecraft.exe) into `GameData\Minecraft` yourself.

## Contributing

Issues and pull requests are welcome.

## License

[MIT](LICENSE). This is an unofficial project, not affiliated with Mojang or Microsoft. Minecraft's own terms apply to the game and its launcher.
