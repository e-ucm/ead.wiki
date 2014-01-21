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