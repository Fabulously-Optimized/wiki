---
icon: language
---

# Language support

You can translate the mods themselves and the modpack-specific content.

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

* [Mod Menu](https://github.com/TerraformersMC/ModMenu/blob/26.3/src/main/resources/assets/modmenu/lang/en_us.json) (and [Mod Menu Helper](language-support.md#mod-menu-helper))
* [Sodium](language-support.md#sodium) (unofficial translations, bundled in the modpack) \*️⃣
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
   * File-specific tips and requirements [are listed below](language-support.md#mod-menu-helper)
3. [Join our Discord](https://fabulously-optimized.github.io/discord) for a yellow rank and a possibility to become a proofreader in your language.
   * Yellow rank requirement is translating any file to 100%; it also gives you access to some hidden channels ;)
4. As a proofreader, read over every string, [test MMH in-game](language-support.md#testing-tutorial) and approve ✔️ everything that looks correct. **Any file must be 100% approved before it gets pushed to Fabulously Optimized.**
   * For example, if you fully translate two files but fully approve one, then only the fully approved file will be published at the moment.
   * If your language has dialects, like Spanish, then approving the main language file will use it in dialects until dialect-specific translations are approved.
5. Wait for the next release of the modpack to see your translations live!
6. You'll get an email and/or Discord notification when there are new phrases to translate. Then just repeat from step 3!

### Mod Menu Helper

Bundled resource pack "Mod Menu Helper" shortly describes each mod's purpose and available options in Mod Menu, with some other modpack-specific phrasing changes in other mods and settings.

* The phrases in Mod Menu list have very specific length requirements, so you must test them after translating [with the instructions below](language-support.md#testing-tutorial).
  * The lines **must be** fully visible in a maximised Full HD (1920×1080) screen using the default font. If your language uses the Unicode font by default, consider that instead.
  * [There is an online tool](https://fabulously-optimized.github.io/Mod-Menu-Helper-Size-Checker/) that helps you assume how long the string might be, but it is not 100% accurate.
  * If you don't have a Full HD display, you can also emulate it in-game: `Options...` → `Video Settings...` → `Fullscreen Resolution: 1920x1080@60 (24 bit)` → `Fullscreen: ON` → `Apply` → `Done`
    * If you get any issues, press `Shift` + `P` within the video settings, to get the vanilla video settings and revert fullscreen options there.
    * The numbers after `@` may vary.
  * Feel free to rephrase the sentences to make them more understandable and/or shorter for your language. In the options row, list as many options as you can fit.
  * Keep paragraph sign (§), tools emoji (⚒️), arrows emoji (🔀) and newlines as they are on the original.
* The length is also important on the tutorial screen. Follow instructions below, close game, set `onboardAccessibility=true` in `options.txt` and start game again.
* It is also advised to [translate Mod Menu itself](https://github.com/TerraformersMC/ModMenu/blob/26.3/src/main/resources/assets/modmenu/lang/en_us.json).

#### Testing tutorial

1. Select your language on Crowdin
2. Select `Mod Menu Helper`
3. Click `≡` on the left, then `Download`. You'll get a file in the format _language\_code.json_.
   * Is the button grayed out? Make sure you're browsing "Mod Menu Helper", not "all strings".
4. Run Fabulously Optimized
5. Go to `Options...` → `Resource Packs...` → `Open Pack Folder`
6. Open `ModMenuHelper.zip` → `assets` → `fo` → `lang`
   * On macOS, opening the ZIP will create a new folder, so open that one.
7. Drag the file you downloaded into the archive
   * On macOS, activate the `ModMenuHelper` (without .zip) resource pack first.
8. Go back to the game, `Done` → `Done`
9. Play any world or server
10. Hold down `F3` and press `T` to reload resource pack contents. Check that the description fits.
11. Press `Esc` → `Mods`. Look around and make sure everything fits.
    * Use maximized window or fullscreen, Full HD (1920×1080) screen, GUI scale 3, default font.
    * It is likely that not all translated mod descriptions are available on the same version of the modpack - just test the ones you can see on the latest stable version.
12. Press `Back` → `Options...` → `Resource Packs...`. Look around and make sure everything fits.
13. If not everything fits yet, change the translation on Crowdin and repeat from step 3.

### Chat Reporting Helper

Bundled resource pack ["Chat Reporting Helper"](https://www.curseforge.com/minecraft/texture-packs/chat-reporting-helper) simplifies some vanilla phrases to make chat reporting availability and interactions easier to understand.

* Some phrases refer to similar vanilla phrases - please translate them similar to the original. Read the phrase descriptions for instructions.
  * You can use [Minecraft's Crowdin page](https://crowdin.com/project/minecraft/) or [unofficial Minecraft asset explorer](https://mcasset.cloud/26.4.1/assets/minecraft/lang) to find translations for your language
* Untranslated languages use the original phrases instead of Chat Reporting Helper's, so your translation helps improve the consistency by a lot!

#### Testing tutorial

Length is usually not an issue, so testing is expected only for the resource pack description. 

1. Select your language on Crowdin
2. Select `Chat Reporting Helper`
3. Click `≡` on the left, then `Download`. You'll get a file in the format _language\_code.json_.
   * Is the button grayed out? Make sure you're browsing "Chat Reporting Helper", not "all strings".
4. Run Fabulously Optimized
5. Go to `Options...` → `Resource Packs...` → `Open Pack Folder`
6. Open `ChatReportingHelper.zip` → `assets` → `fo` → `lang`
   * On macOS, opening the ZIP will create a new folder, so open that one.
7. Drag the file you downloaded into the archive
   * On macOS, activate the `ChatReportingHelper` (without .zip) resource pack.
8. Hold down `F3` and press `T` to reload resource pack contents. Check that the description fits.
    * Use maximized window or fullscreen, Full HD (1920×1080) screen, GUI scale 3, default font.
9. Click `Done` → `Done`. Join any world.
    * If singleplayer, then open to LAN.
10. Check that the tooltips on system messages (left edge of chat) show correct text.
11. Open `Esc` → `Other players`
12. Click on any player.
13. Verify that reporting-related messages look correct.
    * Do not send any reports for testing!
14. If not, change the translation on Crowdin and repeat from step 3.

### Crash Assistant

Mod Crash Assistant helps users understand how to get support after a crash. Fabulously Optimized includes a subset of changed strings and added scripts for clearer instructions.

It is also advised to [translate Crash Assistant itself](https://github.com/KostromDan/Crash-Assistant/blob/app-common-config/common_config/src/main/resources/crash_assistant_localization/en_us.json).

#### Testing tutorial

Length is usually not an issue, so testing is optional.

1. Select your language on Crowdin
2. Select `Crash Assistant`
3. Click `≡` on the left, then `Download`. You'll get a file in the format _language\_code.json_.
   * Is the button grayed out? Make sure you're browsing "Mod Menu Helper", not "all strings".
4. Run Fabulously Optimized
5. Go to `Options...` → `Resource Packs...` → `Open Pack Folder`
6. Go one folder up to `.minecraft`
7. Go to `config` → `crash_assistant` → `crash_assistant_localization_overrides`
8. Go back to the game, hold down `F3` and `C` for 10 seconds
9. Look around and make sure everything looks right.
10. If necessary, change the translation on Crowdin and repeat from step 3.

### Website

[The modpack's website](https://download.fo/) is almost entirely localizable to your language.

* Translation testing is not required, but recommended. Currently possible only for proofreaders, read below.
* Keep the format as-is, e.g. if the original says `[Hello world][1]`, then you must only translate "Hello world" while keeping the square brackets as they are.
* The language of the website is determined by the browser, but can be overridden on the menu in top right corner.

#### Testing tutorial

1. Translate and approve to 100% on Fabulously Optimized Crowdin's folder "Website"
2. Go to [the website's GitHub and click on "New Crowdin updates" pull request](https://github.com/Fabulously-Optimized/fabulously-web/pulls?q=is%3Apr+is%3Aopen+New+Crowdin+updates)
   * Can't see it? Ensure your translation is 100% approved and try again later.
3. Scroll down to find a comment by the user `vercel`. Click `Visit Preview` on that comment.
4. Ensure the site is in translated language and click around to see your translation as it would appear live.
5. If needed, adjust your translation and repeat from step 2.

### Installer

It is possible to translate most messages on [the installer](https://download.fo/vanilla/), except for some very detailed errors.

* The language of the installer is determined by the operating system, but changeable in the top left corner.
* Translations are pushed infrequently due to technical constraints.

#### Testing tutorial

Testing is currently not easy and therefore not expected. Check the translation context and ask questions as needed.

### Sodium

[Unofficial resource pack](https://github.com/Madis0/sodium-fabric-translations#unofficial-sodium-translations) that adds translations to Sodium. Managed by the creator of Fabulously Optimized and the creator of Sodium Extra, but is an independent project.

* [Translated on Crowdin](https://crowdin.com/project/sodium-fabric)
* Translations are published every Saturday, so any Fabulously Optimized version to come after that will get it.
* Translations do not require approval to be published, however proofreading would still be preferred to ensure quality.
   * You are more likely to be accepted as a proofreader if you have previous translation work on this modpack or other Minecraft-related projects.

#### Testing tutorial

[Tutorial draft can be found here](https://github.com/Madis0/sodium-fabric-translations/pull/239/changes).

### Fast Better Grass

Resource pack ["Fast Better Grass"](https://www.curseforge.com/minecraft/texture-packs/fast-better-grass) imitates the OptiFine's Better Grass' "fast mode". 

* The only string to translate is [the pack description](https://crowdin.com/editor/fabulously-optimized/259/?view=comfortable#10281). It is translated within [Mod Menu Helper](language-support.md#mod-menu-helper) to keep the original pack small and simple.
* As of Fabulously Optimized 8.0.0, this resource pack is _not_ included in the modpack by default. It might be re-included in early alphas when the main mod is unavailable.

#### Testing tutorial

See [Mod Menu Helper's instructions](language-support.md#testing-tutorial).

### Listing

The listing is currently not accepting translations due to technical limits, users are expected to visit the website for localized content. This may change in the future if one of the mod platforms will support localized descriptions.

### Wiki

The wiki is currently not accepting translations because there are too many pages to translate and the translations get outdated very fast. It is advised to [translate the website instead.](#website)
