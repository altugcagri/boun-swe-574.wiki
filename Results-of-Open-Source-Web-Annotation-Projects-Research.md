## 1. Anno4j

There are some web annotation related projects on the web which provides public access to their API's.
One of them which appeared to be popular was Anno4j project. The project has a Apache License Version 2.0 and the main contributors are from University of Passau.
Anno4j claims to provide programmatic access to the W3C Web Annotation Data Model and easy-to-use and extensible Java API that allows creation and querying of annotations in object level. Annotations are transformed to RDF and automatically transmitted to local/remote SPARQL using SPARQL Update functionality.

Github link: https://github.com/anno4j/anno4j

The project has been included in a demo project by placing its dependency in pom.xml. The latest version is 2.4. Maven dependency code is as follows;

```<dependency>```  
      ```<groupId>com.github.anno4j</groupId>```  
      ```<artifactId>anno4j-core</artifactId>```  
      ```<version>2.4</version>```  
```</dependency>```

**Code sample for creation of annotation**

        Anno4j anno4j = new Anno4j();

        // Create the base annotation
        Annotation annotation = anno4j.createObject(Annotation.class);
        //anno4j.setRepository(new SPARQLRepository("http://www.mydomain.com/sparql"));
        //anno4j.setIdGenerator(new MyIDGenerator());

        // formerly annotatedAt
        annotation.setCreated("2019-10-05T17:10:00Z");
        // formerly serializedAt
        annotation.setGenerated("2019-10-05T17:10:00Z");

        Motivation commenting = MotivationFactory.getCommenting(anno4j);
        annotation.addMotivation(commenting);

        // Create the person agent for the annotation
        Person person = anno4j.createObject(Person.class);
        person.setName("A.person");
        annotation.setCreator(person);

        // Create the software agent for the annotation
        Software software = anno4j.createObject(Software.class);
        software.setName("Code v2.1");
        software.setHomepage("http://example.org/agent2/homepage1");
        annotation.setGenerator(software);

        // Create the body
        TextAnnotationBody body = anno4j.createObject(TextAnnotationBody.class);
        body.setFormat("text/plain");
        body.setValue("One of my favourite cities");
        body.setLanguage("en");
        // Adding the body to the annotation object
        Set<Body> bodies = new HashSet<>();
        bodies.add(body);
        annotation.setBodies(bodies);

        // Create the specific resource
        SpecificResource specificResource = anno4j.createObject(SpecificResource.class);

        // Create the selector
        TextPositionSelector textPositionSelector = anno4j.createObject(TextPositionSelector.class);
        textPositionSelector.setStart(4096);
        textPositionSelector.setEnd(4104);

        specificResource.setSelector(textPositionSelector);

        // Create the actual target
        ResourceObject source = anno4j.createObject(ResourceObject.class);
        source.setResourceAsString("http://example.org/source1");

        specificResource.setSource(source);

        Set<Target> targets = new HashSet<>();
        targets.add(specificResource);
        annotation.setTargets(targets); 


Building project has shown that some of its dependencies are somewhat broken and the demo project could not be successfully built and tested. Thus, using this project in `bespoke` application seems to be not an appropriate decision. Searching for other projects has been decided.

## 2. Hypothesis

The Hypothesis API enables you to create applications and services which read or write data from the Hypothesis service. Released API version recommended for all users is Hypothesis API v1.0 which is currently stable.
Hypothesis is released under the 2-Clause BSD License, sometimes referred to as the "Simplified BSD License" or the "FreeBSD License".  

`Latest API Document` : https://h.readthedocs.io/en/latest/api/  
`Hypothesis API Usage Reference` : https://h.readthedocs.io/en/latest/api-reference/v1/#section/Hypothesis-API  
`Hypothesis Github link` : https://github.com/hypothesis/h  

