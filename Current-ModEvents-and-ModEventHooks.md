# What are events?
No Mans Sky does many things at any given time. To make it easier to run your code, the Api has obvious events that you're mod can subscribe to. These events use ``IModeEvent`` and ``IModEventHook`` interfaces, and are hooked to the game's actual methods. Since they're hooked to actual game code, when the game tries to run it's functions it will also run any code that's subscribed to the corresponding event. For example, whenever the player takes damage in the game, it will automatically run the OnHealthChanged event found in ``Game.Instance.Player``.

Not only can you use this as an entry point to run your mod, but many of these events have a ``Prefix`` and ``Postfix`` option that you can use to change how things execute. Running your code in the ``Prefix`` ModEvent will cause it to run *before* the game run's the original method. Using the example above, you can subscribe to the OnHealthChanged ``Prefix`` event to change how much damage the player should take. Since it runs before the player actually takes damage, you're able to do this kind of mod. ``Postfix`` ModEvents will run after the game runs its original method. With the example above it will run your code *after* the player has already taken damage. 

**NOTE:** Not every event has a ``Prefix`` and ``Postfix``. Only ModEventHooks will have both. This is because it doesn't always make sense to run your code before the game, since it can cause issues with syncing. Therefore most events will be a regular ``ModEvent`` which only runs as a ``Postfix``. If you still want to run your code as a ``Prefix``, check the class where the actual hook is.

---

# Current Hooks

## Game:
Events that relate to the Game in general. Can be accessed from ``Game.Instance``

```
Name: 
OnMainMenu()

Description:
This is a ModEvent.
Called when the main menu is first reached.
```

```
Name: 
OnProfileSelected()

Description:
This is a ModEvent.
Called when the a player save profile is selected.
```

```
Name: 
OnGameJoined()

Description:
This is a ModEvent.
Called when the player first loads into the game.
```

```
Name: 
OnInventoryOpened()

Description:
This is a ModEvent.
Called when the inventory gui is opened. This is the screen that shows all of the players inventories like their backpack, ship, etc.
```

```
Name: 
OnInventoryClosed()

Description:
This is a ModEvent.
Called when the inventory gui is Closed. This is the screen that shows all of the players inventories like their backpack, ship, etc.
```

```
Name: 
Update()

Description:
This is a ModEvent.
Called every frame when the game updates. This is synced with the game's update loop.
```

---

## Player:
Events that relate to the player specifically. Can be accessed from ``Game.Instance.Player``

```
Name: 
OnHealthChanged (int amountChanged)

Description:
This is a ModEventHook.
Called whenever the player's health has changed. When it's invoked it also passes along the amount that it changed.
```


```
Name:
OnShieldChanged (float amountChanged)

Description:
This is a ModEventHook.
Called whenever the value of the player's shield has changed. When it's invoked it also passes along the amount that it changed.
```