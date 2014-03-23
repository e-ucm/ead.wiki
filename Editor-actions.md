An editor action encapsulates an editor task which can be invoked from different contexts. For example, "undo", "redo", "save as", "open" and "run" will all be actions. Notice that the some actions may require additional input from the user before actually doing much; for instance, "save as" will likely pop up a dialog before saving anything.

Actions are the only first line of interaction, exposing editor APIs to the GUI user. They delegate all the actual heavy lifting to the actual editor APIs.

All actions extend [EditorAction](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/EditorAction.java?source=cc), and must implement `void perform(Object... args);`, which contains the code to execute the action. Each action can accept an undetermined number of arguments.

All actions invocations must be done through the controller, using the method [Controller#action(String, Object...)](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/Controller.java?source=cc#L303), where the first argument is the name of the action and the second is an array with arguments for the action.

Actions can be serialized, and a stack of SerializedActions is kept on memory. See [this article](https://github.com/e-ucm/ead/wiki/Action-serialization) for more details.

You can see the full list of actions in the [package actions](https://github.com/e-ucm/ead/tree/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions). However, here you have the list grouped logically:

# Game project properties
* [Change the title of the game](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/ChangeProjectTitle.java)

# Project management 
* [Delete a project from disk](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/DeleteProject.java) - used in mockup only
* [Create a new project](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/NewGame.java)
* [Load a project from disk](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/OpenGame.java)
* [Save the project to disk](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/Save.java). When this action is invoked, all json files are deleted from the game project and they are saved clean afterwards.

# Scenes
* [Add a new scene](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/AddScene.java). Adds a blank scene to the list and opens it for edition (see [change the scene edited](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/EditScene.java)).
* [Delete a scene](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/DeleteScene.java).
* [Set the initial scene](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/ChangeInitialScene.java). This is the scene the game starts with. On the editor, it is currently marked with an orange "1".
* [Edit contents of a scene note](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/ChangeSceneNote.java). Currently only used in mockup. Edit the contents of the note attached to a scene.
* [Rename a scene](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/RenameScene.java). Edits the "name" of a scene, which is not its id, but a simple String the editor uses for a user-friendly presentation. Has no actual effect in the game whatsoever.
* [Reorder scenes in the list](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/ReorderScenes.java). Changes the order in which the scenes are presented in the editor. Has no effect in how scenes actually appear on the game.

# Scene elements
* [Add a scene element to a scene](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/AddSceneElement.java)
* [Delete scene element](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/RemoveFromScene.java)
* [Place the scene element in a different location](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/Move.java). Changes the x,y transformation of the scene element in the scene.
* [Rotate a scene element](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/Rotate.java)
* [Scale a scene element](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/Scale.java)
* [Change the internal coordinates origin for this scene element](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/MoveOrigin.java). The "origin" is the point used as a reference for transformations of the scene element (e.g. rotation).

# Edit operations
* [Copy](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/Copy.java)
* [Cut](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/Cut.java)
* [Paste](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/Paste.java)
* [Undo](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/Undo.java)
* [Redo](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/Redo.java)

# UI and application operations
* [Change the language of the editor UI](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/ChangeLanguage.java)
* [Change the UI skin](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/ChangeSkin.java)
* [Exit the application](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/Exit.java)

# System operations
These actions are not user-triggered but automatically generated by the system. 

* [Choosing a file](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/ChooseFile.java). It is created every time the user is requested to select a file (for example, when [Open Game](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/OpenGame.java) or [Export Game]() are invoked).
* [Choose a folder](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/ChooseFolder.java). Similar to the previous one, but for folder selection.
* [Changes the current view](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/ChangeView.java). This type of action is not user-triggered, it is just created every time the current view changes (see more details on Views [here](https://github.com/e-ucm/ead/wiki/Views-and-Dialogs)).
* [Show a dialog](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/ShowDialog.java)
* [Show view](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/ShowView.java). Don't know the difference between this and ChangeView.
* [Change a user preference](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/ChangePreference.java).
* [Change the scene being edited](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/EditScene.java)
* [Update recents](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/UpdateRecents.java)
