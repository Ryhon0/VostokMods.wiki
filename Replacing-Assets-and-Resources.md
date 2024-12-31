Assets can be replaced by placing a file at the same path relative to `res://` and your mod's folder, e.g. to replace `res://foo/bar.png`, you need a folder named `foo` in your mod's folder with a file named `bar.png` inside it.  
However, this won't work for most files as they have a `.remap` file and need to be in a format digestible by the engine. Godot checks for it first when trying to access a file, but it can be overriden by your mod. There's 2 ways of achieving this:  
## Exporting
* Place the contents of your mod in the root of the decompiled game project
* Open the project in Godot
* Create a new export template (preferably for Linux, regardless of your current OS, as it's the simplest one)
* Select the "Export selected resources" export mode in the Resources tab
* Check the boxes of the files you want to export
* Press the "Export PCK/ZIP..." button
* Chose a path for the exported zip and make sure it ends with `.zip`, not `.pck`
* Make sure the "Export With Debug" box is not checked and press "Save"  

This will export with a lot of redundant files, like all the autoloads and splash screen, you're going to have to clean it up yourself.  
Extract the zip file and move the contents of the zip to your mod's directory.   
## Manually
This is not recommended and should only be used for simple files like resources.
* Create a new file with the same path as the file you want to replace, but add `.remap` to the end of it's name, e.g. `res://foo/bar.tres` -> `foo/bar.tres.remap`
* Edit it in a text editor
```
[remap]
path="res://foo/new-bar.tres"
```