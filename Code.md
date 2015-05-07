[Home] > [Game code]
[Home]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Home
[Game code]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Code

## Contents
1.   [GameWindow]
2.   [Entity]
3.   [Asteroid]
  * [Setup()]
  * [Asteroid()]
  * [Direction]
4.   [Bullet]
5.   [Ship]
  * [Ship()]
  * [Controls]
6.   [Misc]
  * [Wrapper]
  * [Collision Detection]

[GameWindow]: #gamewindow
[Entity]: #entity
[Asteroid]: #asteroid
[Setup()]: #setup
[Asteroid()]: #asteroid-1
[Direction]: #direction
[Bullet]: #bullet
[Ship]: #ship
[Ship()]: #ship-1
[Controls]: #controls
[Misc]: #misc
[Wrapper]: #wrapper
[Collision Detection]: #collision-detection

# The code
The game was written in Java and divided up into classes. To read a bit about each individual class, click its name on the list.

## GameWindow
The GameWindow class is where everything is initialized, essentially the "game window" as the name indicates.

## Entity
The Entity class is used primarily as a way to define Vectors and floats that are used in relation to the movement of all objects in the game itself. It is also used to define the default scale of each object. It is used for nothing else.
```java
protected Vector2f pos = new Vector2f(0,0);
protected Vector2f vel = new Vector2f(0,0);
protected Image image = null;
protected float rotation = 0;
protected float scale = 1.0f;
```
This was done so that we would not have to define them in each and every class.
## Asteroid
The asteroid class is where the parameters of the asteroid is defined.
```java
public class Asteroid extends Entity {
	
	public float dx, dy;
	public int dir;
	public float size;
	Image asteroid = new Image("data/asteroids.png");
	Image asteroidSmall = new Image("data/asteroids.png");
	public boolean active = true;
	
	Random random = new Random();
```
We start by declaring the variables for use specifically in creation of the asteroids. These are used in relation to every instance of an asteroid. This was done so that the values could be randomized for every instance of one created.
### Setup()
```java
private void Setup() throws SlickException
{ 
	// Generate random numbers to determine speed
	dx = random.nextInt(5);
	dy = random.nextInt(5);
				
	// Generate a random number to determine direction
	dir = random.nextInt(3);
}
```
Here we define the movement, and direction of an asteroid. The reason this was put in their own function is so that we only have one way of randomizing it, and could easily change it for all of the asteroids in the game.
### Asteroid()
```java
public Asteroid() throws SlickException
{
	// Initialize asteroid graphics, and determine starting position
	pos.y = random.nextInt(GameWindow.height);
	pos.x = random.nextInt(GameWindow.width);
	image = asteroid;
	Setup();
}
```
This is the function for the big asteroids. We start by randomizing the X and Y coordinates of the asteroid itself, we then declare the graphics for it and finally fetch the movement as defined in the Setup() function.
### Direction
```java
public void update(GameContainer container, int delta)
{
	// Check for the direction of the asteroid, then apply the movement to it
	if (dir == 0)
	{
		pos.x += dx;
		pos.y += dy;
	} else if (dir == 1)
	{
		pos.x -= dx;
		pos.y -= dy;
	} else if (dir == 2)
	{
		pos.x -= dx;
		pos.y += dy;
	} else if (dir == 3) {
		pos.x += dx;
		pos.y -= dy;	
	}

[...]
}
```
This part of the code determines what direction the asteroid will be moving in by running several if statements. The value of 'dir' is randomized at the creation of the asteroid. This was a quick and easy way to code direction.
## Bullet
## Ship
The ship class is where the parameters, and the player input, of the ship is defined.
```java
public class Ship extends Entity {

	public static Input input = null;
	Image ship = new Image("data/ship3.png");
	private double rotAmt = 0.3;
	public float accelForce = (float) 0.0055;
	public double forceX, forceY;
```
As with the asteroid class, we start by declaring the variables for use specifically in creation of the ship. We define the variables used in relation to the ship's movement, and set up the input that is used for the controls of the ship.
### Ship()
```java
public Ship() throws SlickException
{
	// Load image, and subtract the image height/width from the ship's positioning
	image = ship;
	input = new Input(0);
	pos.y = (GameWindow.width / 2) - image.getWidth() / 2;
	pos.x = (GameWindow.height / 2) - image.getHeight() / 4;
}
```
In the Ship() function we declare the starting coordinates for the ship, as well as define the graphics for it and set up the input. We decided to set the starting coordinates at the center of the screen as that is also how it's defined in the original Asteroids game.
### Controls
```java
if(input.isKeyDown(Input.KEY_A))
{
	rotation -= rotAmt * delta;
	image.rotate((float)(-rotAmt * delta));
}
	
if(input.isKeyDown(Input.KEY_D))
{
	rotation += rotAmt * delta;
	image.rotate((float) (rotAmt * delta));
}
		
if(input.isKeyDown(Input.KEY_W))
{	
	forceY = (accelForce * delta) * Math.sin(Math.toRadians(rotation));
	forceX = (accelForce * delta) * Math.cos(Math.toRadians(rotation));
			
	vel.x += (float)forceX;
	vel.y += (float)forceY;
}
		
	// Apply movement to the ship
	pos.x += vel.x;
	pos.y += vel.y;
		
	// Apply velocity decay
	vel.x *= 0.98;
	vel.y *= 0.98;
```
Here we define the ship's controls. The A and D keys are used to rotate the ship. In order for us to spawn the bullet in the correct position while playing it was important that we rotate the actual image so that we could just easily have the bullet spawn in front of the image.

Finally the W key controls the forward momentum. The ship in the original Asteroids still moves a bit when the key is no longer pressed so we emulated the same effect in our version. To do this we applied the movement to the position variables all the time, and then at the same time also had a decay applied to the position. This is so that the ship doesn't stop abruptly when the player stops holding the W key.
## Misc.
These are misc. parts of the game's code. Some of these are put into each individual class to make the function work.
### Wrapper
```java
// Wraps height
if (0 > pos.x + image.getHeight())
{
	pos.x = GameWindow.height;
} else if (pos.x > GameWindow.height)
{
	pos.x = -image.getHeight();
}
	   
// Wraps width
if (0 > pos.y + image.getWidth())
{
	pos.y = GameWindow.width;
} else if (pos.y > GameWindow.width)
{
	pos.y = -image.getWidth();
}
```
This is the wrapper code. Initially we wanted to put the wrapper in the entity class, but had trouble getting it to work so it was just put into each individual class.
### Collision Detection
```java
Rectangle getCollisionBox(Image sprite, int offsetX, int offsetY, int offsetWidth, int offsetHeight)
{
	return new Rectangle((int)pos.x + offsetX, (int)pos.y + offsetY, sprite.getWidth() + offsetWidth, sprite.getHeight() + offsetHeight); 
}
```
This function is used to create the collision detection. Every class that requires collision detection has this appended to it and is then called and defined in the GameWindow class.