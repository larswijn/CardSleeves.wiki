# The CardSleeves API

Using the CardSleeve API requires some knowledge of how the Steamodded API works. It might be helpful to have the Steamodded wiki open as reference.

## The Sleeve class
Can be accessed as `CardSleeves.Sleeve` which is globally defined if CardSleeves was loaded.

The Sleeve class is an extension/subclass of steamodded's Center class. This means that most methods and properties defined on the Center class should also be available for sleeves. Some added custom methods include:
* `Sleeve:get_obj(key) -> CardSleeves.Sleeve`
  * Get a Sleeve instance by key. Returns nil if not found.
* `Sleeve:apply()`
  * Apply modifiers at the start of a run. Can be re-implemented. Similar to `SMODS.Back:apply`.
* `Sleeve:trigger_effect(args)`
  * Any effects that happen during a run, like Plasma Sleeve's effect. Can be re-implemented. Similar to `SMODS.Back:trigger_effect`.
* `Sleeve:get_name() -> string`
  * Get name of current sleeve.
* `Sleeve.get_current_deck_name() -> string`
  * Get `name` of current deck (works in both the select screen and during a run). Returns deck `key` if `name` is unavailable.

## A Sleeve instance
Note: the key will be changed on creation to `"sleeve_" + your mod prefix + "_" + original key`
### Parameters
Required and optional parameters when creating a Sleeve.
* **Required parameters:**
  * `key`,
  * `atlas`,
  * `pos`,
  * `loc_txt` or localization entry
* **Optional parameters** *= defaults*:
  * `config = {}`,
  * `discovered = false`,
  * `unlocked = true`,
  * `unlock_condition` - does nothing/not implemented yet
### Methods
Optional methods that can be (re-)implemented if a more custom effect is desired.
* **Methods that are not implemented by default**
  * `loc_vars()`
* **Methods that have a simple base implementation** *= defaults*
  * `apply() = Sleeve.apply`
  * `trigger_effect() = Sleeve.trigger_effect`
  * `locked_loc_vars()` - does nothing/not implemented yet
  * `check_for_unlock()` - does nothing/not implemented yet

## Localization
This is required! Either:
* A) Define a `loc_txt` formatted like normal
* B) Create a localization file under `localization/default.lua` or `localization/en-us.lua`

See [Examples](Examples) page for some concrete localization examples.

## UI
All UI elements should be taken care of by CardSleeves itself. [Galdur](https://github.com/Eremel/Galdur) is supported.

If there are any UI issues, please let me know so I can fix it.

##
### Help
If you are struggling to create a new Sleeve, you can ask for help in the [CardSleeves Thread](https://discord.com/channels/1116389027176787968/1279246553931976714) on the Balatro Discord.