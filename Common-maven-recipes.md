Currently eAdventure 2.0 is developed with Maven 3.1.1

All the tasks related to the project build are done through one ore several [maven profiles](http://books.sonatype.com/mvnref-book/reference/profiles.html). The rest of this page describes the different scenarios and the build instructions (profiles' activation) in order to complete the task.

**Apply source format conventions and add license headers**

As a prior PR you need to format properly the generated code. Just in case you do not have configured your IDE to do it automatically for you, you need to make sure to run:
```
java-formatter:format license:format 
```
This is done automatically as part of the ```maven install``` process.

**Generate the Model Classes**
Part of the eAdventure code base is generated automatically using a data model defined using [JSON schema](http://json-schema.org/). To (re)generate the model classes you need to run:
```
# This generates the model classes and adjust the formatting and add the header license
mvn -Pbuild-schema clean generate-sources java-formatter:format license:format
```

**Generate Editor's Skins**
The editor's skin is composed of several graphics assets. In order to optimize the loading time, a texture atlas is generated running this command:
```
mvn install -pl :build-tools -Pgenerate-skin
```

**Generate nightly releases**

```
mvn package
mvn -Pdo-nightly-release deploy
```
Note: the last instruction (deploy) actually uploads the release to sourceforge. Should you just want to generate the release artifact (i.e. application bundle), use this instruction instead:
```
mvn -Pdo-nightly-release package
```
For more info about the release process, see [Release process](https://github.com/e-ucm/ead/wiki/Releasing)

**Generate engine-desktop jar with all dependencies**
This is necessary for exporting the game with the editor as a single, self-contained jar file. This should be done on each `mvn clean install`, but since this take a while you can simply use this command:
```
mvn clean install -pl :engine-desktop
```