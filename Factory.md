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