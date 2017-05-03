# Pixel Rendering
Instead of using the default Java2D rendering system we can use the [FLSRenderer](https://github.com/Fire-Leaf-Studios/FLS-Framework/blob/master/Engine/src/fls/engine/main/util/Renderer.java) to draw indevidual pixels to the screen.
## Setup
First of we need to tell the frame work that we want to you a custom image to draw to.
In your main class before you set a screen insert this.
`useCustomBufferedImage(width,height,alpha)`
##### Caution
I would recomend you find a different framework if you intent to have a width greater than 600, while the framework is capable of rendering this it will struggle once a lot of things that to happen on the screen.

## Now for drawing
In your screen class you will need to insert a `postInit` function if one dosn't already exist. You will also need to create a `Renderer` object in here and not in a screen constructor as it will throw a null pointer exception.
```Java
Renderer r;
public void postInit(){
    r = new Renderer(this.game.image);
}
```
Now you can go to your render method and start drawing pixels.
```Java
r.setPixel(10, 10, 0xFFFFFF);
```
This will set the pixel at 10, 10 to the value of #FFFFFF which is white. if your not to comfortable with using hex values in that section you type the same thing like this.

```Java
r.setPixel(10, 10, r.makeRGB(255,255,255));
```