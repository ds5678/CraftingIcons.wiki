In order to illustrate how this asset bundle might be used, I've made a small example project. 

This project makes use of [AssetLoader](https://github.com/ds5678/AssetLoader) to load the asset bundle. It will need to be placed in your mods folder.

In your mods folder, create a folder called "External Assets" which will hold all your asset bundles. Inside place [craftingicons](https://github.com/ds5678/CraftingIcons/releases).

Start a new mod project in Visual Studio.

In the Implementation file paste:
```
using MelonLoader;
using AssetLoader;
using UnityEngine;

namespace ExampleMod 
{

    public class Implementation : MelonMod
    {
        public const string PATH = @"ExternalAssets\craftingicons"; //Location and name of the asset bundle within the Mods Folder
        public override void OnApplicationStart()
        {
            Debug.Log($"[{Info.Name}] Version {Info.Version} loaded!");
            ModAssetBundleManager.RegisterAssetBundle(PATH); 
            // Need to register the asset bundle before it can be used
            // If the asset bundle cannot be found, it will throw an exception with the full path of the location it searched at.
        }
    }
}
```

In the Patches file paste:
```
using Harmony;
using UnhollowerBaseLib;
using UnityEngine;
using AssetLoader;

namespace ExampleMod
{
    internal static class Patches
    {
        //string constants to make code cleaner and more reusable
        private const string HOMEMADE_SOUP_NAME = "GEAR_HomeMadeSoup";
        private const string HOMEMADE_SOUP_CRAFTING_ICON_NAME = "ico_CraftItem__GenericTea";

        //
        // Patch to add the Homemade Soup blueprint goes here.
        // I ommitted it for clarity.
        // If you wish to try this code out without adding a Homemade Soup blueprint,
        // you can simply change HOMEMADE_SOUP_NAME to one of the craftable gear names.
        // For example, the hook is "GEAR_Hook"
        // This would change the hook's icon in the crafting menu. 
        //
    
        //This is a patch to attach the icon to the blueprint
        //We are patching the "Setup" method of BlueprintDisplayItem. 
        //This runs almost every time you scroll in the crafting menu.
        [HarmonyPatch(typeof(BlueprintDisplayItem), "Setup")] 
        private static class AddRecipeIcon
        {
            internal static void Postfix(BlueprintDisplayItem __instance, BlueprintItem bpi) //Postfixes run after the method does
            {
                if (bpi?.m_CraftedResult?.name == HOMEMADE_SOUP_NAME) //we only want to change the Blueprint
                {
                    Texture2D HomemadeSoupTexture = Utils.GetCachedTexture(HOMEMADE_SOUP_CRAFTING_ICON_NAME); //get icon from the cache if possible
                    if (HomemadeSoupTexture) //if it's already in the game files, attach it to the blueprint
                    {
                        __instance.m_Icon.mTexture = HomemadeSoupTexture;
                    }
                    else //if it's not in the cache, we need to load it from the asset bundle
                    {
                        AssetBundle a = ModAssetBundleManager.GetAssetBundle(Implementation.PATH); //Load the registered asset bundle
                        if (a && a.Contains(HOMEMADE_SOUP_CRAFTING_ICON_NAME) ) //If the bundle was loaded correctly and contains the icon
                        {
                            HomemadeSoupTexture = a.LoadAsset(HOMEMADE_SOUP_CRAFTING_ICON_NAME).Cast<Texture2D>(); //Get the icon and assign to the texture variable
                            Utils.CacheTexture(HOMEMADE_SOUP_CRAFTING_ICON_NAME, HomemadeSoupTexture); //Cache the icon texture
                            __instance.m_Icon.mTexture = HomemadeSoupTexture; //attach it to the blueprint
                        }
                    }
                }
            }
        }
    }
}
```

In the Assembly Info file, 

paste at the beginning of the file:

`using MelonLoader;`

paste at the end of the file:
```
[assembly: MelonInfo(typeof(ExampleMod.Implementation), "ExampleMod", "1.0", "yourname")]
[assembly: MelonGame("Hinterland", "TheLongDark")]
```