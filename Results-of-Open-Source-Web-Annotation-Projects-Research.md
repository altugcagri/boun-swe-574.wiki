## Anno4j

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


