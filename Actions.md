Actions transform the game state in different ways.

## Go Scene
* class:goscene
* [JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/actions/goscene.json)

Changes the current scene.

### Example
```
{
    class:goscene,
    name:menuscene
}
```

## Transform
* class:transform
* [JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/actions/transform.json)

Applies a transformation the owner scene element on a given time. This actions can be used to move, scale or rotate a scene element, or to change its color.

## Spin
* class:spin
* [JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/actions/spin.json)

Spins (rotates 360º) a number of times a scene element on a given time.

## Video
* class: video
* [JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/actions/video.json)

Shows a full screen video.

## Change Renderer
* class: changerenderer
* [JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/actions/changerenderer.json)

Changes the renderer of the scene element this action is attached to.
It admits two parameters:

1) **setInitialRenderer**
   If set to true, this action will restore the initial renderer this element had, even if it was null. In that case, the newRenderer param is omitted.
   The default value is true.

2) **newRenderer**
   Any of the [renderers](https://github.com/e-ucm/ead/wiki/Renderers) currently being supported in ead2. If setInitialRenderer is set to false, this renderer will be set up for this scene element.

You can see how it works by running the [techdemo](https://github.com/e-ucm/ead/blob/master/engine/desktop/src/test/java/es/eucm/ead/engine/demos/EngineTechDemo.java)
