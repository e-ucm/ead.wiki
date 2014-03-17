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