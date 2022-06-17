# Button

Returns a Button object. Buttons have an (x, y) position, functions that check if they are pressing or were released, and a sprite pair for these cases. Besides this, they have updating and rendering functions.

## Table of Contents

- [Paraments](#paraments)
- [Button Object](#button-object)
    - [Attributes](#attributes)
    - [Functions](#functions)
- [How to Use](#how-to-use)

## Paraments

`Button(settings) --> Button object`

- **settings:** A key-value table with the button attributes. See them in [Attributes](#attributes).

    **settings structure**
    ```
    {
        attr = value,
        attr = value,
        attr = value,
        ...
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

    **sprites structure**
    ```
    {value1, value2}
    ```
    - **value1:** The sprite ID for the case that the button is not pressed.

    - **value2:** The sprite ID for the opposite case.
<br>

- **colorKey, scale, flip, rotate, sprW, sprH:** The same paraments(from the fourth) of the [spr](https://github.com/nesbox/TIC-80/wiki/spr) function.
<br>

- **margins:** A table with the limits of the sprite. Use it when the sprite doesn't fill the canvas of the sprite editor.

    **margins structure**
    ```
    {
        side=value,
        side=value,
        side=value,
        side=value
    }
    ```
    - **side:** The margin side. It can be "top", "bottom", "left" or "right".

    - **value:** The number of pixels at the sprite editor canvas dislocated from the side. It's zero for default.
<br>

- **changeCursor:** (*Added in v0.2*) A boolean that indicates if the mouse cursor changes when it is on the button. It's true for default.
<br>

### Functions

- **isPressed:** (*Added in v0.3*) It returns true while the button is pressing.
<br>

- **isReleased:** (*Added in v0.3*) It returns true only on the frame that the button is released.
<br>

- **getWidth:** (*Added in v0.3*) It returns the button width in screen pixels.
<br>

- **getHeight:** (*Added in v0.3*) It returns the button height in screen pixels.
<br>

- **update:** It updates the button state(if it's pressing or releasing), its sprite from on this, and the mouse cursor(when it is on the button).
<br>

- **render:** It draws the button on the screen.
<br>

- **centralize:** It centralizes the button based on its current position. Use it only once time.
    
    **centralize() paraments**

    ```
    centralize([xAxis=false], [yAxis=false])
    ```
    - **xAxis:** Set it true to centralize on the x-axis.

    - **yAxis:** The same for the y-axis.

## How to Use

1. Have the function in your code. See [how to do this](https://github.com/JoaoPauloVF/Button#how-to-get-the-code) on the README.

2. After this, use it to create new button objects [setting](#paraments) the wished [attributes](#attributes) for them:
    
    ```
    --some code
    
    function Button(settings)
    --Button code
    end
    
    newButton = Button({
        x = 120, y = 50,
        sprites = {256, 257},
        scale = 3
    })
    newButton.centralize(true, true) --centralize() example

    newButton2 = Button({
        x = 20, y = 10,
        sprites = {289, 290},
        scale = 4,
        margins = {left=2, right=2}
    })

    newButton3 = Button({
        x = 200, y = 68,
        sprites = {302, 210},
        scale = 4,
        margins = {right=2, bottom=3},
        colorKey = 2, flip = 1
    })
    
    -- more code
    ```
    
3. Now, in the `TIC()`, use the update and the render function:
    ```
    --previous code
    
    newButton = Button({
        x = 120, y = 50,
        sprites = {256, 257},
        scale = 3
    })
    
    function TIC()
        newButton.update()
        newButton.render()
    end
    ```
    
4. Lastly, use if statements to associate an action to the button:
    ```
    --previous code
    function TIC()
        newButton.update()

        if newButton.isPressed() then
            -- code here
        end
        if newButton.isReleased() then
            -- code here
        end
        
        newButton.render()
    end
    ```

You can look at the [demo cartridge](https://tic80.com/play?cart=2795) for some usage examples.