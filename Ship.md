[Home] > [Code] > [Ship]
[Home]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Home
[Code]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Code
[Ship]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Ship

## Contents
1.   [Ship]
  * [Ship()]
  * [Controls]

[Ship]: #ship
[Ship()]: #ship-1
[Controls]: #controls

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