# Kerosene Multi – lite build (test version)

An unofficial build of [Kerosene Multiplayer](https://github.com/Satanas1275/Kerosene-multiplayer) by **Satanas1275**, with a fix for the freezes that made it unplayable.

## [Download the zip](../../releases/download/test-1/Kerosene-Multi-Lite.zip)

## Before you start

You need Vodka with the [Kerosene mod menu](https://kerosene.gg) already working (F4 opens it in game). It comes with ViceHook. This build was made alongside Kerosene v0.13.5-alpha, so use that or newer.

## Install

1. **Close the game completely.**
2. If you already have Kerosene Multiplayer, remove it: delete `Multi.asi` from `vodka\mods`.
3. Right-click the zip and choose **Extract All**.
4. Copy `Multi.asi` and the `Multi` folder into your `vodka\mods` folder. `Multi.asi` should end up next to `ViceHook.dll`:

   ```
   vodka\mods\ViceHook.dll
   vodka\mods\Kerosene.asi
   vodka\mods\Multi.asi
   vodka\mods\Multi\settings.ini
   ```
5. Start the game and load into free roam.

Don't install or update Kerosene Multiplayer from the Workshop afterwards. That can put the original version back.

## Play together

1. Press **F4**, then go to **Addons > Kerosene Multi > Multiplayer**.
2. One player picks **Create a private lobby**. A 6-character code appears at the top of the screen (press F8 if you can't see that line).
3. The other picks **Join with a code** and types it in.

Everyone in the lobby should use this same build.

## If something goes wrong

- **The addon isn't in the menu:** check that `Multi.asi` is directly in `vodka\mods`, not inside another folder.
- **Stutters or a crash:** copy `vodka\mods\ViceHook.log` before you start the game again, and send it to whoever gave you this link.
- **To uninstall:** close the game, then delete `Multi.asi` and the `Multi` folder.

## What changed from the original

- Built from the author's newest source, with the fixes made after 1.2.0.
- Fixed the freezes: each outfit check stopped the game for about 220–500 ms.
- Background threads end before the addon is unloaded, which fixes a crash when addons are reloaded.
- Does almost nothing while you're not in a lobby.
- Checks your outfit every 5 seconds instead of twice a second.
- Writes a "slow pass" line to `ViceHook.log` if the addon itself causes a stutter.

This is a test version: it passes its automated tests but hasn't had a full play session with two people yet.

## Licence

Original work by Satanas1275, under [CC BY-NC-SA 4.0](LICENSE). This modified build uses the same licence: non-commercial, keep the credit, share alike. Part of the code comes from Kerosene (MIT, see `LICENSE-Kerosene`).
