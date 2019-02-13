Mod Configuration
-----
After first world load will be created configuration files "config.json" and "plants_settings.json" at "game/config/plantbiomes/" folder.
File "plants_settings.json" will be empty until any settings applied.

Mod base behavior is configured via "config.json". Available settings:
* "external_config" - mod has internal configuration file within its jar at "assets/plantbiomes/", so you can use it instead external one. Set this value to "false" within external config and external one will be ignored. Also you will need transfer all settings from external "plants_settings.json" to empty internal one.
* "custom_update_checker" - if "true", advanced custom update checker is enabled. It will show detailed available version (version, type (alpha, beta, etc.) and revision.
* "transformers_file" - if "true" "transformers.json" file will be generated and used to manage class transformers. Used to disable transformations in case of incompatibility.
* "settings_tooltips" - if "true" bound items tooltips will show plant settings. Set it to "false" if you are not use this feature - it will prevent useless settings sync with every client.
* "enable_autosave" - if "true" any changes with "/pb" command will be saved automaticaly.
* "settings_overlay" - if "true" settings overlay will be available. Activate it with "/pb enable-overlay" and deactivate with "/pb disable-overlay".
* "tiles_overlay" - if "true" settings overlay will also highlight plants which handled via tile entities (agricraft and ic2 crops, forestry saplings, etc.). It is a bit expensive to gather all data from tiles, so it may affect performance if there are many such plants.
* "smoke_over_time" - if "true" smoke particles will spawn sometimes over plants in disabled biomes
* "smoke_on_bonemeal" - if "true" smoke particles will spawn when you use bonemeal on plants in disabled biomes.

Plants Configuration
-----
To configure plants you need start game and go to singleplayer/server. All configuration performs with chat commands.
Type "/pb help" to see available commands with a little description. First of all you need enable configuration mode with "/pb enable-conf". Any changes can be applied only in configuration mode.
To disable it type "/pb disable-conf".

There are useful overlay for settings. Customized plants will be highlighted with appropriate color. Enable overlay with "/pb enable-overlay", disable it with "/pbdisable-overlay".

Configuration process is very simple. You place plant in some biome and then interact with it to get neccessary information. After you just type some commands and settings will be applied to that plant.

To apply any settings to some plant you need to "select" it by right mouse click while in configuration mode. Most of the settings work with latest "selected" plant. Also mind that alongside plant selection this will also "select" biome. Such mechanic allows you to configure plant with any subtype (stage, condition, etc.). Every time you interact with palnts you will recieve chat messages with all important data. Latest selected plant can be dispalyed with "/pb latest" command. Also biome name color will change if some settings affects it.

Biomes blacklist management
-----
If you want to disable growth in specified biomes, you can create biomes blacklist for plant. It can contain as much biomes as you want and of course supports any biome, vinilla or modded.

**How to add biome to blacklist:**
1. Enable configuration mode with "/pb enable-conf".
2. Select plant and biome. As i wrote above you need place your plant in unwanted biome and perform right clock on this plant. You will recieve message with plant data and biome name. Insure is valid plant condition and biome.
3. Type "/pb deny". Biome will be added to blacklist (you will recieve message). Now if you interact with plant again, chat log message will show red colored biome name instead green.
4. Type "/pb save". If autosave in base config enabled, you can pass this step.
5. Use "/pb disable-conf" to disable configuration mode and stop chat log.

**How to remove biome from blacklist:**
1. Enable configuration mode with "/pb enable-conf".
2. Place plant in blacklisted biome and "select" it.
3. Type "/pb allow". Biome will be removed from blacklist. Now if you interact with plant again, chat log message will       show green colored biome name.
4. Type "/pb save". If autosave in base config enabled, you can pass this step.
5. Use "/pb disable-conf" to disable configuration mode.

Fast blacklist reset available with "/pb clear-denied".

Global disabling management
-----
Plant growth will be disabled in any biome.

**How to disable growth:**
1. Enable configuration mode with "/pb enable-conf".
2. Select plant. 
3. Type "/pb deny-global". Now if you interact with plant again, chat log message will show red colored biome name for any biome.
4. Type "/pb save". If autosave in base config enabled, you can pass this step.
5. Use "/pb disable-conf" to disable configuration mode and stop chat log.

**How to enable growth:**
1. Enable configuration mode with "/pb enable-conf".
2. Select plant. 
3. Type "/pb allow-global". Now if you interact with plant again, chat log message will show green colored biome name (if it not overrided with any other settings).
4. Type "/pb save". If autosave in base config enabled, you can pass this step.
5. Use "/pb disable-conf" to disable configuration mode and stop chat log.

Biomes whitelist management
-----
If you want to allow growth only in specified biomes, you can create biomes whitelist for plant. It can contain as much biomes as you want and of course supports any biome, vinilla or modded.

**How to add biome to whitelist:**
1. Enable configuration mode with "/pb enable-conf".
2. Select plant and biome.
3. Type "/pb add-valid". Biome will be added to whitelist. Now if you interact with plant again, chat log message will show dark green colored biome name (any other not whitelisted biomes will have dark red colored names).
4. Type "/pb save". If autosave in base config enabled, you can pass this step.
5. Use "/pb disable-conf" to disable configuration mode and stop chat log.

**How to remove biome from whitelist:**
1. Enable configuration mode with "/pb enable-conf".
2. Place plant in whitelisted biome and "select" it.
3. Type "/pb rem-valid". Biome will be removed from whitelist.
4. Type "/pb save". If autosave in base config enabled, you can pass this step.
5. Use "/pb disable-conf" to disable configuration mode.

Fast whitelist reset available with "/pb clear-valid".

Make settings affect all plant subtypes (stages)
-----
For some plants it may be usefull to apply settings for each subtype (crops, vines, etc.) without customizing each of them. This can be achived by setting the main subtype for plant, all other plant subtypes will use main subtype settings.

**How to set main subtype:**
1. Enable configuration mode with "/pb enable-conf".
2. Select proper plant subtype.
3. Type "/pb set-main". Settings of this subtype will affect any other subtype.
4. Type "/pb save". If autosave in base config enabled, you can pass this step.
5. Use "/pb disable-conf" to disable configuration mode and stop chat log.

**How to reset main subtype:**
1. Enable configuration mode with "/pb enable-conf".
2. Select any plant subtype.
3. Type "/pb reset-main". Main subtype will be reset, other subtypes will use their own settings.
4. Type "/pb save". If autosave in base config enabled, you can pass this step.
5. Use "/pb disable-conf" to disable configuration mode.

_Important! If main subtype set, any setting for any other plant subtype will be applied only to main subtype._

Bind Item
-----

You can bind any item to plant settings and this item tooltip will show plant settings (valid biomes, disabled biomes and other info).

**How to bind item:**
1. Enable configuration mode with "/pb enable-conf".
2. Select plant subtype.
3. Take item in main hand.
4. Type "/pb bind-item". Item tooltip should display this plant settings now.
5. Type "/pb save". If autosave in base config enabled, you can pass this step.
6. Use "/pb disable-conf" to disable configuration mode and stop chat log.

**How to unbind item:**
1. Enable configuration mode with "/pb enable-conf".
2. Select plant subtype.
3. Type "/pb unbind-item". 
4. Type "/pb save". If autosave in base config enabled, you can pass this step.
5. Use "/pb disable-conf" to disable configuration mode.

Check settings
-----
All current settings can be dispalayed with "/pb settings". 

First line will tell you is that settings will affect plants or not. You can check it with "/pb status". You can disable settings with "/pb disable" and enable it with "/pb enable". Settings status saved other game sessions. May be it will be helpfull for debug.

After you will see plant registry name and metadata (subtype) and sometimes its localized name. Usually subtypes hasn't localized names and it will be dispalyed as "Undefined". 

Under located list of biomes registry names. Color will tell what it is: red - blacklist, dark green - whitelist. If plant growth disabled globally you will see "disabled global".

If some plant has selected main subtype, you will see notification and settings only for main subtype.

To remove setting for some plant you need to "select" it and type "/pb clear-latest". To remove all settings use "/pb clear-all".

Other Functions
-----
You can allow plant over time growth with "/pb allow-got" and disable it with "/pb deny-got". Plant will grow over time, but still will not grow with bonemeal.

You can allow plant growth with bonemeal with "/pb allow-gwb" and disable it with "/pb deny-gwb". Plant will grow with bonemeal, but will not grow on its own.

You can create settings backup with "/pb backup". New "plants_settings.json" with datastamp will  be created in mod config folder.