![](https://github.com/AustereTony-MCMods/Plant-Biomes/blob/info/images/logo.png)
-----
This mod allows to create biomes blacklists and whitelists for every plant. This mod only applies biome check and will not affect anything else. Create your server or single player world flora rules with simple chat configuration commands. _This is for both server and client._

_Supported MC versions: 1.12.2._

Navigation
-----
[**Overall Settings**](https://github.com/AustereTony-MCMods/Plant-Biomes/wiki/Overall-Settings)

[**Special Plants**](https://github.com/AustereTony-MCMods/Plant-Biomes/wiki/Special-Plants)

[**Disabling Transformers**](https://github.com/AustereTony-MCMods/Plant-Biomes/wiki/Disabling-Transformers)

Features
-----
* Create biomes blacklists for any plant subtype. Plants will not grow in these biomes.
* Create biomes whitelists for any plant subtype. Plants will only grow in these biomes.
* Disable growth globally for all biomes.
* Bind items to settings. Item tooltip will display biomes settings. Probably useful method to inform players about valid biomes to grow plants.

Settings can be applied for:

* saplings
* crops
* nether wart
* mushrooms (affects spreading and growth with bonemeal)
* reed
* cactus
* cocoa beans
* vines (affects spreading)
* grass block (affects spreading)
* mycelium (affects spreading)
* flowers and tall grass (affects spawn with bonemeal)

Also mod supports many modded plants.

Technical information
-----
This mod based on coremod and will apply bytecode transformations (using ASM lib) to some vanilla classes and
supported mods classes. It will not cause any damage to worlds and world data or change behavior not provided by
mod features. If for some reason you need to disable transformers, you can find guide [here](https://github.com/AustereTony-MCMods/Plant-Biomes/wiki/Disabling-Transformers).

All logic running only at server side. All settings saved and used on server side. Configuration and 
settings files will be created on first world load in game configs directory only for server or if 
singleplayer world was loaded. Mod data saved in standalone files in configs directory.

Update messages will appear only on entering singleplayer world or server if player is operator.

Mod also supports configuration and settings loading from mod jar file. Look for guide at overall settings page. 