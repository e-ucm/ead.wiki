Maintain game-state.

## VariableDef

* [JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/components/variabledef.json)

Example: an integer "gold" variable:
```
{
    name: "points",
    type: "integer",
    initialValue: "0"
}
```

Example: a boolean "hasCreditCard" variable (also called a *flag*):
```
{
    name: "hasCreditCard",
    type: "boolean",
    initialValue: "false"
}
```

Example: a string "name" variable:
```
{
    name: "name",
    type: "string",
    initialValue: "Player"
}
```

## VarsContext

A collection of variables is called a [VarsContext](https://github.com/e-ucm/ead/blob/master/engine/core/src/main/java/es/eucm/ead/engine/VarsContext.java). These contexts are created whenever a game (or subgame) is loaded.

A given `VarsContext` also contains an API to query, add, and update its variables.