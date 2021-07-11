# Setup

## Installing uLaunch

1. Download the latest release ZIP.

> Note: this project is released and meant to be used with Atmosphere, so use it with different CFWs at your own risk.

2. Copy everything inside the ZIP to the root of your SD card.

   - If you have never used uLaunch or any kind of HOME menu replacement (NXThemes don't count) you wouldn't need to overwrite any files.

   - You don't need to remove your normal HOME menu themes (NXThemes) in order to install uLaunch. Those themes are at a `romfs` dir inside `contents/0100000000001000`, while uLaunch's only file in that folder is `exefs.nsp`.

3. Launch your CFW (using emuMMC or sysMMC shouldn't make a difference) and enjoy your custom, new HOME menu!

## Removing uLaunch

> Important: make sure you don't remove anything else but the stuff mentioned here, in order to avoid any potential trouble!

1. If you'd like to keep your custom themes, menu entries, config, etc. then just remove `contents/0100000000001000/exefs.nsp` inside Atmosphere's directory. If you happen to reinstall uLaunch later following the steps mentioned above, your previous themes, config, etc. you will still preserve your themes, config, etc. prior to the removal.

2. If you'd like to remove everything, then also remove the `ulaunch` folder on the root of the SD card.

> Note: if you use any HOME menu modification - like NXThemes - make sure you do not delete the entire `0100000000001000` folder, just the `exefs.nsp` file!