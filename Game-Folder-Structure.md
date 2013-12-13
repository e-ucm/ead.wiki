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
|-subgames
      |- subgame1
           |- subgame1.json
           |- scenes
           |- atlas
           |- images
           |- subgames
      |- subgame2
          ...
```
**NOTE:** All json files **(can o must? Revisar)** can follow a simplified json notation with no double quotes.

`game.json` contains a [Game](https://github.com/e-ucm/ead/blob/master/schema/src/main/java/es/eucm/ead/schema/game/Game.java), following the [Game JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/game/game.json).

The folder `scenes` contains all the [Scene](https://github.com/e-ucm/ead/blob/master/schema/src/main/java/es/eucm/ead/schema/actors/Scene.java)s of the game, defined according the [Scene JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/actors/scene.json).

This specification supports recursion as well. Under the 'subgames' folder there can also be other games stored each one in a separate subfolder following the same scheme. This allows reusing game pieces across games.

_NOTE: The recursive specification of games through subgames is not implemented yet._