In order to use its API, authorization is required.  
Authorization can be provided by Using `OAuth`, `Access Tokens` and `Client Credentials`.  
For the purpose of proof of concept; personal API token is generated as an easy and quick solution. It is retrieved from [Hypothesis developer page](https://hypothes.is/account/developer) (In order to get to this page, user must be logged in to Hypothesis). 


**Example request:**  

`GET /api HTTP/1.1`  
`Host: hypothes.is`  
`Accept: application/json`  
`Authorization: Bearer $TOKEN`  

After generating the token, 'Create a new annotation' POST request is examined in https://h.readthedocs.io/en/latest/api-reference/#tag/annotations part of the document.  

A spring boot application is created and AnnotationRequest and Annotation Response objects are created based on the request and response samples in the API document.

Annotation Request object simply includes;

public class AnnotationRequest {

    private String uri;
    private Document document;
    private String text;
    private List<String> tags;
    private String group;
    private Object permissions;
    private Target target;
    private List<String> references;
}


Annotation Response object simply includes;

public class AnnotationResponse {

    private String id;
    private String created;
    private String updated;
    private String user;
    private String uri;
    private String text;
    private List<String> tags;
    private String group;
    private Object permissions;
    private ResponseTarget target;
    private Object links;
    private Boolean hidden;
    private Boolean flagged;
    private List<String> references;
    private UserInfo user_info;
}
 
Actual method where the create annotation post request call is made;

    private static final String TOKEN = "6879-Og9g_TKbXaKjGdYY********************";
    private static final String URL = "https://api.hypothes.is/api/annotations";


    public void createAnnotation(){
        Gson gson = new Gson();
        RestTemplate restTemplate = new RestTemplate();
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);
        headers.set("Authorization", "Bearer "+TOKEN);

        AnnotationRequest annotationRequest = AnnotationRequest.builder().uri("http://example.com").build();

        HttpEntity<String> entity = new HttpEntity<>(gson.toJson(annotationRequest),headers);
        String result =  restTemplate.postForObject(URL, entity, String.class);
        log.info(result);
    }


Response printed to console:  

```
{  
   "id":"OIIcUOhLEemtAUcfSvpE7Q",
   "created":"2019-10-06T15:08:57.930755+00:00",
   "updated":"2019-10-06T15:08:57.930755+00:00",
   "user":"acct:testuser@hypothes.is",
   "uri":"http://example.com",
   "text":"",
   "tags":[  

   ],
   "group":"__world__",
   "permissions":{  
      "read":[  
         "acct:testuser@hypothes.is"
      ],
      "admin":[  
         "acct:testuser@hypothes.is"
      ],
      "update":[  
         "acct:testuser@hypothes.is"
      ],
      "delete":[  
         "acct:testuser@hypothes.is"
      ]
   },
   "target":[  
      {  
         "source":"http://example.com"
      }
   ],
   "document":{  
      "title":[  
         "Example Domain"
      ]
   },
   "links":{  
      "html":"https://hypothes.is/a/OIIcUOhLEemtAUcfSvpE7Q",
      "incontext":"https://hyp.is/OIIcUOhLEemtAUcfSvpE7Q/example.com",
      "json":"https://hypothes.is/api/annotations/OIIcUOhLEemtAUcfSvpE7Q"
   },
   "flagged":false,
   "hidden":false,
   "user_info":{  
      "display_name":null
   }
}
```

All available API methods are as follows;

1. Create a new annotation (POST)
2. Search for annotations (GET)
3. Fetch an annotation (GET)
4. Update an annotation (PATCH)
5. Delete an annotation (DELETE)
6. Flag an annotation (PUT)
7. Hide an annotation (PUT)
8. Show an annotation (DEL)

Since there are many endpoints to try, just creating a new annotation has been slightly examined.  
Creation of annotation must be deeply studied for the different media types and selector options such as TextQuoteSelector, RangeSelector and TextPositionSelector.  
In order to decide whether to use Hypothesis in the project or not, user authentication and authorization as well as creating , searching, updating, deleting features should be examined in detail.  

## 3. Elucidate-Server

