<p align="center">
  <img src="screenshot/banner-readme.png" alt="Mod Manager, a PineLoader mod" width="960">
</p>

<p align="center">
  <a href="https://github.com/EuroCent82/ModManager">GitHub</a>
  &nbsp;·&nbsp;
  <a href="#window">Window</a>
  &nbsp;·&nbsp;
  <a href="#install">Install</a>
  &nbsp;·&nbsp;
  <a href="#author">Author</a>
</p>

<p align="center">
  A PineLoader mod for Pionero Capital.<br>
  The main menu gets a Mod-Manager button.<br>
  The window lists installed mods, their descriptions, and the options from each config.
</p>

<p align="center">
  <a href="https://github.com/EuroCent82/ModManager"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-EuroCent82%2FModManager-245C48?style=flat-square"></a>
  <a href="LICENSE"><img alt="Apache License 2.0" src="https://img.shields.io/badge/license-Apache%202.0-D5B41A?style=flat-square"></a>
  <a href="https://github.com/EuroCent82/PineLoader/releases/latest"><img alt="PineLoader 1.1.0-alpha" src="https://img.shields.io/badge/PineLoader-1.1.0a-04221a?style=flat-square"></a>
  <img alt="Version 1.0.3" src="https://img.shields.io/badge/version-1.0.3-245C48?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/EuroCent82/ModManager/releases/latest"><img alt="Download 1.0.3" src="https://img.shields.io/badge/download-1.0.3-D5B41A?style=flat-square"></a>
</p>

The loader is [PineLoader 1.1.0-alpha](https://github.com/EuroCent82/PineLoader/releases/latest). The same guide is on [PineLoader.dev](https://pineloader.dev). This repository holds the Mod Manager release. The public name is Mod Manager. The folder and the DLL are `ModManager`.

Glovebox does not need this mod. Without Mod Manager, Glovebox still reads `Config\Glovebox.ini` and still opens on its key.

## Window

The button sits at the lower right of the main menu and while the settings overlay is open. It stays hidden during free play. A click on the plug turns a mod on or off for the next start. Saved options are written to the matching file in `PineLoader\Config`. Only mods that are present are listed. On the current game the menu patch leaves the filled settings list unchanged.

## Install

Install PineLoader first, then Mod Manager. The same steps are in [instructions.txt](instructions.txt).

### PineLoader

1. Download [PineLoader 1.1.0-alpha](https://github.com/EuroCent82/PineLoader/releases/latest). The file is `PineLoader-1.1.0-alpha-win-x64.zip`.
2. Unpack it into a folder named `PineLoader` next to the game, so the program is `Pionero Capital\PineLoader\PineLoader.exe`.
3. Close the game and start `PineLoader.exe` once. The loader saves the official file as `PioneroCapital-Win64-Game.exe` and points `PioneroCapital-Win64-Shipping.exe` at itself.
4. Leave the Steam launch options empty. **Play** in Steam starts PineLoader first.

### Mod Manager

1. Download [Mod Manager 1.0.3](https://github.com/EuroCent82/ModManager/releases/latest). The file is `ModManager-1.0.3.zip`.
2. Copy the `ModManager` folder from that zip into `PineLoader\Mods`. The file is `ModManager.dll`.
3. Start the game through PineLoader. Open the main menu and choose Mod-Manager.

## Author

EuroCent82. The site is [PineLoader.dev](https://pineloader.dev). PineLoader is [release 1.1.0-alpha](https://github.com/EuroCent82/PineLoader/releases/latest).

## License

Apache License 2.0. The full text is in [LICENSE](LICENSE).
