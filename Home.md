![Ripple logo|width=420px|height=100px](https://github.com/joshsh/ripple/wiki/graphics/ripple-logo-text-medium.png)

Welcome to the Ripple wiki!
Ripple is a relational, stack-based dataflow language for exploring the Semantic Web and other multi-relational networks.
Ripple programs resemble path expressions as in [XPath](http://www.w3.org/TR/xpath/)
and postfix-style procedures as in
[Forth](http://en.wikipedia.org/wiki/Forth_&#40;programming_language\&#41;).
Every program has an [RDF](http://www.w3.org/RDF/) representation,
so you can embed programs in the Web of Data as well as querying against it.
This implementation is written in Java and includes an interactive command-line interpreter as well as a query API which interoperates with [Sesame 2.0](http://openrdf.org/).

## Contents

* [Running Ripple](https://github.com/joshsh/ripple/wiki/Running-Ripple): getting the software, using the command-line interpreter, and embedding Ripple in Java programs
* The Ripple language
    * [Syntax](https://github.com/joshsh/ripple/wiki/Syntax): ...
    * [Commands](https://github.com/joshsh/ripple/wiki/Commands): how to define programs and inspect the scripting environment
* Examples
    * Ripple on [Linked Data](https://github.com/joshsh/ripple/wiki/ripple-on-linked-data): ...
    * Ripple on [JSON](https://github.com/joshsh/ripple/wiki/ripple-on-json): ...
    * Ripple on [Blueprints](https://github.com/joshsh/ripple/wiki/ripple-on-blueprints): ...
* Libraries and primitives
    * Core libraries
        * [control library](https://github.com/joshsh/ripple/wiki/control-library): program flow and application of mappings
        * [data library](https://github.com/joshsh/ripple/wiki/data-library): atomic values and datatypes, comparison, and type conversion
        * [extras library](https://github.com/joshsh/ripple/wiki/extras-library): miscellaneous primitives for key/value support, ranking, system calls and network operations
        * [graph library](https://github.com/joshsh/ripple/wiki/graph-library): exploring and updating RDF data, SPARQL support, datatype conversion
        * [logic library](https://github.com/joshsh/ripple/wiki/logic-library): logical operations, looping and branching
        * [math library](https://github.com/joshsh/ripple/wiki/math-library): arithmetic, trigonometry, random numbers, etc. 
        * [stack library](https://github.com/joshsh/ripple/wiki/stack-library): basic application primitives, stack-shuffling primitives inherited from [Joy](http://en.wikipedia.org/wiki/Joy_(programming_language)
        * [stream library](https://github.com/joshsh/ripple/wiki/stream-library): stream splitting and intersection, filters for deduplication and pruning
        * [string library](https://github.com/joshsh/ripple/wiki/string-library): string manipulation primitives inherited from Java
    * Extensions
        * [media library](https://github.com/joshsh/ripple/wiki/media-library): primitives for playing audio, showing images, and speaking text
        * [blueprints library](https://github.com/joshsh/ripple/wiki/blueprints-library): support for Blueprints and the [Property Graph](https://github.com/tinkerpop/blueprints/wiki/Property-Graph-Model) data model
* Miscellaneous
    * [LinkedDataSail](https://github.com/joshsh/ripple/wiki/LinkedDataSail): Ripple's dynamic view of the Web of Data
    * [Naming conventions](https://github.com/joshsh/ripple/wiki/Naming-conventions) for Ripple programs
* External links
    * [Functional programs as Linked Data](http://sunsite.informatik.rwth-aachen.de/Publications/CEUR-WS/Vol-248/paper10.pdf) (the original paper on Ripple)
    * The [demo screencast](http://ripple.googlecode.com/svn/trunk/docs/screencast/index.html) from the [SFSW 2007 Scripting Challenge](http://www.semanticscripting.org/SFSW2007/)
    * [ripple.fortytwo.net](http://ripple.fortytwo.net) (the Ripple blog)
    * [clj-ripple](https://github.com/eduardoejp/clj-ripple): a library for embedding Ripple in Clojure.  Sweet!