Elucidate is a Web Annotation server that is compliant with both the W3C Web Annotation Data Model and associated protocol, and the Open Annotation (OA) Data Model. As such, any model that complies with these specifications is considered valid by Elucidate.  
The W3C Web Annotation specification also provides a protocol that defines the interaction between a client and a server. The OA Web Annotation specification provides no such protocol. Instead, Elucidate utilizes the same W3C Web Annotation protocol for OA interactions.  
Elucidate Server and its dependencies are written in pure Java, and is designed to work with PostgreSQL by default. It is built With Spring Framework, Jackson ,JSONLD-JAVA, JSON Schema Validator, Liquibase. Elucidate is licensed under the MIT License.   


### Usage of Elucidate Annotation Server

_**Create Request**_

```
POST http://example.org/w3c/mycontainer/ HTTP/1.1

Accept: application/ld+json; profile="http://www.w3.org/ns/anno.jsonld"
Content-Type: application/ld+json; profile="http://www.w3.org/ns/anno.jsonld"

{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "type": "Annotation",
  "body": {
    "type": "TextualBody",
    "value": "I like this page!"
  },
  "target": "http://www.example.com/index.html"
}
```


_**Create Response**_

```
HTTP/1.1 201 CREATED

Allow: PUT,GET,OPTIONS,HEAD,DELETE
Content-Type: application/ld+json;charset=UTF-8
ETag: W/"797c2ee5253966de8882f496c25dd823"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Location: http://example.org/w3c/my-container/my-annotation
Vary: Origin, Accept

{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/w3c/my-container/my-annotation",
  "type": "Annotation",
  "body": {
    "type": "TextualBody",
    "value": "I like this page!"
  },
  "target": "http://www.example.com/index.html",
}
```

_**Fetch Request**_

```
GET http://example.org/w3c/my-container/my-annotation HTTP/1.1

Accept: application/ld+json; profile="http://www.w3.org/ns/anno.jsonld"
```


_**Fetch Response**_

```
HTTP/1.1 200 OK

Allow: PUT,GET,OPTIONS,HEAD,DELETE
Content-Type: application/ld+json;charset=UTF-8
ETag: W/"797c2ee5253966de8882f496c25dd823"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Vary: Accept

{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/w3c/my-container/my-annotation",
  "type": "Annotation",
  "body": {
    "type": "TextualBody",
    "value": "I like this page!"
  },
  "target": "http://www.example.com/index.html",
}
```

_**Update Request**_

```
PUT http://example.org/w3c/my-container/my-annotation HTTP/1.1

Accept: application/ld+json; profile="http://www.w3.org/ns/anno.jsonld"
Content-Type: application/ld+json; profile="http://www.w3.org/ns/anno.jsonld"
If-Match: 797c2ee5253966de8882f496c25dd823

{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/w3c/mycontainer/anno1",
  "type": "Annotation",
  "created": "2015-01-31T12:03:45Z",
  "body": {
    "type": "TextualBody",
    "value": "I don't like this page!"
  },
  "target": "http://www.example.com/index.html"
}
```

_**Update Response**_

```
HTTP/1.1 200 OK

Allow: PUT,GET,OPTIONS,HEAD,DELETE
Content-Type: application/ld+json;charset=UTF-8
ETag: W/"24d535a13f2c16e2701bf46b11407cea"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Vary: Origin, Accept

{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/w3c/my-collection/my-annotation",
  "type": "Annotation",
  "body": {
    "type": "TextualBody",
    "value": "I like this page!"
  },
  "target": "http://www.example.com/index.html"
}
```

_**Delete Request**_

```
DELETE http://example.org/w3c/my-container/my-annotation HTTP/1.1

If-Match: 24d535a13f2c16e2701bf46b11407cea
```

_**Delete Response**_

```
HTTP/1.1 204 No Content
```


_**Search**_  

All search results are returned as Annotation Containers. 


**`List of Request Parameters`**  
 
