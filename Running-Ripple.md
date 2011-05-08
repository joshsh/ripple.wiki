## Getting the software

There are several ways to get going with Ripple:

### Download

The quickest way to get a standalone distribution of Ripple is to [download the latest release](https://github.com/joshsh/ripple/archives/master download).
After downloading, unpack the archive and navigate into the `ripple` directory.

### Build from source

The Ripple implementation is hosted here on GitHub.
To build the latest:

1. check out the source code:
```bash
git clone git://github.com/joshsh/ripple.git
```
2. navigate into the top-level directory
```bash
cd ripple
```
3. build with [Maven](http://maven.apache.org/):
```bash
mvn clean install
```

### Import with Maven

To import Ripple into another (Java- and Maven-based project), add the following to your Maven POM:

```
    <repositories>
        ...
        <repository>
            <id>fortytwo</id>
            <name>fortytwo.net Maven repository</name>
            <url>http://fortytwo.net/maven2</url>
        </repository>
        ...
    </repositories>

    <dependencies>
        ...
        <dependency>
            <groupId>net.fortytwo.ripple</groupId>
            <artifactId>ripple-blueprints</artifactId>
            <version>0.7-SNAPSHOT</version>
        </dependency>
        ...
    </dependencies>
```

Notes:

1. this imports the `ripple-blueprints` module, which in turn depends on most of the other Ripple modules, including [Blueprints](https://github.com/tinkerpop/blueprints/wiki/) support, [[LinkedDataSail]], and the Ripple command line.  If you don't need *everything*, you can substitute the artifactId with the name of another module such as `ripple-demo` (LinkedDataSail and the command line only), `ripple-sesame` (RDF-based model and query engine, but no command line and no Linked Data), or even `ripple-core` (Ripple core primitives, support for pipes and filters).  
2. this imports the latest snapshot build of Ripple.  If you're not feeling so adventurous, you can use the latest stable version (see the [downloads](https://github.com/joshsh/ripple/archives/master) section or browse the [Maven repository](http://fortytwo.net/maven2/net/fortytwo/ripple)) instead.

## The Ripple command line

To start the Ripple command line interpreter:

1. get or build a Ripple distribution, as above
2. cd into the `ripple/ripple-demo` directory
3. execute the script `./ripple.sh`
4. from here, you can evaluate expressions and issue commands.  For example, type `2 3 add.` See [[Commands]] for more information.
5. to exit Ripple, type `@quit`

## Embedded Ripple

Apart from using Ripple interactively, at the command line, you can also plug in to Ripple at various levels through its [Java API](http://ripple.fortytwo.net/java/apidocs/index.html).
The following will show you how to set up a basic "query pipe" which will accept expressions in Ripple syntax and output streams of query results.

### Initializing Ripple

If you're happy with Ripple's default configuration (see below), you can skip this step.
However, if you have any custom settings to apply, you need to call `Ripple.initialize` before making any other API calls.
This method takes zero or more Java Properties objects as an argument, which should contain your configuration properties.
I.e.

```java
Properties config = ...
Ripple.initialize(config);
```
### Creating a Sail

Ripple uses a Sesame [Sail](http://www.openrdf.org/doc/sesame2/api/org/openrdf/sail/Sail.html) to store programs and to interact with RDF data.  If you're not interested in RDF data per se, you can just a temporary, in-memory store:

```java
Sail sail = new MemoryStore();
sail.initialize();
```

If you have an RDF triple store to connect to, you can use an appropriate Sail implementation,
such as [NativeStore](http://www.openrdf.org/doc/sesame2/api/org/openrdf/sail/nativerdf/NativeStore.html)
or [Blueprints Sail](https://github.com/tinkerpop/blueprints/wiki/Sail-Ouplementation).

A special triple store implementation built for Ripple is [[LinkedDataSail]],
which provides a view of the [Web of Data](http://linkeddata.org/).
This is the Sail implementation which is used by default when you start up the Ripple command line.  E.g.

```java
// The base Sail is for storage
Sail baseSail = new MemoryStore();
baseSail.initialize();

// LDS is for fetching data and managing caching metadata
LinkedDataSail sail = new LinkedDataSail(baseSail);
sail.initialize();
```

The Sail should be shut down gracefully before the program exits:

```java
sail.shutDown();
```

### Creating a Model

Ripple uses the [Model](http://ripple.fortytwo.net/java/apidocs/net/fortytwo/ripple/model/Model.html) interface as a gateway between the RDF data store and the native Ripple environment of stacks and streams.
Most of the things you can do in Ripple involve a [ModelConnection](http://ripple.fortytwo.net/java/apidocs/net/fortytwo/ripple/model/ModelConnection.html),
which provides transactional access to the `Model`.

There is currently one Model implementation, [SesameModel](http://ripple.fortytwo.net/java/apidocs/net/fortytwo/ripple/model/impl/sesame/SesameModel.html),
which is based on the Sesame API.
This is why you need the Sail you created above:

```java
Model model = new SesameModel(sail);
```

If you have custom Ripple libraries to load, you can pass them in as a second argument to the `SesameModel` constructor.
Always call `shutDown` on the `Model` before termination of the program, i.e.

```java
model.shutDown();
```

### Creating a QueryEngine

A [QueryEngine](http://ripple.fortytwo.net/java/apidocs/net/fortytwo/ripple/query/QueryEngine.html)
adds the core functionality of the Ripple language on top of the `Model`.
It contains a [Lexicon](http://ripple.fortytwo.net/java/apidocs/net/fortytwo/ripple/model/Lexicon.html),
which manages programs and namespaces,
and a [StackEvaluator](http://ripple.fortytwo.net/java/apidocs/net/fortytwo/ripple/query/StackEvaluator.html),
which evaluates programs.
It also allows you to execute [[Commands]].

```java
QueryEngine qe = new QueryEngine(model);
```

Ripple uses a lazy, open-world style of program evaluation by default,
but you can pass in an alternative evaluator to the `QueryEngine` constructor.

### Query pipes

The last layer of API you need in order to evaluate Ripple expressions is a [QueryPipe](http://ripple.fortytwo.net/java/apidocs/net/fortytwo/ripple/query/QueryPipe.html),
which takes two arguments: the `QueryEngine` created above,
and a handler, or [Sink](http://ripple.fortytwo.net/java/apidocs/net/fortytwo/flow/Sink.html), for query results.
You push program expressions into the `QueryPipe` using the `put` method,
and the results flow from the other end of the pipe into the sink.
Results arrive at any time and in any order,
depending on your `Model` and `StackEvaluator`, as well as on the program itself.

If you're using a synchronous style of evaluation
and all you want to do is to collect results and then iterate through them,
you can use a [Collector](http://ripple.fortytwo.net/java/apidocs/net/fortytwo/flow/Collector.html):

```java
Collector<RippleList, RippleException> c = new Collector<RippleList, RippleException>();
QueryPipe p = new QueryPipe(qe, c);
```

### Tying it all together

Below is a complete example of a query pipe over Linked Data.
See the [Demo source code](https://github.com/joshsh/ripple/blob/master/ripple-demo/src/main/java/net/fortytwo/ripple/Demo.java) for an example which loads a custom configuration.

```java
public static void main(String[] args) throws Exception {
    Sail baseSail = new MemoryStore();
    baseSail.initialize();

    LinkedDataSail sail = new LinkedDataSail(baseSail);
    sail.initialize();

    Model model = new SesameModel(sail);
    QueryEngine qe = new QueryEngine(model);

    Collector<RippleList, RippleException> c = new Collector<RippleList, RippleException>();
    QueryPipe p = new QueryPipe(qe, c);

    p.put("10 sqrt.");

    for (RippleList l : c) {
        System.out.println(l);
    }
    c.clear();

    p.put("@prefix foaf: <http://xmlns.com/foaf/0.1/>");
    p.put("@list dan: <http://danbri.org/foaf.rdf#danbri>");
    p.put(":dan. foaf:knows. foaf:name.");

    for (RippleList l : c) {
        System.out.println(l);
    }

    model.shutDown();
    sail.shutDown();
    baseSail.shutDown();
}
```

The output looks as follows:

```
(3.1622776601683795)
(-3.1622776601683795)
("Dean Jackson")
("Mr Benn")
("Jim Ley")
("Edd Dumbill")
("Martin Poulter")
("Libby Miller")
[...]
```

## Configuration

## Using `NativeStore` instead of `MemoryStore`
Be default, Ripple uses a Sesame `MemoryStore` to collect the Linked Data that you stumble upon. When Ripple quits, that collection is lost.

You can run Ripple using `NativeStore` (as well as other `Sail` implementations) instead of `MemoryStore`, which will store the Linked Data cache in a local directory. When you quit Ripple, the collection will remain in that directory, and will be available in subsequent sessions. Make sure to `@quit` instead of unix kill so that Ripple can shut down the `NativeStore`. 

Ripple uses a `NativeStore` when the java property `net.fortytwo.ripple.demo.linkedDataSailBaseSail` is set to `org.openrdf.sail.nativerdf.NativeStore`. When set, the java property `net.fortytwo.ripple.demo.nativeStoreDirectory` needs to point to a local directory to use as a `NativeStore`.

The easiest way to pass these properties to Ripple is to put them into a file and pass the filename to `ripple.sh`:

`desktop-native-store.properties:`
```
# Aggregate linked RDF data on the fly.
net.fortytwo.ripple.demo.sailType = net.fortytwo.linkeddata.sail.LinkedDataSail

# Use Sesame NativeStore for persistent storage of aggregated data.
net.fortytwo.ripple.demo.linkedDataSailBaseSail = org.openrdf.sail.nativerdf.NativeStore
net.fortytwo.ripple.demo.nativeStoreDirectory = /Users/lebot/Desktop/ripple-store 

# invoke with ./ripple.sh this-file.properties
```

`./ripple.sh desktop-native-store.properties`

When you don't specify a required property, Ripple falls back on its [default configuration](https://github.com/joshsh/ripple/blob/master/ripple-base/src/main/resources/net/fortytwo/ripple/default.properties).



## The Ripple command line
...

Some programs are simply convenient aliases for long, messy URIs:

```
@define beijing: <http://dbpedia.org/resource/Beijing>
```

That last list wraps the DBpedia resource for Beijing with a handy name.  You can dequote the list and begin exploring the Linked Data neighborhood of the resource like so:

```
:beijing.
```

If you traverse to other resource URIs which have been identified with Beijing:

```
@prefix owl: <http://www.w3.org/2002/07/owl#>
:beijing. owl:sameAs?
```

...you will discover a place hierarchy in GeoNames which you can explore using regular expression syntax:

```
@prefix geonames: <http://www.geonames.org/ontology#>
:beijing. owl:sameAs? geonames:parentFeature* geonames:name. distinct.
```

This gives you the following result (if not, tap the up key to repeat the query; any bad links encountered on the first try will be skipped the next time around):

```
  [1]  "Beijing"
  [2]  "Beijing Shi"
  [3]  "China"
  [4]  "Asia"
  [5]  "Earth"
```

Our path is becoming a little complex for copy-and-paste, so let's `@define` a new program:

```
@define place hierarchy:    \
    place owl:sameAs?       \
    geonames:parentFeature* \
    geonames:name. distinct.
```

Note that the `@prefix` commands for the `owl` and `geonames` namespaces are required for this to work properly.  Now you can refer to your path by name, and apply it to Beijing:

```
:beijing. :hierarchy.
```

If you have the URI for another place in DBpedia or GeoNames, you can re-use the program:

```
@define spokane: <http://sws.geonames.org/5811696/>
:spokane. :hierarchy.
```

After one or more runs, this gives you the following result:

```
  [1]  "Spokane"
  [2]  "Spokane County"
  [3]  "Washington"
  [4]  "United States"
  [5]  "North America"
  [6]  "Earth"
```