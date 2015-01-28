```java
	@Override
	protected void doBuild() {
		// Build game with one scene with background image
		ModelEntity firstScene = singleSceneGame(assets[0]).centerOrigin()
				.getLastScene();

		// Add parallax to background
		parallax(firstScene.getChildren().get(0), 0F);
		// Create up and down rocks
		entity(firstScene, assets[1], VerticalAlign.DOWN, HorizontalAlign.LEFT)
				.centerOrigin().parallax(0.5f);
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

		// Create the star (chases the tracked plane)
		entity(firstScene, assets[3], 20, 400).tags("star");
		centerOrigin();
	}
```