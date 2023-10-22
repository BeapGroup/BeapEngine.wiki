Every script should have a declaration of a `update(parent, dt)` function. The parameters passed are:
* `parent` C++ pointer to the parent object. Can't be natively interpreted by lua code.
* `dt` a number that represents the difference between current and previous frame (delta time).

As a script is an instance by itself, it has an access to the whole hierarchy, where the reference point is the script's parent. So, it's a good idea to add a child script to an object that would be affected by that script. If the script performs some kind of a global function, it should be a child of the scene directly.

To get an instance information about the parent of the script, call the global function `GetInstance(parent)`, which returns a table of all the parent's properties. Notice that changing that retrieved table doesn't actually change the properties of the parent instance. To apply changes, call `SetInfo(parent, pinst)`, where info variable is that modified table. For the sake of simplicity, result of `GetInstance(parent)` will be referred as `pinst`.

For a full navigation inside hierarchy, you can use `FindChild(pinst, "child-name")`. Notice that it returns a pointer too, so the way you probably would want to use that function will be `GetInstance(FindChild(pinst, "child-name"))`.

Here is an example program that would move a parent instance along the X axis every frame (independently of FPS)

```lua
function update(parent, dt)
    local pinst = GetInstance(parent)
    pinst.position.x = pinst.position.x + dt
    SetInfo(parent, pinst)
end
```