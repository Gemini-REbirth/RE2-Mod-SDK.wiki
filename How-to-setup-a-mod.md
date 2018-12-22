## Developer mode
Create a mod folder by calling it something like `mod_xxx`, where `xxx` is your custom identifier. Populate this folder with a [manifest](https://github.com/Gemini-Loboto3/RE2-Mod-SDK/wiki/Manifest) to make the game the mod. Now you can start adding files to the mod as if you're editing the main game.

## Release mode
Take contents of your `mod_xxx` folder (not the folder itself, just what's inside it) and compress everything to a 7z archive of the same name. When doing this make sure you're using `s=off` in the parameters, so that it turns off solid archives (they tend to load very slowly by design).
![](https://i.imgur.com/aI7fVgf.png)