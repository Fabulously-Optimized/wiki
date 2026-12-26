---
icon: triangle-exclamation
---

# Crash Assistant

Mod Crash Assistant helps users understand how to get support after a crash. Fabulously Optimized includes a subset of changed strings and added scripts for clearer instructions.

{% hint style="info" %} It is also advised to [translate Crash Assistant itself](https://github.com/KostromDan/Crash-Assistant/blob/app-common-config/common_config/src/main/resources/crash_assistant_localization/en_us.json). {% endhint %}

## Testing tutorial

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

