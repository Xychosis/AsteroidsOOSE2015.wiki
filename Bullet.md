[Home] > [Code] > Bullet
[Home]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Home
[Code]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Code

## Contents
1.   [Bullet]
   * [Bullet()]

[Bullet]: #bullet
[Bullet()]: #bullet-1

## Bullet
The bullet class is where the parameters of the bullet is defined.
```java
public class Bullet extends Entity
{		
	private Vector2f pos;
	private Vector2f speed;
	private float shipSpeed = 10f;
	Image bullet = new Image("data/bullet.png");
 
	private boolean active = true;
	private float lived;
```
We start be declaring the various variables used for the bullet itself. These are to determine when the bullet is active, how long a bullet lasts, and the speed and position of it.
### Bullet()
```java
public Bullet (Vector2f startPos, float rotation) throws SlickException
{
	this.pos = startPos;
		
	float x = shipSpeed * (float) (Math.cos( (double) Math.toRadians(rotation)));
	float y = shipSpeed * (float) (Math.sin( (double) Math.toRadians(rotation)));
	this.speed = new Vector2f(x, y);

	image = bullet;
}
```
Text
### If (active)
```java
if(active)
{
	pos.add(speed);
			
	lived += t;
}
```