## 1. Anno4j

There are some web annotation related projects on the web which provides public access to their API's.
One of them which appeared to be popular was Anno4j project. The project has a Apache License Version 2.0 and the main contributors are from University of Passau.
Anno4j claims to provide programmatic access to the W3C Web Annotation Data Model and easy-to-use and extensible Java API that allows creation and querying of annotations in object level. Annotations are transformed to RDF and automatically transmitted to local/remote SPARQL using SPARQL Update functionality.

Github link: https://github.com/anno4j/anno4j

### Anno4j - Proof of Concept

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


