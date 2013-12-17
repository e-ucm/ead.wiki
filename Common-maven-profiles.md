Some maven commands to perform several tasks in eAdventure:

**Generate the schema**

```
mvn clean generate-sources -Pgenerate-schema -pl :schema
```

**Generate skins**

```
mvn install -pl :build-tools -Pgenerate-skin
```