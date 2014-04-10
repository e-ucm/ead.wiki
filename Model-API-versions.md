Each version of the model API (an extension of the game schema used by the eAdventure editor, see [Schema](https://github.com/e-ucm/ead/wiki/Introduction-to-eAdventure-Schema) for more details) is given an incremental Maven Version Number. **Latest model API number is 1.0-SNAPSHOT**. When the game editor saves the game, this version number is saved into the game.json file for cross-version compatibility.

To help developers track changes, this table associates each model API number with the version of the editor where the API was first introduced:

| Model API | eAdventure editor Version | Major changes                |
|:---------:|:-------------------------:|------------------------------|
|1.0-SNAPSHOT  |         2.0.0             | Initial version of the model |