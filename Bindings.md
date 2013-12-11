Bindings are set in `bindings.json`.
 
The format for this file is:

```javascript
[package_schema_1, package_engine_1],
[SchemaClass1, EngineClass1],
[SchemaClass2, EngineClass2],
   
...
     
[package_schema_2, package_engine_2],
[SchemaClass3, EngineClass3],
```

Example:

```javascript
[es.eucm.ead.schema.actors, es.eucm.ead.engine.actors],
[SceneElement, SceneElementActor]
```

This produce a binding event (transmitted to all BindListener registered in BindLoader) relating schema class es.eucm.ead.schema.actors.SceneElement with engine class es.eucm.ead.engine.actors.SceneElementActor, and the alias "scenelement". **Alias are always the name of the class in lowercase**.

In binds, the engine part is optional. If the engine part is not specified, the bind event (method BindListener#bind(String, Class, Class) is only called the alias and the class. Example:

```javascript
[es.eucm.ead.schema.behaviors],
[Behavior]
```

This produces a bind event relating the schema class es.eucm.ead.schema.behaviors.Behavior to the alias "behavior".