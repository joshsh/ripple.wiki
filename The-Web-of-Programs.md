One of the distinguishing features of Ripple is that it can be easily embedded in the Web of Data or in local triple stores, allowing you to build up a network of interlinked programs, and to build on programs others have written, simply by referencing their URIs.  When you execute a Ripple program, it is drawn into the programming environment incrementally as it runs.

Similarly to surfing the Web, discovering and executing programs in Ripple is effortless, but publishing new content on the Web requires a little more effort and planning.  As with HTML web pages, there are many strategies for getting the data out there.  The following will illustrate a file-based approach which follows a basic recipe for [serving static RDF files](http://www4.wiwiss.fu-berlin.de/bizer/pub/LinkedDataTutorial/#staticRDF) on the Web.

## Step 1: pick a namespace

In order to make your programs into Linked Data, you need to know the base URI, or namespace where you intend to publish them on the Web.  "Hash" namespaces make things simple from a data publishing point of view.  For example, this tutorial uses the namespace `http://ripple.fortytwo.net/code/2011/06/publishingExamples#`.  At the Ripple command line, make this the default namespace using the `@prefix` directive (see [[Commands]]):

```
@prefix : <http://ripple.fortytwo.net/code/2011/06/publishingExamples#>
```

Modify the above to use your chosen namespace.

## Step 2: prepare a script

Once you have some Ripple code you would like to publish on the Web, pare it down to a number of prefix and program definitions (i.e. `@prefix` and `@list` commands) and make sure it works in isolation from everything else you may have typed in at the command line.  For example, here's a script you can paste in (including the default namespace definition) to a fresh Ripple command line session:

```
@prefix : <http://ripple.fortytwo.net/code/2011/06/publishingExamples#>
@prefix dbp: <http://dbpedia.org/resource/>

@list months: dbp:January dbp:February dbp:March dbp:April dbp:May dbp:June dbp:July dbp:August dbp:September dbp:October dbp:November dbp:December

@list language month-names: :months (rdfs:label. (lang. language equal.) require.) map.
```

If you're using [[LinkedDataSail]] (the default), you should now be able to test your programs locally, the output of which will look like this:

```
7)  :months each.

  [1]  dbp:January
  [2]  dbp:February
  [3]  dbp:March
  [4]  dbp:April
  [5]  dbp:May
  [6]  dbp:June
  [7]  dbp:July
  [8]  dbp:August
  [9]  dbp:September
  [10]  dbp:October
  [11]  dbp:November
  [12]  dbp:December

8)  "fr" :month-names.

  [1]  ("Janvier"@fr "Février"@fr "Mars (mois)"@fr "Avril"@fr "Mai"@fr "Juin"@fr "Juillet"@fr "Août"@fr "Septembre"@fr "Octobre"@fr "Novembre"@fr "Décembre"@fr)
```

When you are satisfied that your programs behave as they should, proceed to...

## Step 3: dump your script to an RDF/XML file

In order to prepare the RDF data for publishing, we will re-start Ripple using a configuration which causes all of its data to be saved to a file.  Here's an example configuration, which you might save as the file `publishing.props`:

```
# Create a temporary store into which to paste the data
net.fortytwo.ripple.demo.sailType = org.openrdf.sail.memory.MemoryStore

# Put pasted data into a temporary file
net.fortytwo.ripple.demo.memoryStorePersistFile = /tmp/ripple-tmp.rdf
net.fortytwo.ripple.demo.memoryStorePersistFileFormat = rdfxml
```

Now start Ripple using the configuration you have just created:

```
./ripple.sh publishing.props
```

At the Ripple, command line, paste in the script you created for Step 2, followed by a `@quit` command:

```
@prefix : <http://ripple.fortytwo.net/code/2011/06/publishingExamples#>
@prefix dbp: <http://dbpedia.org/resource/>

@list months: dbp:January dbp:February dbp:March dbp:April dbp:May dbp:June dbp:July dbp:August dbp:September dbp:October dbp:November dbp:December

@list language month-names: :months (rdfs:label. (lang. language equal.) require.) map.

@quit
```

If you now open the file `/tmp/ripple-tmp.rdf` (or whatever you have used in your configuration), you should see an RDF/XML representation of your programs.  Now we're on the home stretch.

## Step 4: publish the RDF/XML file on the Web

All we have left to do is to actually get the generated RDF/XML file to a Web-accessible location, and to make sure that it is served as RDF/XML content.  Please see the above-mentioned resource on [serving static RDF files](http://www4.wiwiss.fu-berlin.de/bizer/pub/LinkedDataTutorial/#staticRDF) for details.

For example, to publish the above at ripple.fortytwo.net, the following commands were used:

```
mkdir -p ~/Dropbox/hosts/ripple.fortytwo.net/code/2011/06
mv /tmp/ripple-tmp.rdf ~/Dropbox/hosts/ripple.fortytwo.net/code/2011/06/publishingExamples.rdf
vim ~/Dropbox/hosts/ripple.fortytwo.net/code/2011/06/.htaccess
```

The `.htaccess` file looks like this:

```
# Rewrite engine setup
RewriteEngine On
RewriteBase /code/2011/06/

# Rewrite rule to serve RDF/XML content from the vocabulary URI
RewriteRule ^rippleSailExamples$ rippleSailExamples.rdf
RewriteRule ^publishingExamples$ publishingExamples.rdf
```

You will have succeeded in publishing your programs when an HTTP GET for the default namespace you chose earlier results in the RDF/XML file being served to you with the `application/rdf+xml` MIME type, e.g.

```bash
wget http://ripple.fortytwo.net/code/2011/06/publishingExamples#
--2011-06-16 07:08:35--  http://ripple.fortytwo.net/code/2011/06/publishingExamples
Resolving ripple.fortytwo.net... 184.73.7.43
Connecting to ripple.fortytwo.net|184.73.7.43|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 38481 (38K) [application/rdf+xml]
Saving to: `publishingExamples'

100%[======================================>] 38,481      28.1K/s   in 1.3s    

2011-06-16 07:08:38 (28.1 KB/s) - `publishingExamples' saved [38481/38481]
```

## Step 5: fetch your programs in Ripple

If all has gone well, you should now be able to type the following into a fresh Ripple-on-LinkedDataSail session and (after a few moments) get the expected output:

```
@prefix test: <http://ripple.fortytwo.net/code/2011/06/publishingExamples#>
"fr" test:month-names.
```

What has just happened?  By applying `test:month-names` in the above expression, you have asked Ripple to dereference the URI `http://ripple.fortytwo.net/code/2011/06/publishingExamples#month-names` for you and execute the RDF list you get back as a Ripple program.
Anyone in the world can now execute this program, and link to it in their own programs.
