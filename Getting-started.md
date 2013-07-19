To start using the 2D Box Engine you will need to have the following things
* The engine jar
* Java 1.6 or above
 and an IDE

now you need the add the jar to your project:

right click your project and select properties(alt+enter)

select "Java Build Path" --> "Add External JARs". now select the jar file and click open.

once you have all of those things you can continue
***
## Actual code



The most important thing to do now is to create a class
and extend Init like so

`    public class X extends Init`


and you will also need to create a main method

     public static void main(String[] args) {
        X game = new X();
        JFrame frame = new JFrame(game.title);
        frame.add(game);
        frame.pack();
        frame.setDefaultCloseOperation(3);
        frame.setVisible(true);
        frame.setLocationRelativeTo(null);

        game.start();
    }

Upon running the current code, you should see a window appear like so