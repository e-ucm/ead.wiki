## What are engine layers?
What the game engine shows to the user is structured in **layers**. In this context a layer is just a way to "make things appear" following a specified order, as to control the Z position of elements by groups.

This is typical in games. Most games usually render stuff on top of the virtual world, like a [HUD](http://en.wikipedia.org/wiki/HUD_(video_gaming)), text, etc.

Currently, the eAdventure game engine supports four layers:

1. **HUD**. It is rendered on top of everything, all the time. It is meant to store the part of the HUD that never changes.
2. **SCENE**. It is not meant to host any element, just a couple of sublayers:
2. 
  1. **SCENE_HUD**. Meant to host pieces of the HUD that may change depending on the scene. That sort of flexibility is interesting, but most of the games won't need to make use of it.
  2. **SCENE_CONTENT**. To host all elements (entities) that the current scene comprises. By default, when a new entity is loaded and added to the game, it is put into this layer. This one is rendererd behind the other three. 

## Implementation
[GameLayers](https://github.com/e-ucm/ead/blob/master/engine/core/src/main/java/es/eucm/ead/engine/GameLayers.java) is the class that hosts most of the logic for the layers. It extends [libgdx's WidgetGroup](http://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/scenes/scene2d/ui/WidgetGroup.html) and it is the root element in the engine view hierarchy.

**GameLayers** treats each layer as a **"special entity"**. They are special because they are not actually added to the game engine, so they cannot be removed by accident. Each layer is created and added to its parent layer (e.g. scene_content) or directly to GameLayers:

```
GameLayers (root view)
|
|------------------------
|                       |
HUD.group              SCENE.group
                        |
                        |--------------------
                        |                   |
                      SCENE_HUD.group     SCENE_CONTENT.group
                                            |
                                            |--------|--------|---------|......|
                                            E1.group E2.group E3.group         EN.group
```