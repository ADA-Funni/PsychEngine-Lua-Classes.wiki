## How to import a "class"

```lua
require("mods." .. currentModDirectory .. ".lua.globals")
```

Lua "classes" go in `mods/My-Mod/lua/your_script.lua`.

There's two templates in the `lua` folder, `globals.lua`, and `object-oriented-programming/object_oriented_programming.lua`.

## How to turn a script into an object

*Big thanks to @voxov_tired for this part.*

```lua
YourObject = {}
YourObject.__index = YourObject

--- @param tag string
--[[
This function creates your object.
]]--
function YourObject.new(tag)
    local self = setmetatable({}, YourObject)

    self.tag = tag

    -- Code goes here.

    return self
end
```