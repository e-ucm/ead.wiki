Editor actions (see [this page](https://github.com/e-ucm/ead/wiki/Editor-actions) for more details) can be encapsulated using the [SerializedEditorAction](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/appdata/SerializedEditorAction.java) class. The structure of this class is defined in a [json schema](https://github.com/e-ucm/ead/blob/master/build-tools/generators/src/main/resources/appdata/serializededitoraction.json) so it can be easily serialized to/from disk and/or network. The purpose of this serialized action is to support action logging for different purposes. Currently serialized actions are only used for bug reporting, but in the future it may also be used for creating macros and other stuff.

A serialized action contains the canonical name of the action launched, plus the serialized version of their arguments. There's also an extension of this class, called [TimestampedEditorAction](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/appdata/TimestampedEditorAction.java), that includes a time stamp. This is used for logging actions.

Each time a new action is created by invoking the [Controller#action(String, Object...)](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/Controller.java?source=cc#L303) method, [Actions](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/Actions.java) logs the action by pushing a new [TimestampedEditorAction](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/appdata/TimestampedEditorAction.java) into the [stack of serialized actions](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/Actions.java#L64), just before the action is actually performed.

Actions also provide [a method](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/Actions.java#L172) for retrieving a number of the actions on top of the stack, which is currently used by the [Tracker](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/Tracker.java).

## Example:
This is an example of how two TimestampedEditorActions [New Game](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/NewGame.java) and [Open Game](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/OpenGame.java) look when they are serialized to json:
```javascript
[
{
	class:es.eucm.ead.editor.control.appdata.TimestampedEditorAction,
	actionClass:es.eucm.ead.editor.control.actions.NewGame,
	arguments:[
		{
			class:java.lang.String,
			value:"A folder path"
		},
		{
			class:es.eucm.ead.schema.editor.game.EditorGame,
			editScene:scene3,
			initialScene:scene0,
			modelVersion:"1",
			appVersion:"0.9",
			sceneorder:[scene0,scene1,scene3]
		}
	],
	timestamp:"1395576753833"
},
{
	class:es.eucm.ead.editor.control.appdata.TimestampedEditorAction,
	actionClass:es.eucm.ead.editor.control.actions.OpenGame,
	arguments:[
		{
			class:java.lang.String,
			value:"A folder path"
		}
	],
	timestamp:"1395576753873"
}
]
```