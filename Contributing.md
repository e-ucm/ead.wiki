# Conventions

## Code format and license headers

All Java files in the code are formatted using a [Eclipse formatter](https://github.com/e-ucm/ead/blob/master/eclipse-formatter.xml) and headed with the [eAdventure license](https://github.com/e-ucm/ead/blob/master/LICENSE.txt). You can forget about it while coding, and when everything is ready, you can execute the following in the project root:

```
mvn clean install
```

This will automatically format the code and add the license (and will also ensure that your contribution passes the automatic testing).

## Defining constants

We define constants as static variables in **lowercase**.

```java
public static final String myConstant = "my_constant_value"
```

## Loggers

To create log messages, we [use libgdx logging](https://github.com/libgdx/libgdx/wiki/Logging).

```java
Gdx.app.log("MyTag", "my informative message");
Gdx.app.error("MyTag", "my error message", exception);
Gdx.app.debug("MyTag", "my error message");
```