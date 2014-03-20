Currently eAdventure 2.0 is developed with Maven 3.11

Some maven commands to perform several tasks in eAdventure:

**Generate the schema**

```
mvn clean generate-sources java-formatter:format license:format -Pbuild-schema
```

**Generate skins**

```
mvn install -pl :build-tools -Pgenerate-skin
```

**Generate nightly release**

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