`fields` -> The fields within body that the value parameter is targeting.  
`value` -> The value (usually a URI) that the defined fields will be searched for.  
`strict` -> If true, the defined value must match the defined fields exactly. Otherwise, the value is treated as a prefix. If unspecified, defaults to false.  
`xywh` -> If specified, returns only results that intersect with the defined spatial dimensions.  
`t`-> If specified, returns only results that intersect with the defined temporal dimensions.  
`creator` -> If specified, returns only results that where the body has a creator with the provided IRI.  
`generator` -> If specified, returns only results that where the body has a generator with the provided IRI.  


```
Search By body  
Base URL: GET http://example.org/w3c/services/search/body HTTP/1.1
```

```
Search by target  
Base URL: GET http://example.org/w3c/services/search/target HTTP/1.1
```

```
Search by creator  
Base URL: GET http://example.org/w3c/services/search/creator HTTP/1.1
```

```
Search by generator  
Base URL: GET http://example.org/w3c/services/search/generator HTTP/1.1
```

```
Search by created, modified, generated   
Base URL: GET http://example.org/w3c/services/search/temporal HTTP/1.1
```


_**Annotation Containers Create Request**_

```
POST http://example.org/w3c/ HTTP/1.1

Accept: application/ld+json; profile="http://www.w3.org/ns/anno.jsonld"
Content-Type: application/ld+json; profile="http://www.w3.org/ns/anno.jsonld"

{
  "@context": [
    "http://www.w3.org/ns/anno.jsonld",
    "http://www.w3.org/ns/ldp.jsonld"
  ],
  "type": [
    "BasicContainer",
    "AnnotationCollection"
  ],
  "label": "A Container for Web Annotations"
}
```

_**Annotation Containers Create Response**_

```
HTTP/1.1 201 CREATED

Accept-Post: application/ld+json; profile="http://www.w3.org/ns/anno.jsonld", text/turtle
Allow: POST,GET,OPTIONS,HEAD
Content-Location: http://example.org/w3c/my-container/
Content-Type: application/ld+json;charset=UTF-8
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type", <http://www.w3.org/TR/annotation-protocol/>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Location: http://example.org/w3c/my-container/
Vary: Origin, Accept, Prefer

{
  "@context": [
    "http://www.w3.org/ns/anno.jsonld",
    "http://www.w3.org/ns/ldp.jsonld"
  ],
  "id": "http://example.org/w3c/my-container/",
  "type": [
    "BasicContainer",
    "AnnotationCollection"
  ],
  "label": "A Container for Web Annotations",
  "first": {
    "type": "AnnotationPage",
    "as:items": {
      "@list": []
    },
    "partOf": "http://example.org/w3c/my-container/",
    "startIndex": 0
  },
  "last": "http://example.org/w3c/my-container/?page=0&desc=1",
  "total": 0
}
```

_**Annotation Containers Fetch Request**_

```
GET http://example.org/w3c/my-container/ HTTP/1.1

Accept: application/ld+json; profile="http://www.w3.org/ns/anno.jsonld"

```

_**Annotation Containers Fetch Response**_

```

HTTP/1.1 200 OK

Accept-Post: application/ld+json; profile="http://www.w3.org/ns/anno.jsonld", text/turtle
Allow: POST,GET,OPTIONS,HEAD
Content-Location: http://example.org/w3c/my-container/
Content-Type: application/ld+json;charset=UTF-8
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type", <http://www.w3.org/TR/annotation-protocol/>; rel="http://www.w3.org/ns/ldp#constrainedBy"
Vary: Accept,Prefer

{
  "@context": [
    "http://www.w3.org/ns/anno.jsonld",
    "http://www.w3.org/ns/ldp.jsonld"
  ],
  "id": "http://example.org/w3c/my-container/",
  "type": [
    "BasicContainer",
    "AnnotationCollection"
  ],
  "label": "A Container for Web Annotations",
  "first": {
    "type": "AnnotationPage",
    "as:items": {
      "@list": []
    },
    "partOf": "http://example.org/w3c/my-container/",
    "startIndex": 0
  },
  "last": "http://example.org/w3c/my-container/?page=0&desc=1",
  "total": 0
}
```


