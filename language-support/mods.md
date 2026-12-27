# Translating mods

## Generic instructions

These instructions apply for most mods, but not all. Ask the developer of the mod if unsure.

1. [Check out the list of mods](../included-mods.md) and click the name of the mod you want to translate
2. On every page, find the Issues or Source link at the top
3. Read the readme, wiki and/or issues to see if there is already a translation platform. If yes, go there.
4. If not, go to Code tab and browse the folders in order: `src` → `main` → `resources` → `assets` → `(mod's name)` → `lang` → `en_us.json`
  * Some mods may support multiple mod loaders and therefore have different file structure. In that case just search for `en_us.json`.
5. Open the file and copy its full text
6. Go back to `lang` folder, click Add file → Create new file
7. You'll fork the project and have a new file window open. Name the file in the format `locale_code.json`, such as `et_ee.json`. [In-game locale codes can be found here](https://minecraft.wiki/w/Language#Languages)
8. Paste the text you copied and start translating the values **on the right**, e.g. in the example below you only replace the _Coolmod Options_ text:
   * `"coolmod.config.title": "Coolmod Options",`
9. Commit the file and create a pull request. If you're lucky, the mod author accepts it
10. If the language has been accepted, wait for the mod author to update their mod on CurseForge
11. Once the mod has been updated on CurseForge, simply wait for the next Fabulously Optimized update to see it :P

## Notable mods to translate

List of mods that contribute the most viewed phrases in the modpack, click to get to their English language file/translation platform. Links with \*️⃣ use a translation platform similar to the modpack itself, and are hence easier to translate and collaborate in.

* [Mod Menu](https://github.com/TerraformersMC/ModMenu/blob/26.3/src/main/resources/assets/modmenu/lang/en_us.json) (and [Mod Menu Helper](mod-menu-helper.md))
* [Sodium](sodium.md) (unofficial) \*️⃣
  * [Better Block Entities](https://github.com/EdeenMC/betterblockentities/blob/main/common/src/main/resources/assets/betterblockentities/lang/en_us.json)
  * [BetterGrassify](https://crowdin.com/project/bettergrassify/) \*️⃣
  * [Continuity](https://github.com/PepperCode1/Continuity/blob/1.20.1/dev/src/main/resources/assets/continuity/lang/en_us.json)
  * [Iris Shaders](https://github.com/IrisShaders/Iris/blob/26.3-new/common/src/main/resources/assets/iris/lang/en_us.json)
  * [LambDynamicLights](https://github.com/LambdAurora/LambDynamicLights/blob/26.4/src/main/resources/assets/lambdynlights/lang/en_us.json)
  * [MoreCulling](https://github.com/FxMorin/MoreCulling/blob/master/common/src/main/resources/assets/moreculling/lang/en_us.json)
  * [Sodium Extra](https://crowdin.com/project/sodium-extra) \*️⃣
  * [Sodium Shadowy Path Blocks](https://github.com/Rynnavinx/sodium-shadowy-path-blocks/blob/8.x.x/common/src/main/resources/assets/sspb/lang/en_us.json)
  * [Reese's Sodium Options](https://github.com/FlashyReese/reeses-sodium-options/blob/26.4/dev/common/src/main/resources/assets/reeses-sodium-options/lang/en_us.json)
* [Controlify](https://github.com/isXander/Controlify/blob/main/src/main/resources/assets/controlify/lang/en_us.json)
* [Fabric API/Installer](https://crowdin.com/project/fabricmc) \*️⃣