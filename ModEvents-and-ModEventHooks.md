# ModEvents and ModEventHooks

``ModEvents`` and ``ModEventHooks`` are the backbone of the API. They are special event classes that are used to broadcast events to one or multiple mods at the same time. They are extremely convenient and designed to be as easy to use as possible. This page will contain info about ``ModEvents`` and ``ModEventHooks`` as they pertain to the No Mans Sky API. If you are interested in learning more about them in general, check out the wiki page dedicated to them, which you can find [Here](https://github.com/gurrenm3/Reloaded.ModHelper/wiki/ModEvents-and-ModEventHooks).

ModEvents and ModEventHooks are used wherever possible to provide more possibilities to modders. Most of the time they are linked to actual hooked functions within No Man's Sky. Anything general like ``OnMainMenu``, ``OnGameJoined``, ``OnProfileSelected``, etc will be a regular ``ModEvent``. Since they are just notifying modders of the current state of the game, they don't need the "before and after" options that a ``ModEventHook`` provides. For everything else, like ``OnHealthChanged``, ``OnUnitsChaged``, etc, "before and after" options are practically required since we need the ability to run our code before or after the change. For these situations a ``ModEventHook`` will *always* be used to provide the maximum control to mod makers. Lastly, every ModEvent and ModEventHook in the API will be using the "Shared" implementation to separate listeners by Mod. You can learn more about this in the wiki page mentioned above.

## Examples

```cs
Game.OnMainMenu += () => Logger.WriteLine("We just reached the main menu!");
```
```cs
Game.OnProfileSelected += () => Logger.WriteLine("The player just selected a save file!");
```
```cs
Player.Health.OnValueChanged.Prefix += (newValue) =>
{
    Logger.WriteLine($"The player's health is about to be {newValue}. Changing it to 999 instead.");
    newValue.value = 999;
}
```
```cs
Player.Units.OnValueChanged.Postfix += (newValue) => Logger.WriteLine($"The Player's Units have changed to {newValue}");
```
The examples above are all using the Lambda syntax for ModEvents and ModEventHooks. I prefer this way since I believe it's more convenient, however there are multiple ways you can use ModEvents. Check the wiki page above to see all of the different ways to use ModEvents.