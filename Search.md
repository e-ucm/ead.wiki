### Use

Type words into the search field to find all objects that match. Prefix matches are all included: given a query such as `a b`, the query will match all objects that have fields that contain words that start with `a` and with `b`.

Certain characters are replaced by spaces: everything that is not a letter or a number will be replaced by a space. This is also done during indexing. Therefore, if you index or search for `"images/logo.png"`, you will actually be indexing the string `"images logo png"` (or searching for "images* logo* png*", where the `*` refers to prefix search)

### Programmatic use

To search for a given set of terms, use
```java
model.getIndex().search("list of terms");
```

This returns a [SearchResult](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/search/Index.java#L441), which contains a sorted list of [Matches](https://github.com/e-ucm/ead/blob/master/editor/core/src/main/java/es/eucm/ead/editor/search/Index.java#L385), one per document. Matches can carry additional information, such as which fields matched.

### Indexed fields

Search is implemented by keeping an up-to-date index of the current model. Not all the model is indexed - only fields that are mentioned in an `indexed` schema-attribute are included. 

For example, since [notes](https://github.com/e-ucm/ead/blob/master/build-tools/generators/src/main/resources/schema/editor/components/note.json) have their text included within an indexed property, all text that is found in notes will be included in indices. 

That is, given an element such as
```json
{
  "additionalProperties": false,
  "javaType": "es.eucm.ead.schema.editor.components.Note",
  "properties": {
    "title": {
      "type": "string",
      "description": "A title"
    },
    "description": {
        "type": "string",
        "description": "A description"
    }
  },
  "type": "object",
  "description": "A simple note for annotating stuff on editor schema."
}
```

You can include the field `text` in the index by adding an `indexed` property that mentions it
```json
{
  "additionalProperties": false,
  "javaType": "es.eucm.ead.schema.editor.components.Note",
  "properties": {
    "title": {
      "type": "string",
      "description": "A title"
    },
    "description": {
        "type": "string",
        "description": "A description"
    },
    "indexed": {
        "type": "string",
        "description": "Comma-separated list of indexed properties (available for full-text search in editor)",
        "default": "title, description"
    },    
  },
  "type": "object",
  "description": "A simple note for annotating stuff on editor schema."
}
```

_NOTE: We would have liked to use a static string or an annotation to avoid the overhead of having per-object copies of the indexable properties, but this is currently not possible with our libraries._