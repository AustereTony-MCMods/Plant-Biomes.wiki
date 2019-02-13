Disabling Transformers
-----

Plant biomes contains coremod and it will apply transformers to vanilla and other mods classes to provide plants growth management. If for some reason game crashes with _ClassDefNotFound_ exception for some of transformed classes, you can disable this class transformer to keep things work. Disabling some transformer will prevent according plant support. You can find transformed classes list [here](https://github.com/AustereTony-MCMods/Plant-Biomes/blob/info/transformed_classes.txt).

Usage
-----

To disable some transformer you need open "config.json" and set "transformers_file" flag to "true". When you need start game and load world - new file "transformers.json" will appear in config directory. Now every time you start game PB will check this file and check enabled transformations.

Now, open "transformers.json" and find appropriate class and set "transform" flag to "false". This class will not be transformed.  