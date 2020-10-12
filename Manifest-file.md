`manifest.txt` is the only and most necessary file for mod-sdk to list a mod. It holds all the data necessary to display and retrieve information about a mod.<br />

An example of manifest.txt contents:<br />
`[MOD]`<br />
`Name = BIOHAZARD 2: SPEEDRUNNER EDITION`<br />
`Title = BIOHAZARD(R) 2 PC`<br />
`Module = test.dll`<br />
`OldTimer = 0`<br />
`Japanese = 1`<br />
`Quickturn = 0`<br />
`Tactreload = 0`<br />
`SavePath = mod\save`<br />
## Name
Name of the mod in the Mod Selector dialog.<br />
## Title
What appears on the title bar of the game window. Leave empty for default game title.<br />
## Module
Name of the DLL containing any extra code. Leave empty if there is no custom code.<br />
## OldTimer
Optional, overrides INI option for legacy timer. 0 disables it, 1 forces it, empty or absent for default config behavior.<br />
## Japanese
Optional, overrides INI option and can force the game to work in Japanese or English. Set to 0 to force English, 1 for Japanese, -1 or empty to use DLL setings.<br />
## Quickturn
Optional, overrides INI option for quick turn. 0 disables it, 1 forces it, -1 or empty for default config behavior.<br />
## Tactreload
Optional, overrides INI option for tactical reload. 0 disables it, 1 forces it, -1 or empty for default config behavior.<br />
## SavePath
Optional, overrides path used to store save files. Enable this and point it to a valid folder in order to have your mod use separate save data from the main game.<br />