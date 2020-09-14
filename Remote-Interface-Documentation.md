The remote interface is named `CursorEnhancements`.

The current interface version is `1`.

**HOW-TO:**

See the [Factorio documentation](https://lua-api.factorio.com/latest/LuaRemote.html) for instructions on using remote interfaces.

## Functions

### add_overrides
```lua
remote.call("CursorEnhancements", "add_overrides", mod_overrides)
```

Add cursor scrolling overrides from your mod. This function should be called during `on_init` and `on_configuration_changed`, _not_ `on_load`. Attempting to call this during `on_load` will cause a crash.

#### Parameters
- mod_overrides :: _[CursorScrollOverrides](#CursorScrollOverrides)_: The overrides.

### version
```lua
remote.call("CursorEnhancements", "version")
```

Get the current remote interface version. This version will be incremented when backward-incompatible changes are made. Check against this version before using the other interface functions.

#### Returns
- _[number](https://www.lua.org/pil/2.3.html)_: The current interface version.

## Concepts

### CursorScrollOverrides
Dictionary `item_name -> next_item_name`. This defines the overrides that your mod is making to the scrolling behavior. The _next_ item can be accessed by scrolling up on the mouse wheel while holding the _base_ item, and vice versa for scrolling down.

#### Example
```lua
{
  ["iron-plate"] = "copper-plate",
  ["ee-infinity-chest"] = "ee-infinity-chest-active-provider"
}
```

## Implementation example

Editor Extensions implements this remote interface like so:

```lua
local cursor_enhancements_interface_version = 1
local cursor_enhancements_overrides = {
  -- chests
  ["ee-infinity-chest"] = "ee-infinity-chest-active-provider",
  ["ee-infinity-chest-active-provider"] = "ee-infinity-chest-passive-provider",
  ["ee-infinity-chest-passive-provider"] = "ee-infinity-chest-storage",
  ["ee-infinity-chest-storage"] = "ee-infinity-chest-buffer",
  ["ee-infinity-chest-buffer"] = "ee-infinity-chest-requester",
  ["ee-infinity-chest-requester"] = "ee-aggregate-chest",
  ["ee-aggregate-chest"] = "ee-aggregate-chest-passive-provider",
  -- electric poles
  ["ee-super-electric-pole"] = "ee-super-substation",
  -- trains
  ["ee-super-locomotive"] = "ee-infinity-cargo-wagon",
  ["ee-infinity-cargo-wagon"] = "ee-infinity-fluid-wagon"
}

local function add_cursor_enhancements_overrides()
  -- check if the interface exists, and if we are compatible with the current interface version
  if
    remote.interfaces["CursorEnhancements"]
    and remote.call("CursorEnhancements", "version") == cursor_enhancements_interface_version
  then
    -- add our overrides
    remote.call("CursorEnhancements", "add_overrides", cursor_enhancements_overrides)
  end
end

script.on_init(function()
  add_cursor_enhancements_overrides()
end)

script.on_configuration_changed(function()
  add_cursor_enhancements_overrides()
end)
```