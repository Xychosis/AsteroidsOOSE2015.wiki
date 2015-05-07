[Home] > [Code] > GameWindow
[Home]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Home
[Code]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Code

## Contents
1.   [GameWindow]

[GameWindow]: #gamewindow

## GameWindow
The GameWindow class is where everything is initialized, essentially the "game window" as the name indicates.
```java
public class GameWindow extends BasicGame
{	
	public Ship ship;
	public LinkedList<Bullet> bullets;
	public Bullet bullet;
	
	// Define the asteroids. Make more to correspond with the amount of asteroids that the game should have
	public Asteroid asteroid1, asteroid2, asteroid3, asteroid4, asteroid5;
	
	public static int height = 800; //height of the screen
	public static int width = 600; // width of the screen
```
We start by declaring the ship, asteroid, and bullet classes as objects. This is so we can spawn them in the game via the GameWindow. We decided to go with a simple solution for the number of asteroids that should be spawned, as it saved us some time working on a more complex way of spawning them.
Finally the height and width of the game itself is defined.
### Render
```java
public void render(GameContainer gc, Graphics g) throws SlickException
{
	//render the ship, bullet and asteroids
	ship.render();
		
	asteroid1.render();
	asteroid2.render();
	asteroid3.render();
	asteroid4.render();
	asteroid5.render();
			
	//since bullets is a list, a for loop is created
	for( Bullet b: bullets)
	{
		b.render();	
	}
```
In the render function we implement the code designed to render the objects themselves. The bullets are rendered via a for loop because the bullets themselves are implemented as a linked list. This is because that way we can have more than one bullet active at a time.
### Collision
```java
if (asteroid1.getCollisionBox(asteroid1.image,10,10,asteroid1.image.getWidth()-20,asteroid1.image.getHeight()-20).intersects(ship.getCollisionBox(ship.image,20,20,ship.image.getWidth()-25,ship.image.getHeight()-25)))
{		
	asteroid1.active = false;
}
```
This is the collision code that checks when an asteroid would intersect with the ship. <add more later>