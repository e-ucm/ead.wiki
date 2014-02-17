Commands are the minimum operation to change the model (the game project data). Any change over the game model must be done through commands. This part is used to allow the easy implementation of undo and re-do mechanisms.

All commands must extend [Command](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/commands/Command.java). Command contains methods the execute and undo the command, and also to combine itself with other commands.

We have atomic commands to change minimum pieces of game model data: [FieldCommand](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/commands/FieldCommand.java), to change a field in any object; [MultipleFieldCommand](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/commands/MultipleFieldsCommand.java) to change several fields at once; [MapCommand](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/commands/MapCommand.java), to change a map; [ListCommand](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/commands/ListCommand.java), to change a list, among others.

All commands must be execute through [Controller#command(Command)](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/Controller.java).

Commands produce [Model Events](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/model/events/ModelEvent.java) that can be listened by views.

[More info about model events](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/model/events/ModelEvent.java)

