#Library Functions

Place the lovia folder downloaded from this github repository into your game files. Once that is done, add to the top of your `main.lua:

```lua
require ({path/to/lovia})
```

##Configuration

Inside of the init.lua file is a table called `config`. In here you can change the size of the directional pad, keys it will use on pressing the buttons, virtual button hold and release colors, and default scale. Changing the `directionalPadWidth` and `directionalPadHeight` to the same values is recommended so the pad is square.

##lovia.createDirectionalPad(x, y, ...)

This function when called returns a new `directionPad` object. You must supply an x position and y position based on the parameters given for x and y respectively. Furthermore, the `...` argument should contain two tables. One for `onHold` and one for `onRelease` as callbacks. These will fire only when one of the directional buttons is held or released and allows for full control over how you want the directional pad to act.

A valid creation would be:
```lua
local buttonPush =  
{
    nil, 
    function()
        print("Move right!")
    end, 
    nil, 
    function() 
        print("Move left!")
    end
}

local buttonRelease = 
{
    nil, 
    function()
        print("Stop moving right!")
    end, 
    nil, 
    function() 
	print("Stop moving left!")
    end
}

directionalPad = lovia.createDirectionalPad(10, 100, buttonPush, buttonRelease)
```

##lovia.createVirtualButton(x, y, text, ...)

When called, this function returns a new `virtualButton` object. You must supply an x position and y position based on the paramters for x and y. The argument for `text` is a display variable which draws an identifier or name for the button. Finally, the `...` argument should have a function for `onHold`, `onRelease`, and an `options` table.

Currently the only `option` available is `onRelease` which checks that this button should fire when let go instead of on pressing it.

A valid creation would be:
```lua
shootKey = lovia.createVirtualButton(178, 145, "Fire", function() print("Firing bullets!") end, function() print("Reset shooting bullets!") end)
```

##lovia.setScalar(scalarX, scalarY)

This will set the scalar value of the buttons. It won't be applied via drawing, but only when the user is attempting to press the button. This is because scaling can mess with the mouse co-ordinates and this will fix that. Simply set the `scalarX` and `scalarY` values to what scale(s) you have on your game and it will adjust the calculations as needed.
