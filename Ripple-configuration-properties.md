## Demo application properties ##

Ripple comes with a "Demo" program, which is what you're using when you execute the startup script `ripple.sh`.
You can customize the data store which the demo connects to.  See [[Running Ripple]].

The **net.fortytwo.ripple.demo.sailType** property defines the [Sail](http://www.openrdf.org/doc/sesame2/api/org/openrdf/sail/Sail.html) implementation which Ripple uses as its RDF triple store.  The default is [LinkedDataSail](https://github.com/joshsh/ripple/wiki/LinkedDataSail).  When using LinkedDataSail, you may also specify an alternate "base Sail" to use as its caching layer.  The default is [MemoryStore](http://www.openrdf.org/doc/sesame2/api/org/openrdf/sail/memory/MemoryStore.html):
```
net.fortytwo.ripple.demo.sailType = net.fortytwo.linkeddata.sail.LinkedDataSail
net.fortytwo.ripple.demo.linkedDataSailBaseSail = org.openrdf.sail.memory.MemoryStore
```

Other Sail implementations built in to the demo are MemoryStore, an in-memory triple store which can be configured to use a disk-based persistence file:
```
net.fortytwo.ripple.demo.sailType = org.openrdf.sail.memory.MemoryStore
net.fortytwo.ripple.demo.memoryStorePersistFile = /Users/lebot/Desktop/ripple-save-file
```

...as well as [NativeStore](http://www.openrdf.org/doc/sesame2/api/org/openrdf/sail/nativerdf/NativeStore.html), a persistent triple store implementation which is served from a directory:
```
net.fortytwo.ripple.demo.sailType = org.openrdf.sail.nativerdf.NativeStore
net.fortytwo.ripple.demo.nativeStoreDirectory = /Users/lebot/Desktop/ripple-store 
```

...and [SPARQLRepositorySail](https://github.com/joshsh/ripple/blob/master/ripple-demo/src/main/java/net/fortytwo/ripple/config/SPARQLRepositorySail.java), which connects to a remote SPARQL endpoint:
```
net.fortytwo.ripple.demo.sailType = net.fortytwo.ripple.config.SPARQLRepositorySail
net.fortytwo.ripple.demo.sparqlEndpointUrl = http://dbpedia.org/sparql
```
