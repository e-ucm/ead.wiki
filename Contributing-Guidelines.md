# Conventions

## Code format and license headers

All Java files in the code are formatted using a [Eclipse formatter](https://github.com/e-ucm/ead/blob/master/build-tools/support/src/main/resources/eclipse-formatter.xml) and headed with the [eAdventure license](https://github.com/e-ucm/ead/blob/master/LICENSE.txt). You can forget about it while coding, and when everything is ready, you can execute the following in the project root:

```
mvn clean install
```

This will automatically format the code and add the license header (and will also ensure that your contribution passes the automatic testing).

## Defining constants

We define constants as static variables in **uppercase**.

```java
public static final String MY_CONSTANT = "myConstantValue"
```

## Loggers

To print log messages, we [use libgdx logging](https://github.com/libgdx/libgdx/wiki/Logging).

```java
Gdx.app.log("MyTag", "my informative message");
Gdx.app.error("MyTag", "my error message", exception);
Gdx.app.debug("MyTag", "my debug message");
```

We consider the following logging level definitions:
* serious stuff that should not be ignored: ```error``` (important file not found, load failed, ...)
* informative, low-frequency events ("game loaded") that indicate state changes should use ```info``` (```Gdx.app.log```)
* everything else: ```debug```

### Java Swing code

Although ideally the swing code will be restricted to the minimum, care must be taken to follow the Swing rules, particularly in relation to the [Swing concurrency](http://docs.oracle.com/javase/tutorial/uiswing/concurrency/index.html). As a summary, only few Swing methods can be used outside the Event Dispatcher Thread (EDT) requiring that most of the interaction (even when the UI is created) must be done in the EDT.

In order to facilitate this process Swing provides an utility class [SwingUtilities](http://docs.oracle.com/javase/7/docs/api/javax/swing/SwingUtilities.html) that provides the mechanisms (invokeAndWait and invokeLater) to facilitate the interaction with the EDT. However this utility class lacks of a simple to use mechanism to use Swing methods that return some kind of value (e.g. JComponent getX(), getY(), getWidth(), etc.). We have created a [SwingEDTUtils](https://github.com/e-ucm/ead/blob/master/engine/desktop/src/main/java/es/eucm/ead/engine/utils/SwingEDTUtils.java) that includes additional methods to facilitate interact with swing methods that return values.