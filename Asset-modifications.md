Learn how to use the Asset Bundles feature to include custom 3D models into your mods.

> This tutorial is available directly in the SDK under `PB Mod SDK/Getting Started/Tutorials/Custom models`. The SDK version can include interactive elements such as buttons automatically selecting project assets. Make sure you are in the right scene (game_main_sdk or game_extended_sdk). You should see DataModel and ModManager in the Hierarchy window. If you're unsure how to find the right scene, use the scene buttons in the Getting Started window.

# Asset Bundles

Phantom Brigade utilizes the Asset Bundle system provided by Unity to allow mods to sideload arbitrary content (such as prefabs, 3D models, textures and materials). You can check the official Unity documentation on the system here: [Introduction to AssetBundles](https://docs.unity3d.com/6000.3/Documentation/Manual/AssetBundlesIntro.html)

You can use the Mod SDK to prepare Unity content for your mod, and reference it in your mod config. If everything is set up correctly, this will allow the mod manager to generate AssetBundle files when exporting your mod. Let's go over setting up a simple AssetBundle mod.

## Choosing an asset
We recommend using a simple Prefab as your first test asset. It could contain a simple cube or a random 3D model you have access to. You can try creating custom mech armor or landscapes later on, but it's good to confirm that all the fundamentals work as expected before moving to more complex assets with more potential issues. If you're unsure how to create a Prefab in the SDK project, check out the [Creating Prefabs](https://docs.unity3d.com/2020.3/Documentation/Manual/CreatingPrefabs.html) article in the Unity docs.

The important first step is to ensure that anything you are planning to include in a mod is located under the Assets folder in the SDK project, visible to Unity. We strongly recommend using the `Assets/User/` folder: it is ignored by Git and files placed in it will not be flagged as a modification by version control. Here's an example of a Prefab in a correct location in the project:

![t9_01_asset_location.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t9_01_asset_location.png)

## Mod config
To start using your custom assets, first add the Asset Bundle block to your mod project. Click the "assetBundles" option in the bottom right component dropdown.

![t5_01_adding.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t5_01_adding.png)

## Adding a bundle
After adding the new section, you'll see a list. Let's add a new bundle entry to it.

![t5_02_list.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t5_02_list.png)

## Naming a bundle
Each bundle is an archive with one or more assets that the game can access by name. In the new entry you have added, enter the bundle name. Try to pick one that will not cause collisions with bundles in other mods (for example, include a prefix unique to your mod). It's worth keeping the name of the bundle short (to make debugging commands and config references easier to type).

![t5_03_name.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t5_03_name.png)

## Linking a file
Once you're certain which assets you'd like to include in your mod, you can start linking them in the bundle definition in the mod config. Click the `+` button on the `Files` list to create new entries, then click the folder icon to open the file picker dialog. As mentioned before, make sure that the asset is located within the SDK project, ideally under the `Assets/User/` folder.

![t5_05_file.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t5_05_file.png)

Important note: if your asset consists of multiple files that are dependencies, you might not need to link these files separately. For example, if you have a prefab with a mech armor, and that prefab contains several MeshRenderer components, and these components reference meshes and materials, and these materials reference textures and shaders, etc... you do not need to individually link all of these files in the mod config. Simply link the top level prefab. The AssetBundle compilation process scans the entire project for dependencies and pulls in everything related to the selected file, no matter how long the dependency chain is.

## Exporting your mod

There is nothing special you need to do to export the AssetBundles you declared in the mod config. The export might take a few minutes, but it will automatically scan the files you linked and will export the assets into your mod. We recommend testing with the `Export to user` option first, since that option will let you see the exported file structure and will let you test the result in the game without waiting for the Workshop to refresh. If there are no issues, you should see the AssetBundles folder in your exported mod folder:

![t9_02_assetbundle_export_top.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t9_02_assetbundle_export_top.png)

To be certain everything is in place, verify the contents of that folder. If the export succeeded, there will always be files matching the names you have selected:

![t9_03_assetbundle_export_in.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t9_03_assetbundle_export_in.png)

## Testing prefab assets

If the files are in place, it's time to test the prefab asset in the game. First, make sure you're in developer mode. Check the [[Testing mods|Testing-mods]] article if you aren't sure how to enable it. Next, confirm there are no errors displayed by the mod system on startup. Then, you can proceed to the next step: validating whether your asset is loading correctly.

Navigate to the mech customization screen, open the console and enter the command `mods.asset-preview-prefab MyModName MyBundleName MyAssetName`. The arguments are (in order) your mod ID, the name you gave to the bundle and the name of the prefab. If all is right, you should see the asset floating in front of the player mech, like on the screenshot below:

![t5_06_ingame.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t5_06_ingame.png)

## Assets with library mods

The assets in AssetBundles can be used for a wide variety of content, but they need to be used - on their own, they are inert. A code mod can grab any asset using the `public UnityEngine.Object GetAsset (string assetBundleName, string assetName)` method in `ModLoadedData` class. You can retrieve an instance of that class for your mod by accessing `ModManager.loadedModsLookup` with your mod ID. 

A retrieved `UnityEngine.Object` can then be used for any purpose. For example, if it is a prefab, it could be cast to `GameObject`, instantiated via `GameObject.Instantiate` and parented to `HQHelperRoot.ins` to add a new decoration to the mobile base scene. Quick example:

```
var myModData = ModManager.loadedModsLookup.TryGetValue (myModID, out var v) ? v : null;
if (myModData != null)
{
    var myAsset = myModData.GetAsset ("myBundleName", "myAssetName");
    if (myAsset != null && myAsset is GameObject)
    {
        var myPrefab = myAsset as GameObject;
        var holder = HQHelperRoot.ins.transform;
        var myInstance = GameObject.Instantiate (myPrefab, holder);
        myInstance.transform.localPosition = ...
        ...
    }
}
```

## Automatic registration

The game scans every loaded asset bundle to find if any assets within match a few content types, and automatically registers suitable finds for easy use. These assets are:

- Prefabs with root `ItemVisual` component: unit part visuals (mech armor, weapon parts). Automatically registered in the visual system under `AssetBundleName/PrefabName` key. These keys can be used in `attachments` collections in the Subsystem database.
- Prefabs with `OverworldLandscapeRoot` component: overworld landscapes. Automatically registered in the landscape system under the key filled in the `key` field on the component. These keys can be used in the `landscapeKey` field in the ProvinceLandscapes database.

![t5_07_attachment.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t5_07_attachment.png)

## Further reading

- [[Creating landscape assets|Creating-landscape-assets]]
- [[Creating item assets|Creating-item-assets]]

> This article is a work in progress. Ignore content below this line for now.

***

> Old content, ignore for the time being.

## Creating custom models
![t5_00_guide.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t5_00_guide.png)

You can learn how to create 3D models of mech items in the attached wiki article. Creating suitable assets is a complex process, but we hope that this detailed reference guide will help you along the way!

The rest of this tutorial will cover how to use a completed ItemVisual prefab you get from following that guide. You'll link it to a mod and export it into the game.

## Asset check: Location
Before proceeding, let's check our assets to make sure we have everything in place for the next steps.

First, make sure you create a folder for your assets in Assets/User. Placing your files there will allow Unity to import them without interference from version control (this folder is ignored by Git).

## Asset check: Model
Make sure your model is present in the User folder and visible in the Project view. We recommend exporting your model into the FBX format, but Unity supports a number of other formats - just make sure your file includes all the necessary data (custom vertex normals, UV1, UV2, vertex colors). Refer to the link below for more information on importing models.

## Asset check: Prefab
Your model will automatically turned into a so-called prefab by Unity, allowing it to be used in the scene. However, that autogenerated prefab object doesn't have enough information to allow your model to be used by the game. It will not have correct components, hierarchy or materials out of the box.

Make sure you create a custom prefab per model. You can create a prefab by dragging your FBX from the Project panel into the Scene, then dragging the created instance from the Hierarchy panel back into the project. From there, you can edit your prefab by double-clicking it in project view. Refer to the link below for more information on creating prefabs and Unity objects in general.

## Asset check: Root component
Make sure your prefab contains the ItemVisual component attached to the root object. Refer to the manuals about armor and weapons linked above to learn how to configure this component: most importantly, ensure that the Renderers list is filled out and references every mesh in the hierarchy.

## Asset check: Child objects
Make sure the prefab has a simple hierarchy with as few child objects as possible. Child objects should only be necessary to host MeshRenderer&MeshFilter components (visible pieces) registered in the Renderer list of ItemVisual root component, or as empty transforms referenced for effects (barrel firing points etc.). Avoid deeply nested hierarchies or hundreds of child objects.

## Asset check: Materials
Make sure the materials used on objects are located in the same folder as the model and the prefab. Verify the materials are using the correct shader "Hardsurface/Parts/Base (mech)". Follow the armor and weapon tutorials linked on top and verify your materials are configured as recommended.

## Asset check: Textures
Make sure the import settings on all textures are configured as recommended in the wiki articles. In paricular, make sure that "sRGB (Color Texture" setting is disabled. With this checked, you're ready to proceed to export!

## Asset check: Mesh import settings
![t5_08_import.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t5_08_import.png)

Make sure all .fbx objects in the Project view have "Read/Write Enabled" flag checked in the import settings. This is very important for allowing these meshes to be accessed by the game.

## Mod config
![t5_01_adding.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t5_01_adding.png)

To start using your custom assets, first add the Asset Bundle block to your mod project. Click the "assetBundles" option in the bottom right component dropdown.

## Adding a bundle
![t5_02_list.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t5_02_list.png)

After adding the new section, you'll see a list. Let's add a new bundle entry to it.

## Naming a bundle
![t5_03_name.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t5_03_name.png)

In short, a bundle is an archive with some assets that the game can access by name. In the new entry you have added, enter a name. Try to pick one that will not cause collisions with existing asset names and will be convenient to use.

## Choosing an asset
![t5_04_prefab.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t5_04_prefab.png)

After completing the item modeling tutorial, you should have one or more prefabs with a top level ItemVisual component. Make sure these prefabs and all of their dependencies (models, materials, textures) are in the same folder and in the SDK project.

Side note: we recommend storing your models under Assets/User/YourModName. The User folder is ignored by Git and won't be accidentally detected as an SDK modification by version control.

## Linking a file
![t5_05_file.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t5_05_file.png)

Add an entry to the file list of your bundle and select one or more ItemVisual prefabs. You're all done! The next export of your build will include custom 3D assets.

## Finalized config
![t5_09_links_finalized.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t5_09_links_finalized.png)

Your asset bundle config should look like this now: linking to one or more .prefab files.

## Testing in the game
![t5_06_ingame.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t5_06_ingame.png)

As always, keep an eye on the warnings when loading your mods: they will tell you if anything went wrong. If there are no issues, proceed to next step: validate whether your asset has been loaded.

To do that, navigate to the mech customization screen and enter the test console command "<b>mods.asset-preview-prefab MyModName MyBundleName MyAssetName</b>". You should see the asset floating in front of the player mech, like on the screenshot above.

## Using the visual
![t5_07_attachment.png](https://github.com/BraceYourselfGames/PB_ModSDK/blob/main/ModWindowImages/t5_07_attachment.png)

With general purpose loading confirmed, you can try using your asset alongside other visuals, in subsystem configs. Modify the "attachments" fields in Subsystem database, entering names of your custom visuals as keys (check out Config Override tutorial). If your custom prefabs are valid item visuals, they'll be registered as "MyBundleName.MyAssetName". You should even be able to use ingame editing commands to add them and experiment with their placement, such as `cr.edit-vis-key`. Check the link below for a list of `cr.edit` console commands facilitating ingame visual editing.

Side note: While only prefabs with ItemVisuals components qualify to be registered as subsystem visuals, AssetBundles can contain any objects at all. With a code mod handling asset use, you might be able to exploit the asset bundle system to add custom visual effects, scene elements or something else entirely.

## Side note
By the way, your assets don't have to be Prefabs with the ItemVisual component if you are not planning to use them as item visuals. The asset sideloading system supports almost any kind of Unity asset, from raw models to textures to animations. The game just goes through the loaded assets and tries to find if anything can be automatically registered as an item visual, but if you're after something else, that's also perfectly valid.

For example, you can include a model of a crate without the ItemVisual component into your asset bundle and use a code mod to decorate the player base with crates using that asset and a code mod. There are lots of potential use cases for asset bundles beyond item visuals!