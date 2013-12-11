eAdventure use the normal slash convention for file paths (`/`). When dealing with Windows paths, all backslashes (`\`) are automatically converted to normal slashes.

We define three types of paths, according to their location:

* **Absolute paths**: Files situated anywhere in the hard drive. eAdventure interpret as absolute paths those starting with `/` or `X:/`, being `X` any letter to define a volume in Windows.

* **Game project paths**: Each game project is stored in a [folders structure](https://github.com/e-ucm/ead/wiki/Game-Folder-Structure). We can access game files using a path that no starts with `/` or `X:`. The final path will be the result of concatenating the game project path and the given path. E.g., if the game folder is in `/home/anserran/mygame` and I ask for the file `game.json`, I'll obtain a file resolver pointing to `/home/anserran/mygame/game.json`. As fallback, **if the file doesn't exist, is treated as an internal path**. If the game path starts with `@`, path will be treated as internal instead of absolute. For example, if game path is set to `@mygame` and I ask for the file `game.json`, the file resolver will return a file handle pointing to the internal file `mygame/game.json` (imitating a ClassLoader.getResource() in Java).

To access a file with any of these 3 conventions, you can use the assets object:

```java
FileHandle fh = EAdEngine.assets.resolve(path);
```
