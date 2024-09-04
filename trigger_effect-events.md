# trigger_effect events
This mod handles some custom events+contexts for sleeves to use in `trigger_effect`.

### Base-like events
These events are very similar to events passed to objects already present in the base game.
1. Any event that gets passed to `Back:trigger_effect()` will also be received by `Sleeve:trigger_effect()`. Only 2 such event exists by default:
  * On beating blind, with context = `"eval"`
  * On final scoring step, with context:
```lua
     final_scoring_step = true
     chips = chips
     mult = mult
```
2. On shop enter/reroll (directly after `Tag:trigger_effect()`), with context = `"shop_final_pass"`

### Custom events
These events do not have a base game equivalent, but might be useful.
1. On playing card creation, with context:
```lua
     create_playing_card = true
     card = playing_card
```
2. On booster pack creation, with context:
```lua
     create_booster = true
     card = booster_pack
```
3. On consumable creation, with context:
```lua
     create_consumable = true
     card = consumable
```
4. On playing card modification (one using `set_base`), with context:
```lua
    modify_playing_card = true
    card = playing_card
```
5. Right before a consumable gets used, with context:
```lua
    before_use_consumable = true
    card = consumable
```
6. Directly after a consumable's effect has finished, with context:
```lua
    after_use_consumable = true
```

##
### Adding/changing events
If necessary, you can always create new events yourself. If there are any issues or obviously lacking events for sleeves, let me know.