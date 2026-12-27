# Mod Menu Helper

The bundled resource pack "Mod Menu Helper" describes each mod's purpose and available options in the Mods menu, along with some other modpack-specific phrasing changes.

* Lines must be fully visible on a maximised Full HD (1920×1080) screen using the default font.
  * If your language uses the Unicode font by default, test with that font instead.
  * If you don't have a Full HD display, you can emulate it in-game: `Options...` → `Video Settings...` → `Fullscreen Resolution: 1920x1080@60 (24 bit)` → `Fullscreen: ON` → `Apply` → `Done`
    * If you get any issues, press `Shift` + `P` within the video settings to get the vanilla video settings and revert your options.
    * The numbers after `@` may vary.
* Feel free to rephrase the sentences to make them more understandable and/or shorter for your language. In the options row, list as many options as you can fit.
* Keep the paragraph sign (§), tools emoji (⚒️), arrows emoji (🔀) and line breaks as they are in the original.
* [The Mod Menu Helper Size Checker](https://fabulously-optimized.github.io/Mod-Menu-Helper-Size-Checker/) can help estimate text size, but is not 100% accurate.

{% hint style="info" %}
It is also advised to [translate Mod Menu itself](https://github.com/TerraformersMC/ModMenu/blob/26.3/src/main/resources/assets/modmenu/lang/en_us.json).
{% endhint %}

## Testing tutorial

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
13. To test the tutorial text, close the game, set `onboardAccessibility=true` in `options.txt`, and start the game again.
14. If not everything fits yet, change the translation on Crowdin and repeat from step 3.

## Fast Better Grass

Resource pack ["Fast Better Grass"](https://www.curseforge.com/minecraft/texture-packs/fast-better-grass) imitates the OptiFine's Better Grass' "fast mode".

* The only string to translate is [the pack description](https://crowdin.com/editor/fabulously-optimized/259/?view=comfortable#10281). It is translated within Mod Menu Helper to keep the original pack small and simple.
* As of Fabulously Optimized 8.0.0, this resource pack is _not_ included in the modpack by default. It might be re-included in early alphas when the main mod is unavailable.

### Testing tutorial

See [Mod Menu Helper's instructions](#testing-tutorial). [Download the resource pack manually](https://www.curseforge.com/minecraft/texture-packs/fast-better-grass) if necessary.

