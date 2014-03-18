You can add new functionalitites to the eAdventure Schema in two different ways: creating a wrapper around some existing functionality, or creating a totally new functionality.

Either way, you need to create a new JSON Schema file in the [schema package](https://github.com/e-ucm/ead/tree/master/schema/src/main/resources).

To regenerate all the Java model associated with the schema, you need to use maven:

```
mvn clean generate-sources -Pgenerate-schema -pl :schema
```

## Wrapper around some functionality

To exemplify this, we are going to take [Spin](https://github.com/e-ucm/ead/blob/master/schema/src/main/java/es/eucm/ead/schema/effects/Spin.java?source=cc) effect as example.

Spin effect is an extension of [Transform](https://github.com/e-ucm/ead/blob/master/schema/src/main/java/es/eucm/ead/schema/effects/Transform.java?source=cc).

We need to tell the [EditorConversor](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/core/conversors/EditorConversor.java) how to to transform a spin effect into a transform effect.

```java
editorConversor.setConversor(Spin.class, new SpinConversor());
```

```java
public class SpinConversor implements Conversor<Spin> {
	@Override
	public Object convert(Spin s) {
		Transform t = EAdEngine.factory.newInstance(Transform.class);
		t.setRelative(true);
		t.setDuration(s.getDuration());
		Transformation tr = EAdEngine.factory.newInstance(Transformation.class);
		tr.setScaleY(0);
		tr.setScaleX(0);
		tr.setRotation(s.getSpins() * 360);
		t.setLoop(true);
		t.setTransformation(tr);
		return t;
	}
}
```

## Creating new functionalities

Currently, there are two easy ways of extending the eAdventure Schema: adding new [effects](https://github.com/e-ucm/ead/wiki/Effects) and new [renderers](https://github.com/e-ucm/ead/wiki/Renderers).

All extensions are defined by two parts:
* **The schema part** (and the Java class auto-generated associated), defining all the attributes for the extension
* And **the engine part**, defining the dynamic behavior in the engine.

For example, for Image renderer, we have the [Image JSON schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/renderers/image.json?source=cc) (and the [Image Java Class](https://github.com/e-ucm/ead/blob/master/schema/src/main/java/es/eucm/ead/schema/renderers/Image.java?source=cc)) and the [Image Renderer](https://github.com/e-ucm/ead/blob/master/engine/core/src/main/java/es/eucm/ead/core/renderers/ImageRenderer.java?source=cc) in the engine.

NOTE: When defining the schema, bear in mind that the name of the properties cannot contain dashes (-), as these will be removed when the Java class associated is generated.

* [Creating new effects](https://github.com/e-ucm/ead/wiki/Creating-new-effects)
* [Creating new renderers](https://github.com/e-ucm/ead/wiki/Creating-new-renderers)