This document explains what is Wikidata and how to use the Wikidata API.

# About Wikidata
WikiData is an open-source and free-to-use knowledge platform that provides structured and semantic data. WikiData acts as a central storage of the structured data for its sibling projects including Wikipedia, Wikivoyage, Wikisource and so on. The content of Wikidata is available under a free license, structured in standard formats, and can be interlinked to other open data sets on the linked web.

More information about Wikidata can be found [in here.](https://www.wikidata.org/wiki/Wikidata:Introduction)

## How WikiData Works
As mentioned above, Wikidata is a central storage repository that can be accessed by others, such as the wikis maintained by the Wikimedia Foundation. Content loaded dynamically from Wikidata does not need to be maintained in each individual wiki project. For example, statistics, dates, locations and other common data can be centralized in Wikidata.

The data repository of Wikidata consists of items that has a unique ID, a label, a description and number of aliases. The unique ID of an item begins with a "Q" followed by a number. Items also have some properties and values. A property of an item begins with a "P" followed by a number. For example;


| Item (Q42)   | Property (P69) | Value (Q691283)   |
|--------------|----------------|-------------------|
| Douglas Adams| educated at    | St John's College |


As seen above, value of a property is also and item with a Q-identifier and that how the wikis are linked to each other. 

***

# Wikidata API (The MediaWiki API)
There are a set of [java clients](https://www.mediawiki.org/wiki/API:Client_code#Java) to use wiki data apis. Among these client libraries one of the most used is Wikidata Toolkit.

## Wikidata Toolkit
The Wikidata Toolkit is an open-source Java library for using data from Wikidata and other Wikibase sites.

There are two main ways of using Wikidata Toolkit right now:

* As a Java library to process Wikidata content in your application
* As a stand-alone command-line client to process Wikidata content

Wikidata Toolkit can be downloaded from [this maven repository.](https://search.maven.org/artifact/org.wikidata.wdtk/wdtk-client/0.9.0/jar)

## Usage
The current release of Wikidata Toolkit is version 0.9.0. It can be used with Maven as shown below.

```xml
<dependency>
    <groupId>org.wikidata.wdtk</groupId>
    <artifactId>wdtk-dumpfiles</artifactId>
    <version>0.9.0</version>
</dependency>
```

This dependency requires Java 8 or above or a recent version of the Android SDK.

Currently, the following Maven modules (artifacts) are available:

* wdtk-wikibaseapi: Reading and writing data to Wikidata or any other Wikibase site via the MediaWiki action API. This can be used to write Java-based bots for Wikidata, or simply to fetch some live data in a program. Example programs on how to read and write data with this library.
* wdtk-dumpfiles: Downloading and processing dumpfiles. As shown in the examples, this can be used to get Java access to all Wikidata.org data. It could also be used to download and process XML dumpfiles for arbitrary MediaWiki projects, especially for the Wikimedia projects that publish dumps at dumps.wikimedia.org. However, this access would be on the wikitext level; a parser for MediaWiki wikitext is not included.
* wdtk-datamodel: Representing Wikibase data in Java. This is an implementation of the Wikibase datamodel as used by Wikidata and other Wikibase sites. It also includes all code needed to convert back and forth between the standard JSON format and Java objects.
* wdtk-rdf: Code for serializing Wikibase data in RDF, the W3C Resource Description Format.
* wdtk-storage: Custom data structures that are used by Wikidata Toolkit for storing data in memory.
* wdtk-util: Utility code that is not specific to any of the other modules. Most likely, you want to use wdtk-wikibaseapi and/or wdtk-dumpfiles at the current stage (they depend on other modules, which will be downloaded automatically). You could also use wdtk-datamodel alone to represent Wikibase data in your application. However, be aware that some API details may still change until the first stable release.

Related jars can be downloaded manually from Maven Central.

## Implementation
The code block given below gets entities from the API and prints basic information about the entities to the console:

`import java.util.Collections;
  import java.util.List;
  import org.wikidata.wdtk.datamodel.interfaces.PropertyIdValue;
  import org.wikidata.wdtk.wikibaseapi.WbSearchEntitiesResult;
  import org.wikidata.wdtk.wikibaseapi.WikibaseDataFetcher;
  import org.wikidata.wdtk.wikibaseapi.apierrors.MediaWikiApiErrorException;
  
  public class CustomExample {
  
    public static void main(String[] args) throws MediaWikiApiErrorException {
  
      printDocumentation();
      final WikibaseDataFetcher wbdf = WikibaseDataFetcher.getWikidataDataFetcher();
  
      // Only site links from English Wikipedia:
      wbdf.getFilter().setSiteLinkFilter(Collections.singleton("enwiki"));
  
      // Only labels in French:
      wbdf.getFilter().setLanguageFilter(Collections.singleton("en"));
  
      // No statements at all:
      wbdf.getFilter().setPropertyFilter(Collections.<PropertyIdValue>emptySet());
  
      final List<WbSearchEntitiesResult> entitiesResults = wbdf.searchEntities("Climate Change");
  
      for (WbSearchEntitiesResult result : entitiesResults) {
        System.out.println("******************************");
        System.out.println("Successfully retrieved data for: " + result.getEntityId());
        System.out.println("Title:  " + result.getTitle());
        System.out.println("Label:  " + result.getLabel());
        System.out.println("Url:  " + result.getUrl());
      }
    }
  
    public static void printDocumentation() {
      System.out.println("********************************************************************");
      System.out.println("*** Wikidata Toolkit: CustomExample");
      System.out.println("*** ");
      System.out.println("*** This program fetches individual data using the wikidata.org API.");
      System.out.println("*** It does not download any dump files.");
      System.out.println("********************************************************************");
    }
  }`

Here's the result from the code above:

`               ********************************************************************
		*** Wikidata Toolkit: CustomExample
		*** 
		*** This program fetches individual data using the wikidata.org API.
		*** It does not download any dump files.
		********************************************************************
		******************************
		Successfully retrieved data for: Q125928
		Title:  Q125928
		Label:  climate change
		Url:  //www.wikidata.org/wiki/Q125928
		******************************
		Successfully retrieved data for: Q7942
		Title:  Q7942
		Label:  global warming
		Url:  //www.wikidata.org/wiki/Q7942
		******************************
		Successfully retrieved data for: Q27701830
		Title:  Q27701830
		Label:  Climate Change
		Url:  //www.wikidata.org/wiki/Q27701830
		******************************
		Successfully retrieved data for: Q58392920
		Title:  Q58392920
		Label:  Climate change
		Url:  //www.wikidata.org/wiki/Q58392920
		******************************
		Successfully retrieved data for: Q57395548
		Title:  Q57395548
		Label:  Climate Change
		Url:  //www.wikidata.org/wiki/Q57395548
		******************************
		Successfully retrieved data for: Q57126198
		Title:  Q57126198
		Label:  Climate change
		Url:  //www.wikidata.org/wiki/Q57126198
		******************************
		Successfully retrieved data for: Q58222839
		Title:  Q58222839
		Label:  Climate Change
		Url:  //www.wikidata.org/wiki/Q58222839`

According to information above, we can make request to wikipedia api. [This API](https://en.wikipedia.org/api/rest_v1/#/) provides cacheable and straightforward access to Wikimedia content and data, in machine-readable formats. For example the request below can be created a simple java rest client:

`curl -X POST --header 'Content-Type: multipart/form-data' --header 'Accept: text/html; charset=utf-8; profile="https://www.mediawiki.org/wiki/Specs/HTML/2.1.0"' -F  -F html=html -F csrf_token=1111 -F  -F  -F   'https://en.wikipedia.org/api/rest_v1/page/html/Climate_Change'`

Which returns an HTML page. According to these informations a Wikidata client should be created under the project as a module or a library.