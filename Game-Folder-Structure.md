eAdventure games follow the next folder structure:

```
|-game.json
|-scenes
      |- onescene.json
      |- anotherscene.json
      |- ...
|-atlas
      |- onescene.atlas
      |- onescene.png
      |- ...
|-images
      |- bg.png
      |- ...
```
**NOTE:** All json files can follow a simplified json notation with no double quotes.

`game.json` contains a [Game](https://github.com/e-ucm/ead/blob/master/schema/src/main/java/es/eucm/ead/schema/game/Game.java), following the [Game JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/game/game.json).

The folder `scenes` contains all the [Scene](https://github.com/e-ucm/ead/blob/master/schema/src/main/java/es/eucm/ead/schema/actors/Scene.java)s of the game, defined according the [Scene JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/actors/scene.json).



