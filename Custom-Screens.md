# Custom Screens
This frame work works on a state based system where every state can update and render independently, this makes creating sections for games more manageable. For example you can separate out the Title and Credits screens in to their own objects, this allows you to keep your code clearer and more manageable.

## Making a new screen
Making a new screen is relativly simple, all you need to do is extend the 'Screen' class like so.

```Java
public class TestScreen extends Screen{}
```
You will now need to include two methods "Render" and "Update" these functions are required, you don't have to put anything in them they just need to be in the class.

```Java
public class TestScreen extends Screen{

  public void render(Graphics g){

  }

  public void update(){

  }

}
```

Simple. Thats all there is to makeing a new screen you can now call setScreen from your stating class or from anyother screen and pass this as a variable.
