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
	public LinkedList<Asteroid> asteroids;
	
	public boolean numAst = true;
	
	public static int height = 1280; //height of the screen
	public static int width = 1280; // width of the screen
	
	Image life;
	int lifes = 3;
	int score = 0;
```

We start by declaring the ship, asteroid, and bullet classes as objects. This is so we can spawn them in the game via the GameWindow. Secondly, the height and width of the game itself is defined, and finally we define the elements required for the GUI such as the lives and score.

### Render

```java
public void render(GameContainer gc, Graphics g) throws SlickException
{
	//render the lifes
	if(lifes == 3)
		life.draw(300,300);
	if(lifes >=2)
		life.draw(200,300);
	if(lifes>=1)
		life.draw(100,300);
				
	//render the ship
	ship.render();

	//string output for score
	g.drawString("score: " + score, 990, 300);
		
	//render the asteroids (since asteroids is a list, a for loop is created)
	for( Asteroid a: asteroids)
	{
		a.render();
	}
		
	//render the bullets (since bullets is a list, a for loop is created)
	for( Bullet b: bullets)
	{
		b.render();	
	}
}
```

In the render function we implement the code designed to render the objects themselves. As well as run several if statements to control the health aspect of the GUI. The bullets, and asteroids, are rendered via a for loop because both objects implemented as linked lists. This is because that way we can have more than one active at a time.

### Update

```java
public void update(GameContainer gc, int t) throws SlickException 
{		
	ship.update(gc,t);
		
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
		
	Iterator<Asteroid> j = asteroids.iterator();
	while(j.hasNext())
	{
		Asteroid a= j.next();
		if(a.isActive())
		{
			a.update(gc,t);
		} else {
			j.remove();
		}
	}
		
	//System.out.println(bullets.size());
	//if SPACE is pressed, add a new bullet to the list
	if(gc.getInput().isKeyPressed(Input.KEY_SPACE))
	{
		bullets.add(new Bullet(new Vector2f(ship.pos.x, ship.pos.y),ship.rotation));
	}
		
	// when numAst is true
	if(numAst)
	{
		// Run loop to spawn the defined number of asteroids at the start. The number is defined in the loop
		for(int index=0;index<6;index++)
		{
			asteroids.add(new Asteroid());
		}	
		numAst = false; // small trick. Otherwise the asteroids are created forever		
	}
```

In the update function we implement the code necessary for the game objects to update in the game, as well as the iterators that will allow us to spawn more bullets and asteroids in the game. When the player hits the space button, it will spawn a new bullet at the position of the ship. Finally the if statement checks when numAst is true, and if such is the case it will spawn a specific amount of asteroids as defined in the for loop.

### Collision

```java
// Collision detection between ship and asteroids
for(int y=0; y<asteroids.size();y++)
{
	// When the ship collides with an asteroid
	if(ship.getCollisionBox(asteroids.get(y)))
	{
		//System.out.println("Ship hit an asteroid");
		// Remove the asteroid and decrement the total amount of lives by one
		asteroids.remove(asteroids.get(y));
		lifes--;	
	}
}	

// When there are no lives left
if(lifes == 0)
{
	gc.exit();//Exit the game
}
```

This is the collision code that checks when an object would collide with another. Here you see an example of the collision code between an asteroid and the ship itself. When they collide the asteroid is removed, and the lifes integer is decremented by one. Should it hit 0 then the game will immediatedly end.

### Init

```java
public void init(GameContainer gc) throws SlickException
{
	gc.setShowFPS(false); // Hide the FPS
	
	// Spawn the game objects
	ship = new Ship();	
	asteroids = new LinkedList<Asteroid>();
	bullets = new LinkedList<Bullet>();
	life = new Image("data/heart.png");
}
```

Lastly, the init function is where the objects are initialized. We've also decided to hide the FPS as we felt it wasn't necessary to display all the time.