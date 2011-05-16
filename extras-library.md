The `extras:` library contains miscellaneous primitives for key/value support, ranking, system calls and network operations.

## Key/value support

Key/value objects are an abstract class of items annotated with key/value pairs.
For example, the [JSON](http://en.wikipedia.org/wiki/JSON) objects produced by `graph:to-json` are key/value objects in which keys are strings and values are strings, numbers, boolean values, arrays or further key/value JSON objects.

### keys

This primitive finds all keys of key/value pairs attached to a given object.
It expects a stack with one argument on top: a key/value object.
It pops the object from the stack and pushes the key of each key/value pair attached to the object.

Example:
```java
1)  "{\\"foo\\": true, \\"bar\\": [6, 9, 42]}" to-json. keys.

  [1]  "foo"
  [2]  "bar"
```

### key-values

This primitive finds all key/value pairs attached to a given object.
It expects a stack with one argument on top: a key/value object.
It pops the object from the stack and pushes first the key, then the value of each key/value pair attached to the object.

Example:
```java
1)  "{\\"foo\\": true, \\"bar\\": [6, 9, 42]}" to-json. key-values.

  [1]  "foo" true
  [2]  "bar" (6 9 42)
```

### values

This primitive finds all values of key/value pairs attached to a given object.
It expects a stack with one argument on top: a key/value object.
It pops the object from the stack and pushes the value of each key/value pair attached to the object.

Example:
```java
1)  "{\\"foo\\": true, \\"bar\\": [6, 9, 42]}" to-json. values.

  [1]  true
  [2]  (6 9 42)
```

## Ranking

## System calls and network operations
