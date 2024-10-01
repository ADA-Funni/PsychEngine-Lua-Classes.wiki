## How to use OOP (Object Oriented Programming)

Name `YourObject` the name of your script, only uppercase.
*Leave `YourObject` blank, it gets filled in when you call `new()`.*

(e.g. if your script is called `"object_oriented_programming"`,
`YourObject` should be named `ObjectOrientedProgramming`.)

## How to make an object function

You're supposed to format it like this:

```lua
--- @param printEnabled boolean
--[[
This function does something.
]]--
function YourObject:functionName(printEnabled)
    if printEnabled == true then
        print(self.tag)
    end
end
```