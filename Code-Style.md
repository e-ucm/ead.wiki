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