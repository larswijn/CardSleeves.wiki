# Custom `calculate` contexts
This mod creates some custom contexts for sleeves to use in `calculate`.

### Base game contexts
Any context that gets passed to `Back:calculate()` will also be received by `Sleeve:calculate()`.

### Custom contexts
These contexts do not have a base game equivalent, but might be useful.
1. On any card creation, with context:
```lua
     create_card = true
     card = <card>
```
2. On playing card modification (one using `set_base`), with context:
```lua
    modify_playing_card = true
    card = <playing_card>
```
3. Right before a consumable gets used, with context:
```lua
    before_use_consumable = true
    card = <consumable>
```
4. Directly after a consumable's effect has finished, with context:
```lua
    after_use_consumable = true
```
5. DEPRECATED, DO NOT USE: On shop enter/reroll (directly after `Tag:apply_to_run{type = 'shop_final_pass'}`), with context: 
```lua
    shop_final_pass = true
    deprecated = true
```

##
### Adding/changing contexts
If necessary, you can always create new contexts yourself. If there are any issues or obviously lacking contexts for sleeves, let me know.