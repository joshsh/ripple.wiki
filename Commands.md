Ripple commands provide language-level access to the scripting environment.
They allow you to get information about namespaces and graph contexts, to manipulate namespaces and to define new programs.

All commands have a name beginning with `@`.
You can get a complete list of commands available in the environment by typing a '@' followed by a tab character:

```
1)  @

@help       @list       @prefix     @quit       @relist     @show
@unlist     @unprefix
```

Specific commands will be described in the following.

## Managing namespaces

A **namespace**, in the sense of a [QName](http://en.wikipedia.org/wiki/QName)
or a [CURIE](http://en.wikipedia.org/wiki/CURIE) is a base URI for any number of other URIs.
A **namespace prefix** stands in for a namespace, allowing you to type in an abbreviated form of a URI like `foaf:name` instead of `<http://xmlns.com/foaf/0.1/name>`.  

The **default namespace** has an empty prefix and is defined in every environment.  URIs abbreviated using the default namespace look like `:this` or `:that`.

An easy way to look up a single namespace is to type the prefix, followed by a colon, and convert it to a string, as in

```
1)  foaf: to-string.

  [1]  "http://xmlns.com/foaf/0.1/"^^xsd:string
```

Also see the `@show` command (below), which will give you a complete list of prefix/namespace pairs.

### @prefix

To define or redefine your own namespace prefixes, type `@prefix` followed by an abbreviated name and the full URI, e.g.

```
1)  foo: to-string.

Warning: prefix 'foo' does not identify a namespace

2)  @prefix foo: <http://example.org/foo/>
3)  foo: to-string.

  [1]  "http://example.org/foo/"^^xsd:string

4)  foo:bar to-string.

  [2]  "http://example.org/foo/bar"^^xsd:string
```

### @unprefix

Use this to undefine a previously-defined namespace prefix, e.g.

```
1)  @prefix foo: <http://example.org/foo/>
2)  @unprefix foo 
3)  foo: to-string.

Warning: prefix 'foo' does not identify a namespace
```

## Defining lists and programs

In Ripple, as in many other functional programming languages, the most important data structure is the list.
Anything you type in at the command line, which is **not** a command (i.e. doesn't begin with an `@`) is interpreted as a list.
Everything you get back out of Ripple, which is not the output of a command, is also a list.
Most of these lists serve a momentary purpose and then are never needed or seen again.
However, some lists are special enough that you would like to give them a name and re-use them at some point in the future.
This is the purpose of the following commands.

### @list

This is the most important command in Ripple.
`@list` allows you to define a list, give it a name, and store it away in RDF space (as an [rdf:List](http://www.w3.org/TR/rdf-schema/#ch_collectionvocab)) for future retrieval.

Some defined lists are simply used as data containers, e.g.

```
1)  @list days: "Sunday" "Monday" "Tuesday" "Wednesday" "Thursday" "Friday"
```

You can **dequote** a list (appending it to the top of the program stack) with an application operator like the `.` operator:

```
2)  1 2 3 :days.

  [1]  1 2 3 "Sunday" "Monday" "Tuesday" "Wednesday" "Thursday" "Friday"
```

...or you can manipulate it with list primitives, e.g.

```
3)  :days each.

  [1]  "Sunday"
  [2]  "Monday"
  [3]  "Tuesday"
  [4]  "Wednesday"
  [5]  "Thursday"
  [6]  "Friday"
```

Others defined lists are full-fledged programs, which transform the program stack by applying arbitrary mappings.  When you dequote the list, you execute the program.
For instance,

```
1)  @list add-one: 1 add.
2)  100 :add-one.

  [1]  101
```

You can usually tell an "active" program from an ordinary list on account of the application operators (dots, question marks, and so on) in the list definition.

### Parameterized lists



### @unlist
### @relist
## Other commands
### @show prefixes
### @show contexts
### @quit
