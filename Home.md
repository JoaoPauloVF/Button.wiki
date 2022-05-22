# Button

Returns a Button object. Buttons have an (x, y) position, booleans that check if they are pressing or were released, and a sprite pair for the above cases. Besides this, buttons have updating and rendering functions.

## Table of Contents

- [Paraments](#paraments)
- [Button Object](#button-object)
    - [Attributes](#attributes)
    - [Functions](#functions)
- [Examples](#examples)
    - [Example1](#example1)
    - [Example2](#example2)
    - [Example3](#example3)

## Paraments

`Button(settings) --> Button object`

- **settings:** A key-value table with the button attributes. See them in [Attributes](#attributes).

    **Settings Structure**
    ```
    {
        attr = value,
        attr = value,
        attr = value
    }
    ```
     - **attr:** The attribute label.

     - **value:** The set value to the attribute.

## Button Object

The Button object is simply a table with some attributes(variables) and functions that permit the creation and usage of a functional button that interacts with the mouse.

### Attributes

- **x, y:** The position of the top-left edge of the button sprite.
<br>

- **sprites:** A table with the sprites used by the button.

    **Sprites Structure**
    ```
    {value1, value2}
    ```
    - **value1:** The sprite ID for the case that the button is not pressed.

    - **value2:** The sprite ID for the opposite case.
<br>

- **colorKey, scale, flip, rotate, sprW, sprH:** The same paraments(from the fourth) of the [spr](https://github.com/nesbox/TIC-80/wiki/spr) function.
<br>

- **margins:** A table with the limits of the sprite. Use it when the sprite doesn't fill the canvas of the sprite editor.

    **Margins Structure**
    ```
    {
        side=value,
        side=value,
        side=value,
        side=value
    }
    ```
    - **side:** The margin side. It can be "up", "down", "left" or "right".

    - **value:** The number of pixels at the sprite editor canvas dislocated from the side. It's zero for default.
<br>

- **changeCursor:** (*Added in v0.2*) A boolean that indicates if the mouse cursor changes when it is on the button. It's true for default.
<br>

- **pressed:** It's true while the button is pressing.
<br>

- **released:** It's true only on the frame that the button is released.

### Functions

TODO

- **update:**
<br>

- **render:**
<br>

- **centralize:**

## Examples

TODO

### example1

### example2

### example3
