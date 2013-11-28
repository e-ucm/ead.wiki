Actions has as base the following [schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/actions/action.json?source=cc):
```
{
    "additionalProperties": false,
    "javaType": "es.eucm.ead.schema.actions.Action",
    "type": "object",
    "description": "Actions define elements that affects/changes the game state."
}
```

Each new action must extend this schema.
```
{
    "additionalProperties": false,
    "extends": {
        "$ref": "action.json"
    },
    "javaType": "es.eucm.ead.schema.actions.ConsoleLog",
    "properties":{
        "text": { 
            "type": "string",
            "description": "Message to log"
        }
    }
    "type": "object"
}
```
When the schema is regenerated, we'll have a new class `ConsoleLog`. We can define a `ConsoleLog` action in json like this:

```
{
     class:consolelog,
     text:"Hello world"
}
```
Now, we need to set its behavior in the engine.

All actions in the engine extends [AbstractAction](https://github.com/e-ucm/ead/blob/master/engine/core/src/main/java/es/eucm/ead/core/actions/AbstractAction.java?source=cc). This class define two abstracts methods, one for initialize the action and another to execute it.

In this case, we want that our action logs a message to the console (pretty impressive, huh?)

```java
public class ConsoleLogAction extends AbstractAction<ConsoleLog> {

        private String text;

        @Override
        public void initialize(ConsoleLog element) {
                this.text = element.getText();
        }

        @Override
        protected boolean delegate(float delta) {
                Gdx.app.log("action", text);
                // Returns true if the action has finished, false if it needs more updates to finish
                return true;
        }
}
```
