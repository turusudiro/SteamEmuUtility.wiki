# Setup Your Steam Web API Key

1. Get your Steam Web API Key by clicking [here](https://steamcommunity.com/dev/apikey).
2. Enter your key in Addon settings > General Settings > Steam WEB API Key and click Save.

**Note:** Obtaining a Steam Web API Key is optional. It is primarily used for generating Goldberg Achievements or improving DLC accuracy.
# Using ACF Generator
1. **Open the ACF Generator**  
   - Go to the **Extensions** menu (top left corner).  
   - Click the **Playnite icon** > **Extensions** > **Steam Emu Utility** > **Open ACF Generator**.  

2. **Find and Fill in the App ID**  
   - If you already know the **App ID**, enter it in the **App ID** section.  
   - If you don’t know the **App ID**, click the **Search** button and find it by name.  

3. **Generate the ACF File**  
   - Click the **Apply** button (bottom right corner).  
   - Wait a moment for the process to complete.  

4. **Move Game Content**  
   - Click the **Open** button next
   - Go to `Common` folder inside the opened folder.  
   - Move your **game folder** into this folder.  
   - Rename the **game folder** to match the **Install Dir** name.  

5. **Refresh and Check Status**  
   - Click the **Refresh (↻) icon**.  
   - Check if the status says **Ready**.  
   - If not, go through the steps again to make sure nothing was missed.  

# Using GreenLuma
## Enable Feature in Game Library

1. Right-click on the game library and ensure it's from the Steam library plugin.
2. Navigate to Steam Emu Utility > Enable GreenLuma, and choose your desired option.
3. Click Play on the selected game.

# Using Goldberg
## Enable Feature in Game Library
**This action will uncheck _Include library integration play action_ option on the game action**

1. Right-click on the game library and ensure it's from the Steam library plugin.
2. Navigate to Steam Emu Utility > Enable Goldberg.
3. Click Play on the selected game.

## Disable Feature in Game Library
**Always use Steam Emu Utility > Disable Goldberg**

This will enable the _Include library integration play action_ option on the game action.
# Using Goldberg with GreenLuma
## Using Goldberg with Cloud Save (Not all games are supported)
**MAKE SURE YOUR GOLDBERG STEAMID MATCHES THE STEAMID YOU WANT TO SYNC CLOUD SAVE.**
<br><br>
If you already have save progress in the Goldberg appdata folder with a different SteamID that you want to sync, do not use these options unless you want to overwrite your save and start from the beginning.

**Enable Options**

1. Right-click on the game library and ensure it's from the Steam library plugin.
2. Navigate to Steam Emu Utility > Open Goldberg config generator for _**Count**_ Games.
3. In the right pane you will see some options, on Game section check **Enable Cloud Saving**.

**Note: This will add symbolic link from Goldberg Saves folder into Steam userdata.**

**If the checkbox is greyed out**

- Make sure there are already save file in Steam userdata folder.
- SteamID must be match from Steam Account you want to sync with the Goldberg Emu one.
- Some games like [TEKKEN 7](https://steamdb.info/app/389730/ufs/), [UNCHARTED™: Legacy of Thieves Collection](https://steamdb.info/app/1659420/ufs/), [ONE PIECE: PIRATE WARRIORS 4](https://steamdb.info/app/1089090/ufs/) have different structure folder save, so they are not saved in userdata. In this case if you want sync to the cloud, just match your SteamID and create a save file with GreenLuma.

**Optional: If You Want to Sync the Save After Playing the Game**


4. Check the option in Addons settings on Goldberg Settings tab **Open Steam and unlock with the last stopped game after exit.**
