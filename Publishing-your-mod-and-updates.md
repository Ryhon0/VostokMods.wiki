VostokMods' mods are published to [ModWorkshop](https://modworkshop.net/g/road-to-vostok).  
To publish a mod, press the "Upload Mod" button in top left, enter the mod name and description and select "Road to Vostok" in the Game field, select the mod category and press the floating submit button in the bottom middle of your screen.
Press the "Return to Mod Page" in top left, then press the "Edit Mod" button in the same place.
Go to the "Downloads & Updates" tab and drop the zipped mod.  
In the "Dependencies & Instructions" tab, select the "VostokMods .ZIP" instruction template and add any extra instructions or dependencies your mod needs.  
When you're ready to publish your mod, press the "Publish Mod" button in top left.  

# Updates
Mod updates are published the same way.  
After uploading a new version, click the radio button next to the latest version.  
It is recommended to set the version name in the gear menu for each file.  

# Auto-updates
To add auto-updates, modify your `mod.txt` to include this section:
```toml
[updates]
modworkshop=49869
```
Replace the `49869` with your mod's ModWorkshop ID, located in the URL, e.g. `https://modworkshop.net/mod/50613/edit` -> 50613.  
In the "Downloads & Updates" tab, every time you upload a new version, you have to change the "Version" field in Updates to the same value as in your `mod.txt`'s.  
If the installed mod's version doesn't match the version set in the Updates tab, the mod loader will download the primary download file, selected with the radio button