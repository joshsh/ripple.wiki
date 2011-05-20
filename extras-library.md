The `extras:` library contains miscellaneous primitives for key/value support, ranking, scripting, system calls and network operations.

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

In order to rank resources in a graph, Ripple uses non-monotonic operations for gathering resources together in **weighted vectors**.
The weight of a resource represents its ranking vis-a-vis the universe of all resources.
The primitives currently supported by Ripple are geared towards [random walk algorithms](http://arxiv.org/abs/0803.4355) in semantic networks.
See also [Gremlin](https://github.com/tinkerpop/gremlin/wiki) for extensive examples of ranking traversals.

In Ripple, a ranking traversal spawns a new, closed-world evaluator which maintains a weighted vector of all resources.
Initially, the weight of each resource in the vector is zero.
The initial path of the evaluator is given an **energy** equal to one.
As evaluation proceeds, the traversal may branch off into any number of paths, whose energy may be amplified or (more commonly) attenuated along the way.
When a result (an object at the top of a stack) is finally produced at the end of the path,
the energy of the path is added to the object's weight.
The final state of the weighted vector is the ranking result of the traversal.

### amp

This primitive amplifies or attenuates the energy of the current path in a ranking traversal.
It expects a single argument at the top of the stack: a number indicating the degree of attenuation (for example, a typical value in a PageRank-like traversal is 0.85).
It pops the number off of the stack and yields the rest of the stack, having first multiplied the energy of the current path by the given number.

See the `extras:rank` example below.

### rank

This primitive performs a closed-world ranking traversal following a given program.
It expects a single argument at the top of the stack: a number indicating the number of computational steps to use in the traversal.
For high precision, use more steps.
For speed, use less.
It pops the number off of the stack, then treats the rest of the stack as a traversal program.
After executing the traversal for the given number of steps, it produces one new stack for each non-zero entry in the resulting weighted vector.
It pushes first the resource, then the weight of the resource for each entry in the resulting vector.

Example:
```java
1) @list danny: <http://identi.ca/user/114>

2) :danny. (foaf:knows. 0.85 amp.)* 10 rank.

  [1]  <http://identi.ca/user/114> 10.3925E0
  [2]  <http://identi.ca/user/512> 6.5025E0
  [3]  <http://identi.ca/user/36165> 6.035E0
  [4]  <http://identi.ca/user/46430> 4.59E0
  [5]  <http://identi.ca/user/13549> 4.335E0
  [6]  <http://identi.ca/user/226> 3.8674999999999997E0
  [...]
```

## Scripting, system calls and network operations

These primitives make explicit calls into the environment of the machine running Ripple.

### get

This primitive attempts to fetch a document from the Web using HTTP's [GET](http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods) method.
It expects a single argument at the top of the stack: the URI of the resource to be fetched.
It pops the URI from the stack and, after completing the GET interaction, pushes the retrieved entity in string format.

```java
1)  <http://example.org> get.

  [1]  "<!DOCTYPE html PUBLIC \\"-//W3C//DTD XHTML 1.0 Transitional//EN\\" \\"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd\\">\n<html xmlns=\\"http://www.w3.org/1999/xhtml\\">\n<head>[...]"
```

### time

This primitive finds the current system time, in milliseconds since the [Unix epoch](http://en.wikipedia.org/wiki/Unix_time).
It takes any stack and pushes the time onto the stack.

Example:
```java
1)  time.

  [1]  "1305540724225"^^xsd:long
```

### script

This primitive evaluates a script in a language other than Ripple's.
Script engines must first be registered by name before they can be accessed from the Ripple scripting environment via `script`.
The primitive expects two arguments at the top of the stack: the script to evaluate and the name of the script engine to evaluate it.
It pops the arguments from the stack, finds the registered script engine (if any) with the specified name, and evaluates the script.
The script engine may either return a null value, in which case no solution is produced, or a single, native Ripple value, in which case that value is pushed to the rest of the stack.

The semantics of the script engine (i.e. the way in which it maps scripts to native values) is unspecified; each script engine behaves differently.

Since no script engines are registered by default in the Ripple distribution, this primitive normally has no effect.
However, for an example of the use of `script` in connection with the Blueprints extension, see the [[blueprints library]].

### system

This primitive issues a system call to the underlying operating system, spawning a process and waiting for it to terminate.
It expects a single argument at the top of the stack: a string which is to be interpreted as a system command.
It pops the command from the stack and, after the process has terminated, pushes first the exit code of the process, then normal output and error output of the process, in string form.
Since this primitive represents a security concern, it is disabled by default (to enable it in the Java implementation, edit the file [ExtrasLibrary.java](https://github.com/joshsh/ripple/blob/master/ripple-core/src/main/java/net/fortytwo/ripple/libs/extras/ExtrasLibrary.java), then re-build Ripple).

Example:
```java
1)  "whoami" system.

  [1]  0 "josh\n" ""
```

## Other

There is one fundamental Ripple primitive which does not fit neatly into any other category.

### inverse

This primitive finds the inverse of a Ripple mapping.
For example, the inverse of the `add` primitive is `sub`.
The inverse of `sin` (the sine function) is `asin` (the arcsine function).
The inverse of an RDF predicate mapping, which normally maps **subjects** to **objects** of RDF statements, maps objects to subjects.
Not all mappings have a non-trivial inverse.
For example, the inverse of the `pop` primitive, which pops an item from the top of the stack and discards it, is conceptually an operation which pushes something... anything to the stack so that a subsequent call to `pop` will yield the original stack.
As this is not a useful operation, the inverse of `pop` is a null mapping, which simply produces no stacks.
When an inverse mapping is specially defined, its inverse should be the original mapping.
Ripple includes syntactic sugar for `inverse`: the tilde symbol `~` is defined as `inverse op`.

This primitive expects a single argument at the top of the stack: the mapping to invert.
It pops the mapping from the stack and pushes the inverse mapping.

Examples:
```java
1)  42 6 mul.

  [1]  252

2)  42 6 mul~.

  [1]  7

3)  true false and.

  [1]  false

4)  false and~.

  [1]  true false
  [2]  false true
  [3]  false false

5)  rdf:type rdfs:label.

  [1]  "type"

6)  "type" rdfs:label~.

  [1]  rdf:type
```