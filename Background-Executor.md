All editor logic is run a single thread by default: the **UI thread**. This approach is more than enough for the majority of tasks performed by the editor, not affecting at all to the user experience. However, from time to time, the editor must perform more complicated tasks that can take some time to complete. Launching these actions in the UI thread would cause the UI to freeze until the task ends, affecting the user experience.

The [Background Executor](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/background/BackgroundExecutor.java) solves this problem given capabilities to launch [background tasks](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/background/BackgroundTask.java) in independent threads.

Launching a background task involves two objects: a [BackgroundTask](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/background/BackgroundTask.java), which contains all the processing logic that will be executed in an independent thread, and a [BackgroundTaskListener](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/background/BackgroundExecutor.java#L141), that processes the result of the task **in the UI thread**.

### Example

```java
controller.getBackgroundExecutor().submit(
	// Background task with the heavy weight processing
	new BackgroundTask<String>() {
		@Override
		// Starts the execution of the process. Called in an independent thread.                 
		public String call() throws Exception {
			int loops = 10;
			for (int i = 0; i < loops; i++) {
				Thread.sleep(1000);
				setCompletionPercentage((float) i / (float) loops);
				}
				return "done";
			}
		// Background task listener, waiting for the process to end.
		// Three methods to listen for the completion percentage, for when the task is done
		// and for when the task fails, throwing an error.
		// All these methods are executed within the UI thread
		}, new BackgroundTaskListener<String>() {
			@Override
			public void completionPercentage(float percentage) {
				label.setText("Background task progress: " + percentage);
			}

			@Override
			public void done(BackgroundExecutor backgroundExecutor,
					String result) {
				label.setText("Done.");

			@Override
			public void error(Throwable e) {
			        Gdx.app.error("BackgroundTask", "Error", e);
			}
});
```
See [Background Exectuor test](https://github.com/e-ucm/ead/blob/master/editor/core/src/test/java/es/eucm/ead/editor/control/background/BackgroundExecutorTest.java) or launch [Background Task Demo](https://github.com/e-ucm/ead/blob/master/editor/desktop/src/test/java/es/eucm/ead/editor/control/background/BackgroundTaskDemo.java) for more examples.