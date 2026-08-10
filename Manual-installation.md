# ⚙️ Install UE4SS v3 (requirement)

## 📥 Download UE4SS for Grounded

Download and install UE4SS for Grounded (choose one of the two links):
- [https://www.nexusmods.com/grounded/mods/198](https://www.nexusmods.com/grounded/mods/198)
- [https://www.nexusmods.com/grounded/mods/201](https://www.nexusmods.com/grounded/mods/201)

### 🎮 Steam version

Unzip the UE4SS archive into `(GameInstallDir)\Maine\Binaries\Win64\`

Example of an installation of UE4SS on the Steam version of the game:

```
\Steam\steamapps\common\Grounded\
└── Maine\
    ├── Binaries\
    │   └── Win64\
    │       ├── ue4ss\
    │       │   ├── Mods\
    │       │   │   ├── BPML_GenericFunctions\
    │       │   │   ├── BPModLoaderMod\
    │       │   │   ├── CheatManagerEnablerMod\
    │       │   │   ├── ConsoleEnablerMod\
    │       │   │   ├── Keybinds\
    │       │   │   ├── LineTraceMod\
    │       │   │   ├── shared\
    │       │   │   └── SplitScreenMod\
    │       │   ├── UE4SS.dll
    │       │   ├── UE4SS.log
    │       │   └── UE4SS-settings.ini
    │       ├── Maine-Win64-Shipping.exe
    │       └── dwmapi.dll
    ├── Config\
    ├── Content\
    └── Plugins\
```

### 🏢 Windows Store/Xbox Pass version

This specific guide for the Windows Store/Xbox version has not been verified. Some steps or folder paths may be incorrect. Use at your own risk.

Unzip the UE4SS archive into `(GameInstallDir)\Maine\Binaries\WinGDK\`

Example of an installation of UE4SS on the Windows Store/Xbox Pass version of the game:

```
├─ Grounded
│  ├─ Content
│  │  ├─ Maine\
│  │  │  ├─ Binaries\
│  │  │  │  ├─ dwmapi.dll
│  │  │  │  ├─ ue4ss\
│  │  │  │  │  ├─ Mods\
│  │  │  │  │  │  ├─ BPML_GenericFunctions\
│  │  │  │  │  │  ├─ BPModLoaderMod\
│  │  │  │  │  │  ├─ CheatManagerEnablerMod\
│  │  │  │  │  │  ├─ ConsoleEnablerMod\
│  │  │  │  │  │  ├─ Keybinds\
│  │  │  │  │  │  ├─ LineTraceMod\
│  │  │  │  │  │  ├─ shared\
│  │  │  │  │  │  ├─ SplitScreenMod\
│  │  │  │  │  ├─ UE4SS.log
│  │  │  │  │  └─ UE4SS-settings.ini
```

## 🖥️ Command-line pop-up window (optional)

Some mods may display a (black) command-line pop-up window. To avoid this, enable the console:

Open the `UE4SS-settings.ini` file.

In the file, search for and set `ConsoleEnabled` to `1`. Like that:

```ini
[Debug]
; Whether to enable the external UE4SS debug console.
ConsoleEnabled = 1
GuiConsoleEnabled = 0
GuiConsoleVisible = 0
```

**🔗 More information:**
* 📑 [https://docs.ue4ss.com/dev/installation-guide.html (Official Installation Guide)](https://docs.ue4ss.com/dev/installation-guide.html)
* 💬 [UE4SS Discord Server Invite](https://discord.gg/7qhRGHF9Tt)


***

# How to install a mod

## 🎮 Steam version

Unzip the mod archive into `(GameInstallDir)\Maine\Binaries\Win64\ue4ss\Mods\`

How to find the game install directory in Steam? Right click on the game > Manage > Browse local files.

You can copy `options.example.lua` (if exists) to `options.lua` otherwise it will be automatically copied on first run.

## 🔄 How to update a mod?

⚠️ If there is an `options.lua` file in the mod and if you already have an older version of the mod installed, delete your existing `options.lua` file or merge it with the new one.