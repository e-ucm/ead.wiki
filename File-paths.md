eAdventure use the normal slash convention for file paths (`/`). When dealing with Windows paths, all backslashes (`\`) are automatically converted to normal slashes.

We define three types of paths, according to their location:

* **Absolute paths**: Files situated anywhere in the hard drive. eAdventure interpret as absolute paths those starting with `/` or `X:/`, being `X` any letter to define a volume in Windows.

* **Internal paths**: Files that belong to the eAdventure project (e.g., files defining skins, default images for the engine, etc.). All these files are stored in the [assets folder](https://github.com/e-ucm/ead/tree/master/assets). To refer to them, use as prefix `@` in the path. E.g., `@bindings.json` will refer to the file [bindings.json](https://github.com/e-ucm/ead/blob/master/assets/bindings.json) in the assets folder. It is important to note that the file resolver **always treat if first as a game project path** (see below), and if the file doesn't exist, then it look into the files in assets. This mechanism allows overriding default assets in the engine (skins, images, configuration files...)

* **Game project paths**: Each game project is stored in a [folders structure](https://github.com/e-ucm/ead/wiki/Game-Folder-Structure). We can access game files using a path that no starts with `@`, `/` or `X:`. The final path will be the result of concatenating the game project path and the given path. E.g., if the game folder is in `/home/anserran/mygame` and I ask for the file `game.json`, I'll obtain a file resolver pointing to `/home/anserran/mygame/game.json`. As fallback, **if the file doesn't exist, is treated as an internal path**.

To access a file with any of these 3 conventions, you can use the assets object:

```java
FileHandle fh = EAdEngine.assets.resolve(path);
```
