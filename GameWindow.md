[Home] > [Code] > GameWindow
[Home]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Home
[Code]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Code

## Contents
1.   [GameWindow]
  * [Render]
  * [Collision]
  * [Update]
  * [Init]

[GameWindow]: #gamewindow
[Render]: #render
[Collision]: #collision
[Update]: #update
[Init]: #init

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
This is the collision code that checks when an asteroid would intersect with the ship. Here you see an example of the collision code between asteroid1 and the ship itself. ADD MORE LATER!
### Update
```java
public void update(GameContainer gc, int t) throws SlickException 
{		
	ship.update(gc,t);
		
	asteroid1.update(gc,t);
	asteroid2.update(gc,t);
	asteroid3.update(gc,t);
	asteroid4.update(gc,t);
	asteroid5.update(gc,t);
		
	Iterator<Bullet> i = bullets.iterator();
	while(i.hasNext())
	{
		Bullet b = i.next();
		if(b.isActive())
		{
			b.update(t);
		} else {
			i.remove();
		}
	}
 		
	if(gc.getInput().isKeyPressed(Input.KEY_SPACE))
	{
		bullets.add(new Bullet(new Vector2f(ship.pos.x, ship.pos.y),ship.rotation));
	}
}
```
In the update function we implement the code necessary for the game objects to update in the game, as well as the iterator that will allow us to spawn more bullets in the game when the player hits the space button.
Finally the last part of the code is the action that is executed when the space bar is pressed. It will spawn a new bullet at the position of the ship.
### Init
```java
public void init(GameContainer gc) throws SlickException
{
	gc.setShowFPS(false); // Hide the FPS
		
	ship = new Ship();	
		
	// Create asteroids
	asteroid1 = new Asteroid();
	asteroid2 = new Asteroid();
	asteroid3 = new Asteroid();
	asteroid4 = new Asteroid();
	asteroid5 = new Asteroid();
	
	bullets = new LinkedList<Bullet>();
}
```
Lastly, the init function is where the objects are initialized. We've also decided to hide the FPS as we felt it wasn't necessary to display all the time.