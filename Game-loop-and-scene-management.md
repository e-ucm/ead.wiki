Scenes can be accessed through the [GameLoop object](https://github.com/e-ucm/ead/blob/master/engine/core/src/main/java/es/eucm/ead/engine/GameLoop.java). 

The `GameLoop`object represents the main controller of the game engine. It is injected to every [EngineObject](https://github.com/e-ucm/ead/blob/master/engine/core/src/main/java/es/eucm/ead/engine/EngineObject.java) instantiated by the [Assets factory](https://github.com/e-ucm/ead/blob/master/engine/core/src/main/java/es/eucm/ead/engine/Assets.java) (EngineObjects should always be created through a factory, the use of "new" is discouraged).

We can access the current scene, for example, using GameLoop in any object extending EngineObject:
 
```java
gameLoop.getCurrentScene();
```