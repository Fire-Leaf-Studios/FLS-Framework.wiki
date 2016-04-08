# Using input
Input can be used in all states simply by accessing it via.
```Java
this.game.input
```

With that you can check is keys are pressed or held, get the mouses current position on screen even check if a controller has a a specific button pressed.

## Keys
There are a couple of pre-defined keys with in the Input class these are:
 * w
 * a
 * s
 * d
 * up
 * down
 * left
 * right
 * q
 * e
 * space
 * esc
 * z
 * x
 * c
 * shift

You can check any of these keys for 2 states, "Pressed" or "Held", doing this is very simple all you need to do is call one of two functions.
```Java
this.input.isKeyPressed(this.input.space)// If the key was just pressed
this.input.isKeyHeld(this.input.space)// If the key is being held
```

## Mouse
The mouse has very limited functionality but gives enough to perform basic functions. The mouse is broken down in to 3 sections.

* Left Mouse Button (LMB)
* Right Mouse Button (RMB)
* Mouse Position (MP)


### Buttons
You can find out if either of the mouse buttons can be accessed by calling.

```Java
this.input.leftMouseButton;
this.input.rightMouseButton;
```
Now with those you can check if they are being clicked or held like so.

```Java
this.input.leftMouseButton.isHeld() // Returns true if the mouse if being held down
this.input.rightMouseButton.clicked // Is true if it was just clicked
```

### Position
Finding the postion of the mouse on screen is really straight forward, all you need to do is call.

```Java
this.input.mouse.getX() // For the x position
this.input.mouse.getY() // For the y position
```

Now you can do what ever you want with the mouses position.

## Controller

> I'll get to this eventually
