Learn how to make a simple mod overriding some existing configs and adding some new ones. Make sure to check the "Mod projects" tutorial first.

> This tutorial is available directly in the SDK under `PB Mod SDK/Getting Started/Tutorials/Config overrides`. The SDK version can include interactive elements such as buttons automatically selecting project assets. Make sure you are in the right scene (game_main_sdk or game_extended_sdk). You should see DataModel and ModManager in the Hierarchy window. If you're unsure how to find the right scene, use the scene buttons in the Getting Started window.

## Mod project
![t2_01_start.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t2_01_start.png)

As in the last tutorial, we'll start by using the mod project manager. Let's assume we're starting where we left off in the last tutorial: you already have a mod project with a chosen ID. 

Let's try to make a mod that turns some existing liveries red and adds a new livery option on top of that. After filling in the metadata, your project editor should look like the image above.

## Unlocking configs
![t2_02_config_setup.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t2_02_config_setup.png)

Most mods involve modifying game data. Anything from balance tweaks and color changes to entire scenarios and combat abilities is defined in files we call configs.


The SDK you download includes the configs from the game and dedicated tools for every single database. To unlock config editing, we first need to create a copy of game data in the mod project folder. To do this, click the "Setup config editing" button.

## Entering config editing
![t2_03_config_enable.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t2_03_config_enable.png)

After a few moments, the operation will complete and config editing would be unlocked for this project going forward.


Click the newly available "Enter config editing" button to tell the SDK to start reading files from your mod.

## Ready to edit
![t2_04_config_ready.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t2_04_config_ready.png)

You'll see the mod name turn green. With this, you've unlocked all database tools: any config can now be freely modified. Let's try opening one of these databases and changing something.

## Opening a database
![t2_05_hierarchy.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t2_05_hierarchy.png)

Every database in the game is available through the same scene hierarchy as the mod project manager, under the DataModel object.

Since we planned to make a modification to mech liveries, let's select DataModel/Collections/Equipment/Liveries. 

## Collection databases
![t2_06_db_open.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t2_06_db_open.png)

Like every other database under Collections, the Livery database contains multiple configs: every YAML file in the associated folder.

Many databases can contain hundreds of entries, so we strongly recommend enabling the "filter" option and entering a query to display a subset of configs that you're after. 

Let's choose one of the livery groups and enter part of their name. The rest of this tutorial will assume you enabled the filter and entered "sunset" as your query. This should leave us with 4 displayed configs.

## Opening a config
![t2_07_db_entry.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t2_07_db_entry.png)

Unfolding one of the results will show you the config editor. Let's try making use of it and turn all the colors in this livery red.

## Modifying the config
![t2_08_db_modified.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t2_08_db_modified.png)

Editing data through the editors can be much faster than directly editing YAML files. Instead of typing channel values, here we could click a color field, switch the color picker to HSV mode and drag the hue all the way to the left.

Other editors offer more advanced functionality such as dropdowns, data validation, multi-type fields with custom editors for each possible payload, curve editors and more.

## Saving your changes
![t2_09_db_save.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t2_09_db_save.png)

Once you're happy with your changes, scroll to the top of the database inspector and click Save Data. Well done! Your project now contains the first modification. 

## Adding a new entry
![t2_10_db_duplicate.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t2_10_db_duplicate.png)

Let's learn one more thing before we try to export this mod: adding a new config instead of modifying an existing one.


We strongly recommend doing this by duplicating an existing config. While liveries are fairly straightforward, many configs in the game are highly complex and might require a precise setup to work. It's usually more effective to duplicate and modify rather than enter everything from scratch.


Try this by clicking "Duplicate" next to one of the filtered entries, like on the image above.

## Renaming
![t2_11_db_rename.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t2_11_db_rename.png)

The duplicated entry will have an autogenerated file name you will probably want to change. This brings us to another option: renaming configs. 

Type a new name in the editable field under the name, and you should see the "Rename" button appear to the right. Click it to complete the renaming. 

## Finalizing
![t2_12_db_new_final.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t2_12_db_new_final.png)

With the renaming done, you'll see the header of the config reflect the new name, confirming the change. Configure the new livery as you see fit and hit "Save data" on top of the inspector once you're done. This should do for our first config mod: time to export it!

## Export
![t2_13_export.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t2_13_export.png)

Time to return to the mod project manager. Use the PB Mod SDK menu on top of the screen or select it in the Hierarchy. 

Make sure you have "Includes config overrides" in the metadata: this will tell the game to look for config changes, and will tell the export process to scan for config changes and will tell the game to load them. If you make any changes to the mod project, hit "Save".

Time to press "Export to user"! This might take a little longer than your first more, but once the process is done, you should see Windows Explorer open the exported folder.

## Exported files
![t2_14_files.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t2_14_files.png)

You can confirm whether the changes you expect were detected and included into the mod by browsing through the files. For example, or livery changes would be in Mods/ModName/ConfigOverrides/DataDecomposed/Equipment/Liveries, like on the screenshot above.

## Testing in game
![t2_16_ingame_livery.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t2_16_ingame_livery.png)

Time to launch the game and see if your mod works! We already know how to check the metadata in the Mods tab of the main menu, so let's jump straight into mech customization and see if we can see our red liveries. Looks like they were loaded!

Congratulations, you've created your first playable mod! Try packaging it into an archive using the "Export to archive" option to the right of "Export to user" and share it with other players!