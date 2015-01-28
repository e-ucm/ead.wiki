```java
	@Override
	protected void doBuild() {
		// Build game with one scene with background image
		ModelEntity firstScene = singleSceneGame("background.jpg").centerOrigin()
				.getLastScene();

		// Add parallax component to background so it is always kept centered on screen
		parallax(firstScene.getChildren().get(0), 0F);
		// Create up and down rocks as children of the main scene entity. Get them
                // aligned automatically. 
		entity(firstScene, "rocks-up.png", VerticalAlign.DOWN, 
                        HorizontalAlign.LEFT).centerOrigin().parallax(0.5f);
		entity(firstScene, assets[2], VerticalAlign.UP, HorizontalAlign.LEFT)
				.centerOrigin().parallax(0.5f);

		/*
		 * Add init behavior to the scene with two effects: 1) Register var that
		 * points to plane being tracked 2) Add component to the camera for
		 * chasing the plane being tracked
		 */
		initBehavior(firstScene);
		changeVar(chasedPlaneVar, newestEntityRef, ChangeVar.Context.GLOBAL);
		addComponent("(layer scamera)", makeCameraTracking());

		// Create script running all the time that creates a plane per second
		infiniteTimer(firstScene, 1, makeAddPlaneToSceneScript());

		/* Create the star that marks the plane that is being tracked by the
                   camera (chases the tracked plane)*/
		entity(firstScene, "star.png", 20, 400).tags("star");
		centerOrigin();
	}
```