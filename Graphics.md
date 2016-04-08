# Drawing to the screen

All of the rendering done with the frame work is done with Java's Graphics class (not the fastest but it works), rendering occurs in all [screens](https://github.com/h2n0/Game-Engine/wiki/Custom-Screens).

## Basics
There are a few functions inside the Art class to help you draw to the screen, for example you can draw some text.

```Java
public void render(Graphics g){
  Art.fillScreen(this.game, g, ABSColor.black);
  Art.setTextColor(ABSColor.white);
  Art.drawString("Hello github", g, 10, 10);
}
```

This simple function will make the screen completely black and then set the text color to white (so it can be read). It will then print out "Hello Github" to the screen.

## Images
You can create a simple sprite sheet like so.

```Java
BufferedImage[][] images = new SplitImage("Image location").split(pixelsX,pixelsY);
```
