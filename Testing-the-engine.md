We like automated tests (just like, not love). If done right, they save a lot of testing time. However, creating tests for a game engine is quite tricky since you actually need to launch the game engine in order to test things.

The class [MockGame](https://github.com/e-ucm/ead/blob/master/engine/core/src/test/java/es/eucm/ead/engine/mock/MockGame.java) does just that: launches a no-ui version of the game engine, and let's you test things.

If you are about to start writing your own tests, the best you can do is to see some test examples:
* [For the schema](https://github.com/e-ucm/ead/tree/master/engine/desktop/src/test/java/es/eucm/ead/engine/io)
* [For actions](https://github.com/e-ucm/ead/tree/master/engine/desktop/src/test/java/es/eucm/ead/engine/actions)