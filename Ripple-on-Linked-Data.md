Ripple was designed for use with [Linked Data](http://linkeddata.org/).
Ripple programs are a superset of the RDF [Property Paths](http://www.w3.org/TR/sparql11-query/#propertypaths) now available in the SPARQL query language,
but also mixes general-purpose computational steps into traversal paths.
This allows you to easily combine simple property paths with more sophisticated filters, like Unix pipelines for RDF graph data, without departing from the path-like syntax.

Ripple's default RDF query layer, [[LinkedDataSail]], gives you a dynamic view of the Web of Data which can be queried like a single, monolithic database.
As you explore different regions of the Semantic Web, new data is pulled in by LinkedDataSail in order to answer RDF path -styled queries,
incrementally as you traverse through the sequence RDF predicates in the path.
Since Ripple programs are evaluated in a well-defined order, you can reason about the data you'll get back in response to queries.

Below is an example ....
...see [[Running Ripple]]

### Starting from DBpedia...

Let's start traversing from DBpedia, the de-facto central hub of the Web of Data.
We'll pick a resource and give it a handy alias (a list which wraps the URI of the resource):
```
1) @list beijing: <http://dbpedia.org/resource/Beijing>
```
You can dequote the list and begin exploring the Linked Data neighborhood of the resource like so:
```
2) :beijing.

  [1]  dbr:Beijing
          dbprop:leaderTitle
             "Mayor"@en,
             "CPC Ctte Secretary"@en;
          dcterms:subject
             <http://dbpedia.org/resource/Category:Beijing>,
             <http://dbpedia.org/resource/Category:Articles_including_recorded_pronunciations>,
             [...]
```
That will have cause the URI of the city of Beijing to be dereferenced.
In other words, LinkedDataSail has issued an HTTP GET request for the URI, which DBpedia has answered with an RDF document describing Beijing.
By default, the Ripple command line will show you some of that information beneath the URI itself.

There's natural language text like comments in various languages:
```
3)  :beijing. rdfs:comment.

  [1]  "北京市（唐音: ペキンし、漢音: ほくけいし、ほっけいし）は、中華人民共和国の首都である。中国の東部、河北省の中央に位置する。古くは大都・燕京・北平とも呼ばれた。現在の行政区画としては直轄市である。世界有数のグローバル都市であり、金融センターとしても高い重要性を持っている。"@ja
  [2]  "Peking eli Beijing on Kiinan kansantasavallan pääkaupunki. Nimessä bei tarkoittaa pohjoista ja jing pääkaupunkia. Suomeksi Beijing tarkoittaa siis pohjoista pääkaupunkia, erotukseksi muualla sijainneista Kiinan pääkaupungeista (vrt. Nanking = eteläinen pääkaupunki). Peking on myös yksi Kiinan neljästä provinssitasolla itsehallinnollisesta kunnasta. Peking on Kiinan kolmanneksi suurin kaupunki Chongqingin ja Shanghain jälkeen."@fi
  [...]
  [14]  "La metropoli di Beijīng (悲京, in lingua cinese, che letteralmente vuol dire \"Capitale del Nord\"), o Pechino come è maggiormente conosciuta in italiano, è la capitale della Repubblica Popolare Cinese. L'intera municipalità ha dimensioni pari a più della metà del Belgio e conta 10 milioni di abitanti. Pechino è la seconda città più popolosa della Cina dopo Shanghai con 11.500.000 residenti. Confina in tutte le direzioni con la provincia dell'Hebei e a sud-est con la municipalità di Tianjin."@it
```
If we want, we can grab just the English-language comment using a filter:
```
4)  :beijing. rdfs:comment. (lang. "en" equal.) require.

  [1]  "Beijing, also known as Peking, is a metropolis in northern China, and the capital of the People's Republic of China. Governed as a municipality under direct administration of the central government, Beijing borders Hebei Province to the north, west, south, and for a small section in the east, and Tianjin Municipality to the southeast. Beijing is one of the Four Great Ancient Capitals of China. Beijing is divided into 14 urban and suburban districts and two rural counties."@en
```

### Finding related things

Apart from natural-language text, there are a number of other resources associated with Beijing through various RDF predicates.  Here are a few:
```
5)  :beijing. dcterms:subject.                                  

  [1]  <http://dbpedia.org/resource/Category:Metropolitan_areas_of_China>
  [2]  <http://dbpedia.org/resource/Category:Independent_cities>
  [3]  <http://dbpedia.org/resource/Category:Capitals_in_Asia>
  [...]
  [18]  <http://dbpedia.org/resource/Category:Beijing>
```
(Informative RDF descriptions omitted from query results from now on).
These are categories of resources which contain Beijing as a topic, in no particular order.
What are some other topics in the same categories?
Evidently, DBpedia provides backlinks from categories to topics, because taking a step forward through the `dcterms:subject` mapping,
and then back again through the inverse mapping,
gives us a number of "related" resources:
```
6)  :beijing. dcterms:subject. dcterms:subject~.

  [1]  dbr:Beijing
  [2]  dbr:One-dog_policy
  [3]  dbr:Beijing_Economic_and_Technological_Development_Area
  [...]
  [678]  dbr:Tianjin
```
You'll notice that Beijing itself is one of the solutions to the query, as we can get back to Beijing through the same `dcterms:subject` statement which took us to its categories.

### Eliminating duplicates

Looking through the query results above, we see that there are a lot of repeated items.
When there are multiple paths to a solution (e.g. through RDF statements that are provided in multiple documents), Ripple will produce that solution more than once.
We can filter out the duplicates using `distinct` (see the [[stream library]]):
```
7)  :beijing. dcterms:subject. dcterms:subject~. distinct.

  [1]  dbr:Beijing
  [2]  dbr:One-dog_policy
  [3]  dbr:Beijing_Economic_and_Technological_Development_Area
  [...]
  [169]  <http://dbpedia.org/resource/Ly%C5%BEbice>
```

### Going farther afield

Why stop at 169 resources?  Let's gather some more data.  First, let's give that `dcterms:subject` construction a name:
```
8)  @list related-topics: dcterms:subject. dcterms:subject~. distinct.
```


### It's a stack!

So far, we have hopped from one resource to the next while ignoring 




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