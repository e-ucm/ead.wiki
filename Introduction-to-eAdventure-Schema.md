# Introduction
eAdventure games are defined using several types of elements. Essentially, an eAdventure game is a set of [scenes](https://github.com/e-ucm/ead/blob/master/schema/src/main/java/es/eucm/ead/schema/actors/Scene.java?source=cc) the player explores.

Each scene is compound of [scene elements](https://github.com/e-ucm/ead/blob/master/schema/src/main/java/es/eucm/ead/schema/actors/SceneElement.java?source=cc). These are the game objects present in the scene. A scene element can be a background, a character, an item... Scene elements have an initial 2D [transformation](https://github.com/e-ucm/ead/blob/master/schema/src/main/java/es/eucm/ead/schema/components/Transformation.java?source=cc) that sets its position, scale, rotation and color in the scene. 

The scene element's representation in the scene (an image, an animation...) is set through its [renderer](https://github.com/e-ucm/ead/wiki/_new?wiki[name]=Renderers).

Scene elements also contains a list of [actions](https://github.com/e-ucm/ead/wiki/Actions). These actions represent effects we want to perform over the scene element or over the game state once the parent scene of the scene element is loaded. For example, if we add a [Spin](https://github.com/e-ucm/ead/blob/master/schema/src/main/java/es/eucm/ead/schema/actions/Spin.java?source=cc) action to a scene element, the game object will make a spin when the scene begins.

All scene elements contains a list of [behaviors](https://github.com/e-ucm/ead/wiki/Behaviors), defining which [actions](https://github.com/e-ucm/ead/wiki/Actions) are launched when the scene element receives an input event (touch down, mouse moved...).

All the eAdventure JSON schema is in [schema project resources](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources). Any new type of element or any modification of the existing ones must be done there. 

This schema is use to automatically generate all the eAdventure Schema Java classes ( in [es.eucm.ead.schema package](https://github.com/e-ucm/ead/blob/master/schema/src/main/java/es/eucm/ead/schema/)). As said, these classes are auto generated, in they should never be modified by hand.

# An example
To define a game, we need to define the [Game Folder Structure](https://github.com/e-ucm/ead/wiki/Game-Folder-Structure).

**NOTE:** For all json files, we use the simplified json notation with no double quotes, which is parseable by eAdventure json reader. The double quotes notation is also parseable.

We want to define a game, wit a camera view of 800x600,

`game.json`:
```
{
   width:800,
   height:600,
   initialScene:scene1
}
```

then, we define initial scene:
`scenes/scene1.json`:
```
{
  children:[
   // Scene element 1 (Background)
  {
    renderer:{
      class:image,
      uri:"images/scenebg800x600.png"
  },
  // Scene element 2 (Character)
  {		
    transformation:{
      x:295,
      y:208
    },
    renderer:{
      class:image,
      uri:"images/character.png"
    }
  }
  ]
}
```
This scene contains 2 scene elements, a background and a character. The background has no transformation, meaning that it will be positioned in 0x0, which is what we want, since the scene element renders a image (scenebg800x600) that fills all the scene. The character is situated in position x and y, and its represented by the a renderer of type image (character.png).

Now say we want to take the player to another scene when clicking on the character. For that, we need to define a behavior like this:

```
{
   input:{
     class:touch,
     event:touchDown
    },
    action:{
     class:goscene,
     name:scene2
    }
}
```

And wee need to add it to the the scene element definition, so `scene.json` will look like this:
```
{
  children:[
   // Scene element 1 (Background)
  {
    renderer:{
      class:image,
      uri:"images/scenebg800x600.png"
  },
  // Scene element 2 (Character)
  {
    behaviors:[
     // Go to scene 2 when touch down (clicked)
     {
       input:{
         class:touch,
         event:touchDown
       },
       action:{
         class:goscene,
         name:scene2
       }
      }
    ],
    transformation:{
      x:295,
      y:208
    },
    renderer:{
      class:image,
      uri:"images/character.png"
    }
  }
  ]
}
```

 

