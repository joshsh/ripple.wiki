Ripple commands provide language-level access to the scripting environment.
They allow you to get information about namespaces and graph contexts, to manipulate namespaces and to define new programs.

All commands have a name beginning with '@'.
You can get a complete list of commands available in the environment by typing the '@' followed by a tab character:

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


### @list
### @unlist
### @relist
## Other commands
### @show prefixes
### @show contexts
### @quit
