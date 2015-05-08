[Home] > [Code] > Asteroid
[Home]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Home
[Code]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Code

## Contents
1.   [Asteroid]
  * [Setup()]
  * [Asteroid()]
  * [Direction]
  * [isActive()]

[Asteroid]: #asteroid
[Setup()]: #setup
[Asteroid()]: #asteroid-1
[Direction]: #direction
[isActive()]: #isactive

## Asteroid

The asteroid class is where the parameters of the asteroid is defined.

```java
public class Asteroid extends Entity {
	
	public float dx, dy;
	public int dir;
	public float size;
	Image asteroid = new Image("data/asteroid-2.png");
	public boolean active = true;
	
	Random random = new Random();
```

We start by declaring the variables for use specifically in creation of the asteroids. These are used in relation to every instance of an asteroid. This was done so that the values could be randomized for every instance of one created. Finally a boolean is declared and set to true by default. This is used as a way to determine when the asteroid object should be rendered or not.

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

This is the function for the asteroids. We start by randomizing the X and Y coordinates of the asteroid itself, we then declare the graphics for it and finally fetch the movement as defined in the Setup() function.

### Direction

```java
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
```

This part of the code determines what direction the asteroid will be moving in by running several if statements. The value of 'dir' is randomized at the creation of the asteroid. This was a quick and easy way to code direction.

### isActive()

```java
public boolean isActive()
{
	return active;
}
```

Returns active for when the bullet is, as explained in the previous snippets of code, active.