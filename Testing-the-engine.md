We like automated tests (just like, not love). If done right, they save a lot of testing time. However, creating tests for a game engine is quite tricky since you actually need to launch the game engine in order to test things.

The class [TestGame](https://github.com/e-ucm/ead/blob/master/engine/desktop/src/test/java/es/eucm/ead/engine/application/TestGame.java) does just that: launches a no-ui version of the game engine, and let's you test things.

You can see some examples test for [the schema](https://github.com/e-ucm/ead/tree/master/engine/desktop/src/test/java/es/eucm/ead/engine/io) , or [for actions](https://github.com/e-ucm/ead/tree/master/engine/desktop/src/test/java/es/eucm/ead/engine/actions)