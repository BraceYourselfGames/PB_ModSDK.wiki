> This article is a work in progress. Please check back later!

Phantom Brigade is a sprawling project with a myriad of different systems and databases. It can be hard to know where to start. In this article, we'll try to provide a brief overview of the steps needed to create some commonly requested mods. This is not as comprehensive as a fully fledged tutorial, but we hope it could serve as a useful starting point.

# Database reference

All databases are available through the `DataModel` prefab and are split into Collections and Global databases. Collection databases have multiple files (e.g. individual items, pilot traits, dialogs and so on) while global databases only manage one file (like global physics settings). The databases a further split by domain like combat, overworld, etc.

The databases marked with the *️⃣ icon are very frequently used, tie into important parts of the game or are otherwise a great fit for modding. In contrast, we recommend ignoring databases marked with 🟨 or 🟥 icons. They can be useful as a reference in some special cases, but generally, they are better left alone:
- 🟨 - Modification not recommended
- 🟥 - Modification not supported

## Collections / Overworld

...

## Collections / Economy

...

## Collections / Equipment

...

## Collections / Units

...

## Collections / Pilots

...

## Collections / Combat

...

## Collections / Other

...

## Global

<img width="410" height="342" alt="image" src="https://github.com/user-attachments/assets/19fd9f55-07b7-422f-87e7-b78c1e234970" />

🟨 **CombatBiomes**<br>
Combat landscape texture references. Already links to every available texture, modding not recommended.

🟥 **History**<br>
Tracks collection database key changes during development, enables save upgrading.

🟨 **SettingsAI**<br>
A small number of inputs for combat AI.

🟨 **SettingsAnimation**<br>
Every input required for the mech animation system. Most values are highly dependent on animation clips so changes are not recommended.

🟥 **SettingsAnimationAudioEvents**<br>
Audio events called on specific animation events. Existing configuration is the only valid configuration, modification not recommended.

**SettingsArea**<br>
Small set of inputs for the combat navigation grid generator and level destruction physics.

🟨 **SettingsAudio**<br>
Small set of inputs for the combat audio system. In sync with the internal audio system settings, best left unmodified.

**SettingsCamera**<br>
Camera-relative shadow distance per game context, some audio settings related to interpreting camera position, and mech mounted camera presets.

🟥 **SettingsDebug**<br>
Special DB controlling debugging flags (developer mode, logging, etc.) intended to be overridden from the user folder. Should never be modified in a mod. To utilize debug flags, copy the `debug.yaml` file from that DB and place it into `AppData/Local/PhantomBrigade/Settings` and modify it as you see fit, e.g. to enable [developer mode](https://github.com/BraceYourselfGames/PB_ModSDK/wiki/Testing-mods#developer-mode).

🟥 **SettingsEscalation**<br>
Settings for the 1.0 war system. Unused by 2.0 overworld systems, will be removed in the future.

**SettingsMusic**<br>
Inputs for the dynamic combat music system.

*️⃣ **SettingsOverworld**<br>
A myriad of values related to overworld mechanics and economy. Second largest config among the global databases. We strongly recommend using [[config editing|Config-editing-system]] to modify this DB to avoid collisions with other mods.

**SettingsPilots**<br>
Primarily stores inputs for the systems managing 3D pilot visuals. Everything under the Colors tab is an easy fit for a mod (e.g. adding additional hair colors). Modifying floats under the Values tab is not recommended, with exception of camera angle presets. The Shapes tab relates to customization sliders and should not be modified as all data is synced with 3D models. The Assets tab can't be modified at the top level (references to in-project assets), but secondary properties like suit color variants can be reasonably modified.

🟥 **SettingsProvinces**<br>
Settings for the 1.0 province system. Unused by 2.0 overworld systems, will be removed in the future.

🟨 **SettingsRendering**<br>
Settings for the custom instanced rendering pipeline used to render the destructible levels in combat. We strongly recommend avoiding any changes in this config: this is a low-level system that can cause hard crashes and extreme performance degradation if misconfigured.

*️⃣ **SettingsSimulation**<br>
One of the most important configs configs in the game storing a myriad of key values, multipliers and settings. We strongly recommend using [[config editing|Config-editing-system]] to modify this DB to avoid collisions with other mods.

**SettingsUI**<br>
Various UI settings like color presets, multipliers for targeting calculations etc. We recommend limiting modifications to contents of the Colors tab.

🟥 **Tilesets**<br>
Settings for combat level tilesets. Not a true collection data linker, inaccessible to the mod system.

***

# Mod types

...