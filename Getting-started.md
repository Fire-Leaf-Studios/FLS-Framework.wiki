To start using the 2D Box Engine you will need to have the following things
* The engine jar
* Java 1.6 or above
* JInput natives [from here](http://ci.newdawnsoftware.com/job/JInput/2841/artifact/dist/*zip*/dist.zip)

now you need the add the jar to your project:

right click your project and select properties(alt+enter)

select "Java Build Path" --> "Add External JARs". now select the jar file and click open.

once you have all of those things you can continue
***
## Actual code



The most important thing to do now is to create a class
and extend Init like so.

```Java
public class X extends Init{


}
```

Now that you have done that, you can start to create the kind of project your after.

```Java

public class X extends Init{
  public X(){
    super("Window title", Window width, Window height);
    start();
  }
}
 ```

 The 'super' that we called will handle all of the window creation and naming for us.
 Then we have the start function this can be called at the end of all of this initialisation or in the 'main' function wherever suites you best.

 With all of that in place there is just one thing left to do create the 'main' function.

 ```Java
public static void main(String[]  args){
  X x = new X();
}
 ```

 Tada. If you run this now you should just get a small splash screen stating the current version of the frame work and then a black screen stating "You need to set a screen before this will work", this is something that we will cover later but at the moment you have enough to read everything else.
