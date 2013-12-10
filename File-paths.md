eAdventure use the normal slash convention for files (`/`). When dealing with Windows files, all backslashes (`\`) are automatically converted to normal slashes.

We define three types of files, according to their location:

* **Absolute files**: Files situated anywhere in your hard drive that are only accessed with the given path. eAdventure interpret as absolute files those whose paths start with `/` or `X:/`, being `X` any letter to define a volume in Windows.

* **Internal files**: Those files belonging to eAdventure project (e.g., files defining default skins, default images for the engine, etc.). All these files are stored in the [assets folder](https://github.com/e-ucm/ead/tree/master/assets). To refer to them, use as prefix `@`. E.g., `@binds.json` will refer to the file [binds.json](https://github.com/e-ucm/ead/blob/master/assets/binds.json) in the assets folder.

* **Game files**: Each game project is stored in a [folders structure](https://github.com/e-ucm/ead/wiki/Game-Folder-Structure). We can access game files using a path that no starts with `@`, `/` or `X:`. The final path will be the result of concatenating the game folder path and the given path. E.g., if the game folder is in `/home/anserran/mygame` and I ask for the file `game.json`, I'll obtain a file resolver pointing to `/home/anserran/mygame/game.json`.

To access a file with any of these 3 conventions, you can use the assets object:

```java
FileHandle fh = EAdEngine.assets.resolve(path);
```
