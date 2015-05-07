The game was written in Java and divided up into classes. To read a bit about each individual class, click its name on the list.

1.   [GameWindow]
2.   [Entity]
3.   [Asteroid]
4.   [Bullet]
5.   [Ship]

[GameWindow]: #gamewindow
[Entity]: #entity
[Asteroid]: #asteroid
[Bullet]: #bullet
[Ship]: #ship

# Classes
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
## Bullet
## Ship