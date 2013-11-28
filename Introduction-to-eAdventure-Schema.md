# Introduction
eAdventure games are defined using several types of elements. A game is a set of [scenes](https://github.com/e-ucm/ead/blob/master/schema/src/main/java/es/eucm/ead/schema/actors/Scene.java?source=cc) the player explores.

Each scene is compound of [scene elements](https://github.com/e-ucm/ead/blob/master/schema/src/main/java/es/eucm/ead/schema/actors/SceneElement.java?source=cc). These are the game objects present in the scene. A scene element can be a background, a character, an item... Scene elements have an initial 2D [transformation](https://github.com/e-ucm/ead/blob/master/schema/src/main/java/es/eucm/ead/schema/components/Transformation.java?source=cc) that sets its position, scale, rotation and color in the scene. 

The scene element's representation in the scene (an image, an animation...) is set through its [renderer](https://github.com/e-ucm/ead/wiki/_new?wiki[name]=Renderers).

Scene elements also contains a list of [actions](https://github.com/e-ucm/ead/wiki/Actions). These actions represent effects we want to perform over the scene element or over the game state once the parent scene of the scene element is loaded. For example, if we add a [Spin](https://github.com/e-ucm/ead/blob/master/schema/src/main/java/es/eucm/ead/schema/actions/Spin.java?source=cc) action to a scene element, the game object will make a spin when the scene begins.

All scene elements contains a list of [behaviors](https://github.com/e-ucm/ead/wiki/Behaviors), defining which [actions](https://github.com/e-ucm/ead/wiki/Actions) are launched when the scene element receives an input event (touch down, mouse moved...).

# An example
To define a game, we need to define the [Game Folder Structure](https://github.com/e-ucm/ead/wiki/Game-Folder-Structure).

**NOTE:** For all json files, we use the simplified json notation with no double quotes, which is parseable by eAdventure json reader.


```
{
   
}
```

 

