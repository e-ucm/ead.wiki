[Scenes](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/actors/scene.json?source=cc) are the main unit in eAdventure games. Scenes are container for [scene elements](https://github.com/e-ucm/ead/wiki/Scene-Elements) (game objects that are drawn in the screen).

A scene can be defined with the following json:

```javascript
{
    children: [
        {
          // scene element definition
        },
        ...
    ]
}
```