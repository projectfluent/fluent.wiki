One of the core principles of Fluent is to provide good basis for excellent error fallback and error reporting.  To this end, the AST parser needs to return all the essential information about errors which can then be used to create helpful error messages and hints.

Below is a proposal of the data model for the AST errors.  For convenience, it uses JavaScript and JSON.

## API

The `fluent-syntax` package would expose the `parse` method which takes a source string and returns an instance of the `Resource` node.

```javascript
import { parse } from 'fluent-syntax';
const resource = parse(source_string);
```

## Resource

The AST node `Resource` would be described as follows:

```diff
 export class Resource extends Node {
-    constructor(body = [], comment = null) {
-        super(body, comment);
+    constructor(body = [], comment = null, annotations = [], source = '') {
+        super();
         this.type = 'Resource';
         this.body = body;
         this.comment = comment;
+        this.source = source;
+        this.annotations = annotations;
    }
} 
```

## Annotations

In the first iteration Annotations are instances of `SyntaxError`.  In the future we might introduce a generic `Annotation` class and subclass `Error`, `Warning` and `Notes` from it.

```
SyntaxError {
    code,
    name,
    message,
    lineNumber,
    columnNumber,
    span: { from, to, lineno },
}
```

The `span` field defines the bounds of a slice of `source` corresponding to the `Entry` instance in which the error occurred.

In the future, we can add another fields, `labels`, which provide more information about the error: the reason why it happened and a suggestion about how to fix it.

```diff
     span: { from, to, lineno },
+    labels: [ { message, from, to, lineno }, … ]
 }
```

The `from` and `to` fields are offsets relative to the beginning of `source`.