[Home] > [Code] > Bullet
[Home]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Home
[Code]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Code

## Contents
1.   [Bullet]
   * [Bullet()]
   * [If (active)]
   * [If (lived)]
   * [isActive()]
   * [getCollisionBox()]

[Bullet]: #bullet
[Bullet()]: #bullet-1
[If (active)]: #if-active
[If (lived)]: #if-lived
[isActive()]: #isactive
[getCollisionBox()]: #getcollisionbox

## Bullet

The bullet class is where the parameters of the bullet is defined.

```java
public class Bullet extends Entity
{		
	private Vector2f speed;
	private float shipSpeed = 10f;
	Image bullet = new Image("data/bullet.png");
 
	private boolean active = true;
	private float lived;
```

We start be declaring the various variables used for the bullet itself. These are to determine when the bullet is active, how long a bullet lasts, and the speed and position of it, as well as the graphic used.

### Bullet()

```java
public Bullet (Vector2f startPos, float rotation) throws SlickException
{
	this.pos = startPos;
		
	float x = shipSpeed * (float) (Math.cos( (double) Math.toRadians(rotation)));
	float y = shipSpeed * (float) (Math.sin( (double) Math.toRadians(rotation)));
	this.speed = new Vector2f(x, y);
	//System.out.println("bullet rotation: " + rotation);
	image = bullet;
}
```

In the Bullet() function we declare the starting coordinates for the bullet, and the speed and trajectory of it. We also declare the graphic for it. The bullet is designed to spawn immediately in front of the ship, and then shoot forward in that direction.

### If (active)

```java
if(active)
{
	pos.add(speed);	
	lived += t;
}
```

This is a simple if statement to check when the bullet itself is active. When such is the case, it will add the speed to bullet so that it'll have movement, and at the same time it will start the internal timer. This timer is used to determine how long the bullet should remain active for. 

### If (lived)

```java
if(lived >= 2000)
{
	active  = false;
}
```

Building upon the previous if statement, this one toggles off the bullet when the internal timer for the bullet has reached the designated value.

### Render

```java
public void render() throws SlickException 
{
	image.draw(pos.getX(), pos.getY());
}
```

This is an extension of the two previous if statements. When the bullet is active, it will render.

### isActive()

```java
public boolean isActive()
{
	return active;
}
```

Returns active for when the bullet is, as explained in the previous snippets of code, active.

### getCollisionBox

```java
// Collider method. Returns true if bullet collides with the asteroid
boolean getCollisionBox(Asteroid other)
{
	return (this.pos.x - this.image.getWidth()/2 < other.pos.x + other.image.getWidth()/2) &&
	(other.pos.x - other.image.getWidth()/2 < this.pos.x + this.image.getWidth()/2) &&
	(this.pos.y - this.image.getHeight()/2< other.pos.y + other.image.getHeight()/2) &&
	(other.pos.y - other.image.getHeight()/2 < this.pos.y + this.image.getHeight()/2);
}
```

This is the getter for the collision box of the bullet class. It will return the values for the collision code.