# One Playthrough

**Version 1.1.0 by keogh, for Borderlands 2**

Play Ultimate Vault Hunter Mode (UVHM) from level 1, as your one and only playthrough. Enemies, loot and missions all scale with you from the very start, instead of jumping to level 50 the moment you enter UVHM.

## What you need

- Borderlands 2 (PC, not The Pre-Sequel)
- The Python SDK mod loader installed, with a `sdk_mods` folder in your game directory
- A **patched `Borderlands2.exe`**. This mod does not patch the game for you, and it will not work without the patch
- A genuine **UVHM character at level 1**. Choosing **New Game** in the menu still starts you in Normal mode, so you need a character prepared for UVHM beforehand
- Solo play only, with Overpower (OP) levels set to **OP0**

## Install

1. Fully close Borderlands 2.
2. Copy `one_playthrough.sdkmod` into your game's `sdk_mods` folder. Do not unzip it.
3. Delete any older copy of the mod so there is only one.
4. Start the game and turn on **One Playthrough** in the Mods menu **before** loading your character.
5. Check the version shows **1.1.0**, then load your UVHM character.

## Updating from an older version

Close the game, swap the old `one_playthrough.sdkmod` for this one, enable it and carry on. Your save does not need resetting.

## Turning it off

Disable the mod, then fully quit and restart the game. The restart is needed to clear changes already applied while you were playing.

## Everything this mod changes

### Enemies and XP (UVHM scaling from level 1)

- Switches on UVHM's own scaling from level 1. Normally UVHM only starts applying its rules once you reach level 50. The mod does this by changing one number in the game's UVHM settings (the starting point, from 50 to 1).
- Only UVHM's settings are touched. Normal mode and True Vault Hunter Mode are left alone.
- The change is only made if the game's UVHM settings look exactly as the mod expects. If another mod has already changed that number, or the game's data looks different, the mod leaves it alone rather than guess.
- Turning the mod off puts the number back to 50 (restart the game afterwards).
- Everything else about enemies is left to the game: how much their levels vary, boss levels, health regeneration and how they fight.

### Missions

- Missions you have accepted now rise to **at least your current level**. This covers missions in progress, missions where you have finished the objectives, and missions ready to hand in.
- Each raised mission is also **locked at its new level**, so the game does not recalculate it from the area you are standing in. It only moves up again when you level up.
- This only happens in UVHM at OP0. In any other mode the mod does not touch missions.
- This happens automatically. There is no setting for it.
- A mission is **never lowered**. If one is already higher level than you, it stays that way.
- **Completed missions are left alone.**
- Missions you accepted before installing 1.1.0 are raised too.
- When you level up, your unfinished missions catch up with you.
- Mission rewards (gear, XP and cash) are worked out from the raised mission level.
- If handing in a mission levels you up, that reward is still paid out at the level it started with, so it does not change halfway through.
- The raised levels are stored in your save. If you later remove the mod, missions stay at their raised levels. The mod cannot put them back. **Keep a copy of your save** if you want to be able to go back.

### Background watching (changes nothing in your game)

While the mod is on, it quietly watches certain game events so that a bug report has useful detail. It only reads and never alters anything. It watches:

- Missions: accepting, progress, turning in, reward cards and mission screens.
- Rewards: weapons and items you are given, cash and XP changes.
- Your inventory: items added or removed.
- Combat: you taking damage or dying, and the level of whatever hurt or killed you.
- Loading screens and the main menu (it clears its notes and reconnects itself each time).

Notes are kept only in memory, are limited in size, and are cleared when you travel or return to the main menu. Nothing is saved to disk unless you ask for it below. It adds a very small amount of work to the game while it runs.

### Diagnostics (only when you ask)

- Press **F10** to save a small report file if something looks wrong.
- The Mods menu has two extra buttons: **Capture next mission screen** (for when F10 does not work on that screen) and **Export JSON now**. It also has a **JSON export status / location** line, which says where the last report went.
- Reports are saved in `sdk_mods/settings/one_playthrough/diagnostics/`.
- You will see a short on-screen message when a report is saved or when the mod is switched off and needs a restart.
- A report includes your level, mission levels, the mod's settings, nearby enemies, equipped weapons and recent events. It does not include your full inventory, account or Steam details, and folder paths are hidden.
- Nothing is written automatically.

## What this mod does not do

- It does not patch your game executable. You need to do that separately.
- It does not turn a save into a UVHM save, reset your missions or unlock weapon slots.
- It does not change the loot you already own. Items keep the level they have.
- It does not change vendors, drop rates or loot pools.
- It does not rewrite rewards you have already been given, or rewards already waiting for you.
- It does not fix the level shown on the mission hand-in screen. That is still the game's own display, so it can sometimes show a different number from the mission's real level.
- It does not work in multiplayer, with OP1 or higher, or in Borderlands: The Pre-Sequel.

## Good to know

- Always turn the mod on before loading your character.
- This release has been checked with offline tests. Testing in the real game is still in progress, so make a backup of your save before you start.

## Something wrong?

Press **F10** while the problem is on screen, and note your character level, the mission or map, what you expected and what happened. The report file is in the folder listed above.
