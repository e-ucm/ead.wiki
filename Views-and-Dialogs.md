The editor is designed for having all the application views controlled in one single object:
[Views](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/Views.java). This class holds functionality for registering the application views, showing a different view, handling and dispatching events to the appropriate view, etc. It also allows registering Dialogs that can be later on be shown up on the screen.

## Changing the current view
The current view that is shown to the user can be changed by using action [ChangeView](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/actions/ChangeView.java). This action receives as an argument the name of the view that must be shown. Internally, it just invokes `controller.view()` (See [Controller#view](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/Controller.java#L252) for more details).

## Dialogs