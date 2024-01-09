# GreenLuma
## Game not Unlocking
If the game fails to unlock, simply cancel the game startup by clicking the ``LAUNCHING`` button in the game selection menu. Confirm the cancellation by clicking "Yes" and then relaunch the game. This should resolve the unlocking issue.

## Failed to run DLLInjector.exe
Make sure your antivirus is disable or make an exception for Playnite folder (this is where GreenLuma store the files including DLLInjector) and Steam folder.

## Game starting without DLLInjector.exe on GreenLuma NormalMode
In addons settings, increase your Wait for the DLLInjector/Steam to start/exit value. Set to 1000 is recommended.
Also this plugin does not work with Steam Launcher Utility plugin by **darklinkpower**

# Goldberg
## DLC/Others not working.
This issue is likely due to the plugin being unable to create a symlink steam_settings folder into the coldclient folder. Simply turn on Developer Mode in Windows Settings to allow users to create symlinks without running as Admin. Alternatively, you can run Playnite as an Administrator.