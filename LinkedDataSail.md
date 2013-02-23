## Introduction

LinkedDataSail is an implementation of the OpenRDF [Sail](http://www.openrdf.org/doc/sesame2/api/org/openrdf/sail/Sail.html) API which provides a dynamic, uniform view of the Web of Data.
Like the [Semantic Web Client Library]([http://www4.wiwiss.fu-berlin.de/bizer/ng4j/semwebclient/)
and Tabulator's [AJAR](http://dig.csail.mit.edu/2005/ajar/ajaw/Developer.html) library,
LinkedDataSail gathers RDF data incrementally, dereferencing URIs in response to queries. 

Features:

*  use of the [StackableSail](http://www.openrdf.org/doc/sesame2/api/org/openrdf/sail/StackableSail.html) interface, which allows LinkedDataSail to be easily combined with various Semantic Web reasoners, triple stores, and mappings into other graph data models.
*  guaranteed **thread-safety** w.r.t. concurrent query answering, benefitting throughput in crawlers and other multi-threaded applications.
*  automatic **persistence** of cached Semantic Web data into a base Sail.
*  use of **Named Graphs** and compact caching metadata for human-friendliness and interoperability.
*  configurable URI [dereferencers](http://ripple.fortytwo.net/java/apidocs/net/fortytwo/linkeddata/Dereferencer.html) by protocol, allowing RDF views of non-HTTP resources.
*  configurable [RDFizers](http://ripple.fortytwo.net/java/apidocs/net/fortytwo/linkeddata/Rdfizer.html) by media type, allowing RDF views of information resources such as Web pages and Exif-compatible images.
*  configurable sets of black-listed file extensions and URI spaces, to cut down on needless requests.

## Usage

To use LinkedDataSail in your Java application, you can use the standalone Ripple JAR (which includes LinkedDataSail) or build Ripple from source (see [[Running Ripple]]) and grab the LinkedDataSail JAR, or you can import LinkedDataSail using Maven:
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
            <groupId>net.fortytwo</groupId>
            <artifactId>linked-data-sail</artifactId>
            <version>0.7</version>
        </dependency>
        ...
    </dependencies>
```

LinkedDataSail is always stacked on top of another, "base" Sail, which provides the storage layer for the aggregated RDF data.  The base Sail can be any [Sail](http://www.openrdf.org/doc/sesame2/api/org/openrdf/sail/Sail.html) implementation, such as [MemoryStore](http://www.openrdf.org/doc/sesame2/api/org/openrdf/sail/memory/MemoryStore.html) or [NativeStore](http://www.openrdf.org/doc/sesame2/api/org/openrdf/sail/nativerdf/NativeStore.html).  The simplest way to instantiate LinkedDataSail is to pass the base Sail to its constructor:

```java
LinkedDataSail sail = new LinkedDataSail(baseSail);
sail.initialize();
```

You can also customize the Sail with specialized URI mappings, URI dereferencers, or RDFizers.  For example:

```java
// Map the URI space of an ontology to a local resource
URIMap map = new UriMap();
map.put("http://www.holygoat.co.uk/owl/redwood/0.1/tags/Tagging",
    MyClass.class.getResource("tags.owl").toString());

// Add a custom URI dereferencer and RDFizer
WebClosure wc = WebClosure.createDefault(baseSail, map);
wc.addDereferencer("jar", new JarURIDereferencer());
wc.addRdfizer(MediaType.IMAGE_JPEG, new ImageRdfizer(), 0.4);

// Instantiate and initialize the Sail
LinkedDataSail sail = new LinkedDataSail(baseSail, wc);
sail.initialize();
```

See the `createDefault` method in in the [WebClosure source code](https://github.com/joshsh/ripple/blob/master/linked-data-sail/src/main/java/net/fortytwo/linkeddata/WebClosure.java) for an example of constructing a WebClosure from scratch.  For API details, please see the [JavaDocs](http://ripple.fortytwo.net/java/apidocs/net/fortytwo/linkeddata/sail/LinkedDataSail.html#LinkedDataSail%28org.openrdf.sail.Sail,%20net.fortytwo.ripple.URIMap%29).

## Motivation

LinkedDataSail is the Linked Data client of the [Ripple](http://github.com/joshsh/ripple) scripting language, enabling "one liner" path-based queries over Linked Data which are, themselves, linkable RDF data.  LinkedDataSail has been generalized to support other crawlers and query services, as well, such as SPARQL endpoints and Sesame-based tools of all kinds.  [Gremlin](http://github.com/tinkerpop/gremlin) is a related graph programming language which [has been adapted](https://github.com/tinkerpop/gremlin/wiki/LinkedData-Sail) to use LinkedDataSail.