[Home] > [Code] > Misc
[Home]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Home
[Code]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Code

## Contents
1.   [Misc]
  * [Wrapper]
  * [Collision Detection]

[Misc]: #misc
[Wrapper]: #wrapper
[Collision Detection]: #collision-detection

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