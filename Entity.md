[Home] > [Code] > [Entity]
[Home]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Home
[Code]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Code
[Entity]: https://github.com/Xychosis/AsteroidsOOSE2015/wiki/Entity

## Contents
2.   [Entity]

[Entity]: #entity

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