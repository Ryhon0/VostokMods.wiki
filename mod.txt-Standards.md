`mod.txt` is used to store information about the mod like it's name, ID and version.  
Because it's a [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html), it can also store any arbitrary piece of information.  
For this information to be useful, it needs to be stored in a standardized way.  
Mods can read other mods' configs using the [ModLoader](https://github.com/Ryhon0/VostokMods/blob/master/Injector/ModLoader/ModLoader.gd) class located in `/root/ModLoader`.  
Below is a non-exhaustive list of standards.  

# VostokMods
## Core
The bare minimum needed for a mod to function
```ini
[mod]
name="Human-readable mod name"
id="internal-mod-id"  ; Recommended to only use a-z, - and _
version="0.0.1"       ; Recommended to be in the SemVer format
```
## Autoloads
A list of scripts or scenes extending `Node` to be loaded when this mod gets loaded.  
The node gets added to `/root/` with the name being it's key.  
```ini
[autoload]
MyModMain="res://MyMod/Main.gd"
```
## Updates
Used for automatic mod updating. Currently only supports mods hosted on ModWorkshop.  
For more info, see [Publishing your mod and updates](Publishing-your-mod-and-updates).  
Including a ModWorkshop ID also adds the link to the mod page in on the config screen.  
```ini
[updates]
modworkshop=49779  ; The value is this mod's ModWorkshop ID. It is included in the URL of the mod page, e.g. 49779 for modworkshop.net/mod/49779
```