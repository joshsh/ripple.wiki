Ripple defines its own human-readable syntax for programs and commands, which is what you see in the examples throughout this wiki.
At a high level, it resembles [Forth](http://en.wikipedia.org/wiki/Forth_&#40;programming_language&#41;) and other stack-oriented syntaxes,
but in most of the details it follows the [Turtle](http://www.dajobe.org/2004/01/turtle/ Turtle) RDF triple language, which in turn is based on [Notation3](http://www.w3.org/DesignIssues/Notation3).
Where not otherwise stated, Ripple syntax may be assumed to be identical to Turtle's.
The main difference is that the high-level constructs of Turtle are directives and triple-generating statements, whereas the high-level constructs of Ripple are directives and RDF lists representing path-based queries.
Apart from lists and program definitions, Ripple excludes all syntax for the generation of triples, whereas it adds syntax for common components of Ripple programs, such as application operators.

## URI references

There are three types of symbol which resolve to URIs in Ripple.
In order of increasing compactness, they are full URI references, qualified names, and keywords.

### Absolute URIs

Absolute URI references are expressed as in Turtle.  For instance,
 `<http://www.w3.org/1999/02/22-rdf-syntax-ns#type>`.
Currently, relative URI references are not supported.

### QNames

### Keywords

## Blank nodes

## Literals

### Plain literals

### Datatypes

### Language tags

### Abbreviated literals

Some typed literals may be written in an abbreviated format, lacking quote characters and data type syntax.
As in Turtle, there are four types of literals which may be abbreviated:

* **Boolean values** have the [xsd:boolean](http://www.w3.org/TR/xmlschema-2/#boolean) data type.  Both possible legal lexical values may be abbreviated:
```java
true
false
```
* **Integer values** have the data type [xsd:integer](http://www.w3.org/TR/xmlschema-2/#integer).  All legal values may be abbreviated.  For example,
```java
42
-127
08
+12
```
* Arbitrary-precision **decimal numbers** have the data type [xsd:decimal](http://www.w3.org/TR/xmlschema-2/#decimal).  All legal values with a decimal point followed by at least one digit may be abbreviated.  For example,
```java
365.24
-0.0
+123.00
```
* Double-precision **floating point numbers** have the data type [xsd:double](http://www.w3.org/TR/xmlschema-2/#double).  All legal values with an exponent portion may be abbreviated.  This excludes the special values "NaN", "INF" and "-INF" as well as values with an implicit exponent such as `32` (which is interpreted as an xsd:integer value) or `0.0` (which is interpreted as an xsd:decimal value).  For example,
```java
3.1415e0
1e-16
0.0E0
```

## Lists

Parenthesized lists follow the [Turtle conventions for collections](http://www.dajobe.org/2004/01/turtle/#sec-collections), with the addition of an rdf:type triple for the first item in a list.  So, for example, the Ripple list `(:object1 :object2)` could be expanded to the Turtle expression:
 `[ rdf:type rdf:List; rdf:first :object1; rdf:rest [ rdf:first :object2; rdf:rest rdf:nil ]`.
At a higher level, every Ripple query is a list from which the parentheses have been omitted.  For instance, the query
 `2 3 add.`
is equivalent to the list `(2 3 add.)`.