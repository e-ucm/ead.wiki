An editor action encapsulates an editor task which can be invoked from different contexts. For example, "undo", "redo", "save as", "open" and "run" will all be actions. Notice that the some actions may require additional input from the user before actually doing much; for instance, "save as" will likely pop up a dialog before saving anything.

Actions are the only first line of interaction, exposing editor APIs to the GUI user. They delegate all the actual heavy lifting to the actual editor APIs.

All actions extend [EditorAction](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/EditorAction.java?source=cc), and must implement `void perform(Object... args);`, which contains the code to execute the action. Each action can accept an undetermined number of arguments.

All actions invocations must be done through the controller, using the method [Controller#action(String, Object...)](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/Controller.java?source=cc#L123), where the first argument is the name of the action and the second is an array with arguments for the action.

You can see some examples of editor actions in the [package actions](https://github.com/e-ucm/ead/tree/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions).