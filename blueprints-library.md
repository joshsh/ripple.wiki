The `blueprints:` library is an extension for interfacing with [Blueprints](https://github.com/tinkerpop/blueprints/wiki/) and its [Property Graph](https://github.com/tinkerpop/blueprints/wiki/Property-Graph-Model) model.

Note that the [Gremlin](https://github.com/tinkerpop/gremlin/wiki) language was heavily influenced by Ripple and was built especially for Property Graphs.
Gremlin is tightly coupled with the Java environment and makes it easy to manipulate and traverse graphs at the command line.

To use Ripple's native "stack streams" style of traversal with Blueprints, 

, you can first initialize Blueprints objects using calls to Gremlin, then 

### head

This primitive finds the head of a Blueprints edge, i.e. the vertex to which the edge is incoming.
It expects one argument, an edge, at the top of the stack.
It pops the edge from the stack, then pushes the unique head vertex of the edge.

### id

This primitive finds the unique id of a Blueprints vertex or edge.
It expects one argument, a vertex or edge, at the top of the stack.
It pops the vertex or edge from the stack, then pushes its id.
Since Blueprints supports any class of objects as ids, these are mapped to native Ripple values on a class-by-class basis.
These classes are specifically mapped:

* java.lang.String maps to plain literals
* java.lang.Double and java.lang.Float map to xsd:double -typed numeric values
* java.lang.Integer maps to xsd:integer -typed numeric values
* java.lang.Long maps to xsd:long -typed numeric values
* java.lang.Boolean maps to xsd:boolean -typed literals

All other classes are wrapped as plain literals, where the `toString()` representation of the id becomes the label of the literal.

Examples:
```java
```

### label

This primitive finds the label of a Blueprints edge.
It expects one argument, an edge, at the top of the stack.
It pops the edge from the stack and finds the unique string that is the edge's label, pushing the label to the stack.

### tail

This primitive finds the tail of a Blueprints edge, i.e. the vertex from which the edge is outgoing.
It expects one argument, an edge, at the top of the stack.
It pops the edge from the stack, then pushes the unique tail vertex of the edge.








