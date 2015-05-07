[Home] > [Code]
[Home]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Home
[Code]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Code

## Contents
1.   [GameWindow]
2.   [Entity]
3.   [Asteroid]
4.   [Bullet]
5.   [Ship]
6.   [Misc]
  * [Wrapper]
  * [Collision Detection]

[GameWindow]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/GameWindow
[Entity]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Entity
[Asteroid]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Asteroid
[Bullet]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Bullet
[Ship]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Ship
[Misc]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Misc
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
## Bullet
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