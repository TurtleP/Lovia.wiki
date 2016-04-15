#Library Functions

##Configuration

Inside of the init.lua file is a table called `config`. In here you can change the size of the directional pad, keys it will use on pressing the buttons, virtual button hold and release colors, and default scale. Changing the `directionalPadWidth` and `directionalPadHeight` to the same values is recommended so the pad is square.

##lovia.createDirectionalPad(x, y, ...)

This function when called returns a new `directionPad` object. You must supply an x position and y position based on the parameters given for x and y respectively. Furthermore, the `...` argument should contain two tables. One for `onHold` and one for `onRelease` as callbacks. These will fire only when one of the directional buttons is held or released and allows for full control over how you want the directional pad to act.

A valid creation would be:
    `lovia.createDirectionalPad(10, 100, `
##lovia.createVirtualButton(x, y, text, ...)

When called, this function returns a new `virtualButton` object. You must supply an x position and y position based on the paramters for x and y. The argument for `text` is a display variable which draws an identifier or name for the button. Finally, the `...` argument should have a function for `onHold`, `onRelease`, and an `options` table.

Currently the only `option` available is `onRelease` which checks that this button should fire when let go instead of on pressing it.