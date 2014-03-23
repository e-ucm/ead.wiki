Once the game creation process is complete, game authors have to face the problem of efficiently releasing and distributing the game to their end users. This is no trivial problem - it is necessary to conduct multiple operations to transform a bunch of game descriptors and resources into a single bundle that can be easily delivered and run. The eAdventure editor facilitates this task by providing game authors with features to get their games exported in compliance with different formats. These features are accessible through the `File > Export` menu.

## JAR files
A game exported as a JAR file is self-contained. This means it is a single file that contains all the code and resources needed to run the game. However, it is required for the end user to have installed a [Java JRE](https://www.java.com/es/download/) for the game to work.

### JAR structure
The jar game produced has the next internal structure:
* assets/                      A directory containing all json files describing the game and also all the images used in the game.
       * game.json              The main game descriptor, containing information like the initial scene and the dimensions of the game (width and height).
       * scenes/sceneX.json     The scenes subfolder contains all the sceneX.json files describing scenes, where X is the number of the scene starting at 0.
       * images/                Subfolder with all the png, jpeg, etc. images referenced in the scenes.

* META-INF/MANIFEST.MF         File that determines which is the main class responsible for launching the game: es.eucm.ead.engine.EngineJarGame

The rest of the contents are the code for the eAdventure and third party libraries needed to run the game.

### Exportation process
When the game is exported as a JAR game, the flow is as follows:

1. An ExportGame action is created by the UI. (`Controller.action(ExportGame.class);`)

2. The ExportGame action determines the location (i.e.) of the output jar file by asking the user. It also determines the location (i.e. path) of the engine library used for creating the output file. This is a property provided in the [release.json](https://github.com/e-ucm/ead/blob/master/build-tools/generators/src/main/resources/appdata/release.json) file. Once both locations are determined, `EditorIO.exportGameAsJar` is invoked.

3. `EditorIO.exportGameAsJar` saves the game model that is open in the editor without removing any additional editor-related information that is not strictly necessary to run the game. This lightens the resulting file a little. The game is saved to a temporal folder.

4. EditorIO copies recursively the images/ folder with the images of the game to the temporal folder. After this step, the temporal folder contains one single assets/ subfolder that contains game.json, scenes/sceneX.json and also images/.

5. EditorIO merges the contents of the temporal folder plus the contents of the engine jar file into the output file.