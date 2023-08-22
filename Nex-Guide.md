Guide is more for Luau developers than Lua but Luau syntax is almost same like Lua, hope it will help for Lua developers too

# Context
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
##### The class return another function to make code neater just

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

---

# Operator Overloading
Nex have a tool to make operator overloading easier  
For example Vector2 will be used like reference to show how it is works

```lua
local Vector2 = class "Vector2" {}

function Vector2:init(x, y)
    self.x = x
    self.y = y
end

function Vector2:__tostring()
    return string.format("%.4f, %.4f", self.x, self.y)
end

Vector2.operator.add(function(self, other)
    self.x += other.x
    self.y += other.y
end, "Vector2")

Vector2.operator.add(function(self, x)
    self.x += x
    self.y += x
end, "number")

Vector2.operator.mul(function(self, x)
    self.x *= x
    self.y *= x
end, "number")

Vector2.operator.mul(function(self, other)
    self.x *= other.x
    self.y *= other.y
end, "Vector2")
```
As you can see, you may add multiple operator overloads, each overload depends on type of arguments which you need to provide after an overload function.
##### It's Luau code not Lua!

Now let is test
```lua
local position = Vector2(0, 0)
print(position) -- 0, 0

position += 5
print(position) -- 5, 5

position += position
print(position) -- 10, 10

position *= 3
print(position) -- 30, 30
```

### Here is list of operators you may overload
| Operator | Metamethod |
|:-:|:-:|
| add | __add |
| sub | __sub |
| mul | __mul |
| div | __div |
| mod | __mod |
| pow | __pow |
| neg | __unm |
| equal | __eq |
| lessThan | __lt |
| lessEqual | __le |
| garbage | __gc |
| concat | __concat |
| len | __len |
| call | __call |
| mode | __mode |
| AND | __band |
| OR | __bor |
| XOR | __bxor |
| NOT | __bnot |
| LS | __shl |
| RS | __shr |
##### Some could lead to errors due to not been tested yet

---

# Inheritance
You can create your class based of other classes by put class(es) in "second" argument when create a new class

Here is example
```lua
local Entity = class "Entity" {}

function Entity:init(name)
	self.name = name
end

function Entity:getName()
	return self.name
end

local Player = class "Player" {Entity}

function Player:init(name)
	self:super("Entity", name)
end

function Player:getName()
	return "[Player]: " .. Entity.getName(self)
end

local playerA = Player("A")
print(playerA:getName())
```
##### Actually you may bypass this easily, you can still have access to methods of another class and not put them into inheritance table.

---

# Casting
You can cast one class to another  
In this chapter will be used classes from `Inheritance` chapter
```lua
local playerA = Player("A")
local entityA = playerA:cast(Entity)
print(entityA:getName()) -- A
entityA.name = "XYZ"
print(entityA:getName()) -- XYZ
print(playerA:getName()) -- [Player]: A
entityA:cast()
print(playerA:getName()) -- [Player]: XYZ
```
##### Due to how Lua(u) is designed, it is was probably impossible to automatically update original data from casted class

---

# Instance Of
This built-in method in each instance allow you to check if object is instance of some class
```lua
local A = class "A" {}
local B = class "B" {}

local a = A()

print(a:instanceOf(A)) -- true
print(a:instanceOf(B)) -- false
```