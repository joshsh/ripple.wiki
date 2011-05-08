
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