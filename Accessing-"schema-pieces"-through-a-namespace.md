# Identifying and retrieving objects through String ids using Accessor.
In eAdventure it is possible to access any object loaded in memory using a simple syntax. This is thanks to the [Accessor utility](https://github.com/e-ucm/ead/blob/master/engine/core/src/main/java/es/eucm/ead/engine/Accessor.java). This wiki page is meant to describe the utility and its usage.
## Simple example
The better way to see what Accessor does is through an example. Suppose we have classes A, B and C structured as follows:
```java
public static class A{
   private int a;
   private List<B> bs;
   public A(){}
   public void set(int a, List<B> bs){
      this.a = a;
      this.bs = bs;
   }
}

public static class B{
   int b;
   Map<String, C> cs;
   public B(){}
   public void set(int b, Map<String, C> cs){
      this.b = b;
      this.cs = cs;
   }
}

public static class C{
   int c;
   public C(){}
   public void set (int c){
     this.c=c;
   }
}
```
Then, imagine we setup some objects like this:
```java
...
// Create C object
C c1 = new C(); c1.set(3);
// Create B object
B b1 = new B();
Map<String, C> cs = new HashMap<String, C>(); cs.put("c1", c1);
b1.set(2, cs);
// Create A object
A a1 = new A();
List<B> bs = new ArrayList<B>(); bs.add(b1);
a1.set(1, bs);
```

Using **Accessor** we can access any property contained in the object hierarchy. For example, we can access the **a value** through an id like:
```"a.a"```,
which will return ```1```. Notice how the **"." is used to access properties in objects**.

Similarly, it is possible to access **b value** through an id like:
```"a.bs[0].b"```,
which will return ```2```. Notice that **[** and **]** are used to access elements in **objects of List type**.

Also, it is possible to access **value c** through id:
```"a.bs[0].cs<\"c1\">.c"```,
returning the value **3**. In this case, **<** and **>** are used to access elements placed into **Maps**.

## Purpose
**Accessor** is 
This class is meant to provide a convenient utility for accessing the model
 * through a namespace. This way, {@link Accessor} provides two convenient methods
 * {@link #resolve(String)} and {@link #resolve(Object, String)} that, given the String that represents the fully
 * qualified id of an object in the model tree, returns the value of that object.
 *
 * {@link Accessor} contains a map with the "root" objects ({@link #rootObjects}) in the hierarchy to resolve properties from.
 * This way, {@link #resolve(String)} assumes the fully qualified id provided refers to a property in one of the root objects.
 *
 * In contrast, {@link #resolve(Object, String)} does not make such assumption, as the "root object" to search from is provided as an argument.
 * 
 * All the inner logic uses introspection so this class does not need to
 * "understand" the underlying model. It just applies a simple syntax defined in

Syntax
The syntax used to represent objects in the namespace is simple. It must
	 * always start with the key for any of the root elements, like "game" or
	 * "scenes". From there, any object property can be accessed by adding a "." followed
	 * by the name of the property. If the object is assignable to a supported array type
	 * ({@link java.util.List} and {@link com.badlogic.gdx.utils.Array} currently), [int] can be used to access any of the element
	 * objects in the array. If in contrast the object is assignable to a supported map type ({@link java.util.Map}, {@link com.badlogic.gdx.utils.IntMap} and {@link com.badlogic.gdx.utils.ObjectMap} currently) any of the entries
	 * in the map can be accessed by adding <key> after the property name.

	 * Examples: <b>resolve("game.components<gamedata>.width")</b> returns the current width property
	 * of the main Game object, assuming "game" is a valid key in {@link #rootObjects} associated to a {@link ModelEntity} that has a {@link GameData} component. <br/><b>resolve("scenes<scene1>")</b> returns the
	 * ModelEntity object for scene1 (assuming a "scenes" object is present in {@link #rootObjects} with type Map<String, ModelEntity>). Assuming also the scene has at least one {@code ModelEntity} children,
	 * <b>resolve("scenes<scene1>.children[0].x")</b> would return the
	 * x property for the first child entity in scene1.