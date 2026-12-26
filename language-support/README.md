---
icon: language
---

# Language support

You can translate the mods themselves and modpack-specific content.

## Minecraft

Did you know that _you_ can help translate Minecraft: Java Edition? Just [sign up on Crowdin](https://crowdin.com/project/minecraft) and start translating! If translations have been suggested already, you can vote (+/-) for the best ones.

If you get confused about the interface, [have a look at their documentation](https://support.crowdin.com/online-editor/).

## Mods

This is a _pack of mods_, so if you want to translate the pack, start by translating its mods.

1. [Check out the list of mods](https://github.com/Fabulously-Optimized/fabulously-optimized/blob/main/INCLUDED-MODS.md#smooth) and click the name of the mod you want to translate
2. On every page, find the Issues or Source link at the top
3. Read the readme, wiki and/or issues to see if there is already a translation platform. If yes, go there.
4. If not, go to Code tab and browse the folders in order: `src` → `main` → `resources` → `assets` → `(mod's name)` → `lang` → `en_us.json`
5. Open the file and copy its full text
6. Go back to `lang` folder, click Add file → Create new file
7. You'll fork the project and have a new file window open. Name the file in the format `locale_code.json`, such as `et_ee.json`. [In-game locale codes can be found here](https://minecraft.wiki/w/Language#Languages)
8. Paste the text you copied and start translating the values **on the right**, e.g. in the example below you only replace the _Coolmod Options_ text:
   * `"coolmod.config.title": "Coolmod Options",`
9. Commit the file and create a pull request. If you're lucky, the mod author accepts it
10. If the language has been accepted, wait for the mod author to update their mod on CurseForge
11. Once the mod has been updated on CurseForge, simply wait for the next Fabulously Optimized update to see it :P

### Notable mods to translate

List of mods that contribute the most viewed phrases in the modpack, click to get to their English language file/translation platform. Links with \*️⃣ use a translation platform similar to the modpack itself, and are hence easier to translate and collaborate in.

* [Mod Menu](https://github.com/TerraformersMC/ModMenu/blob/26.3/src/main/resources/assets/modmenu/lang/en_us.json) (and [Mod Menu Helper](mod-menu-helper.md))
* [Sodium](sodium.md) (unofficial translations, bundled in the modpack) \*️⃣
  * [Better Block Entities](https://github.com/EdeenMC/betterblockentities/blob/main/common/src/main/resources/assets/betterblockentities/lang/en_us.json)
  * [BetterGrassify](https://crowdin.com/project/bettergrassify/) \*️⃣
  * [Continuity](https://github.com/PepperCode1/Continuity/blob/1.20.1/dev/src/main/resources/assets/continuity/lang/en_us.json)
  * [Iris Shaders](https://github.com/IrisShaders/Iris/blob/26.1/common/src/main/resources/assets/iris/lang/en_us.json)
  * [LambDynamicLights](https://github.com/LambdAurora/LambDynamicLights/blob/26.2/src/main/resources/assets/lambdynlights/lang/en_us.json)
  * [MoreCulling](https://github.com/FxMorin/MoreCulling/blob/master/common/src/main/resources/assets/moreculling/lang/en_us.json)
  * [Sodium Extra](https://crowdin.com/project/sodium-extra) \*️⃣
  * [Sodium Shadowy Path Blocks](https://github.com/Rynnavinx/sodium-shadowy-path-blocks/blob/7.x.x/common/src/main/resources/assets/sspb/lang/en_us.json)
  * [Reese's Sodium Options](https://github.com/FlashyReese/reeses-sodium-options/blob/26.2/dev/common/src/main/resources/assets/reeses-sodium-options/lang/en_us.json)
* [Controlify](https://github.com/isXander/Controlify/blob/multiversion/dev/src/main/resources/assets/controlify/lang/en_us.json)
* [Fabric API/Installer](https://crowdin.com/project/fabricmc) \*️⃣

## Modpack

Fabulously Optimized [is translated on Crowdin](https://crowdin.com/project/fabulously-optimized), just like Minecraft itself.

Here are the steps:

1. Join [the Fabulously Optimized project](https://crowdin.com/project/fabulously-optimized)
2. Start translating the file you prefer. The files are listed in the order of priority.
   * You can vote for existing suggestions with ➕ and ➖ buttons
   * In the comments you can discuss the specific phrase, ask for more info, report wrong translations etc.
   * File-specific tips and requirements are listed on the component pages linked below.
3. [Join our Discord](https://fabulously-optimized.github.io/discord) for a yellow rank and a possibility to become a proofreader in your language.
   * Yellow rank requirement is translating any file to 100%; it also gives you access to some hidden channels ;)
4. As a proofreader, read over every string, test the contents in-game and approve ✔️ everything that looks correct. **Any file must be 100% approved before it gets pushed to Fabulously Optimized.**
   * For example, if you fully translate two files but fully approve one, then only the fully approved file will be published at the moment.
   * If your language has dialects, like Spanish, then approving the main language file will use it in dialects until dialect-specific translations are approved.
5. Wait for the next release of the modpack to see your translations live!
6. You'll get an email and/or Discord notification when there are new phrases to translate. Then just repeat from step 3!

## Modpack components

Fabulously Optimized also includes several modpack-specific resources that can be translated separately:

<table data-card-size="large" data-view="cards"><thead><tr><th align="center"></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td align="center"><strong>Mod Menu Helper</strong><br>Descriptions and options</td><td><a href="mod-menu-helper.md">mod-menu-helper.md</a></td></tr><tr><td align="center"><strong>Chat Reporting Helper</strong><br>Chat reporting phrases</td><td><a href="chat-reporting-helper.md">chat-reporting-helper.md</a></td></tr><tr><td align="center"><strong>Crash Assistant</strong><br>Post-crash support text</td><td><a href="crash-assistant.md">crash-assistant.md</a></td></tr><tr><td align="center"><strong>Website</strong><br>Localized content and previews</td><td><a href="website.md">website.md</a></td></tr><tr><td align="center"><strong>Installer</strong><br>Installer messages</td><td><a href="installer.md">installer.md</a></td></tr><tr><td align="center"><strong>Sodium</strong><br>Unofficial translations</td><td><a href="sodium.md">sodium.md</a></td></tr><tr><td align="center"><strong>Untranslated content</strong><br>Wiki and modpack listings</td><td><a href="untranslated-content.md">untranslated-content.md</a></td></tr></tbody></table>

