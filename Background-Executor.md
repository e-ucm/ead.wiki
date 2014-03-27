The [Background Executor](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/background/BackgroundExecutor.java) can launch [background tasks](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/background/BackgroundTask.java) in independent threads.

These background tasks should be used whenever the editor must perform a long running process, and making this processing in the main thread entails freezing the UI long enough to bother the user.

Launching a background task involves two objects: a [BackgroundTask](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/background/BackgroundTask.java), which contains all the processing logic to be execute in an independent thread, and a [BackgroundTaskListener](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/control/background/BackgroundExecutor.java#L141), that process the result of the process **in the UI thread**.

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
		// and for when the task fails, throwing an error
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