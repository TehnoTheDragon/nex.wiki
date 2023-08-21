# Nex Guide
It is small guide about how to use nex.

Guide is more for Luau developers than Lua but Luau syntax is almost same like Lua, hope it will help for Lua developers too

## Context
This part of code will be used as context, so you will know where do we get all `requires`.  
You need require `nex` to get function
```lua
local class = require('nex')
```

---

# Simple Class
You call a function `class`, first argument is name of your class if you name two classes with same name this could lead to errors in future!  
The class function return another function which take a table of other classes if you want make you class based on other classes.
```lua
local MyClass = class "MyClass" {}
```
###### The class return another function to make code neater just

## Constructor & Destructor
Both methods are optional if you want not to use constructor or destructor you may not define them.

### Constructor
Before instance of this class will be returned, this method will be called if present
```lua
function MyClass:init(...)
    print(...)
end
```

### Destructor
if feature `CREATE_DESTROY_METHOD` is `true` and this method is defined an instance can call method :destroy()
```lua
function MyClass:deinit()
end
```

## Custom Methods
Just like usually
```lua
function MyClass:doWork()
    print("MyClass is work")
end
```

## Instance
To create an instance you need call your class
```lua
local myInstance = MyClass("Hello", 10, true)
myInstance:doWork()
```