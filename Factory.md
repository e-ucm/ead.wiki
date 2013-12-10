Factory converts schema objects into engine objects.

Relation between schema objects and engine objects are defined into config file `binds.json`, which have the following format:

```javascript
[
    [es.eucm.ead.schema.actors, es.eucm.ead.engine.actors],
    [SceneElement, SceneElementActor],
    [Scene, SceneActor],

    [es.eucm.ead.schema.renderers, es.eucm.ead.engine.renderers],
    [AtlasImage, AtlasImageRenderer],
    [Image, ImageRenderer],

    [es.eucm.ead.schema.actions, es.eucm.ead.engine.actions],
    [Transform, TransformAction],
    [GoScene, GoSceneAction],

    [es.eucm.ead.schema.behaviors],
    [Behavior],
    [Touch]
]
```

All engine elements must implement [Engine Object](https://github.com/e-ucm/ead/blob/master/engine/core/src/main/java/es/eucm/ead/engine/EngineObject.java?source=cc). To obtain the engine element representing a schema object, you can use:

```java
EngineObject engineObject = Engine.factory.get(schemaObject);
```

Inside the get, the factory calls:

```java
engineObject.setSchema(schemaObject);
```
This method only sets the schema object represented by the engine object, and might or might not call the `initialize` method.

The `initialize` method should be used to build the engine object form the schema object.