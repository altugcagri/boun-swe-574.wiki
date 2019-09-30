## The Explanation of Web Annotation Data Model

An annotation is a web resource which provides association of meta-information to resources. Traditionally, it's a practice among readers to underline text, highlight sections or write comments in the margins. Readers may explain their opinions via such annotations. Since authors or publishers of content cannot censor people, they can express their thoughts freely.

Web Annotation is a standard for creating similar annotations on the web content. It's standardized by the W3C Web Annotation Working Group. It reuses concepts and tools from Semantic Web. W3C web annotation data model(WADL)'s objective is to bring a general format to web annotation so that they can be interoperable.

The specification od W3C provides a specific JSON format for ease of creation and consumption of annotations. An annotation is a rooted directed graph that establishes relationships among resources. A resource can be either a body or a target. Typically, an annotation has a single body, which is a comment or other descriptive resource, and a single target that the Body is somehow "about". The Annotation likely also has additional descriptive properties. 

_Example Use Case: Ali has written a post that makes a comment about a particular web page. His client creates an annotation with the post as the body resource, and the web page as the target resource._

Since resources are distributed on the web, they are identified using IRI (Internationalized Resource Identifier). Users often want to select part of a resource and not the entire content at the IRI. This is called Segment (of Interest). A Selector is used to extract the segment from a resource. For example, selectors are available to select some region of an image; an exact quote; content that matches a CSS or XPath rule; some text by its start and end positions; and so on.

### Model

| Term  | Type  | Description  |
|---|---|---|
|  **@context** | Property  | The context that determines the meaning of the JSON as an Annotation.The Annotation must have 1 or more @context values and http://www.w3.org/ns/anno.jsonld must be one of them. If there is only one value, then it must be provided as a string.  |
|  **id** | Property  | The identity of the Annotation.An Annotation must have exactly 1 IRI that identifies it.  |
| **type**  | Relationship  | The type of the Annotation.An Annotation must have 1 or more types, and the Annotation class must be one of them.  |
| **Annotation**  |  Class |  The class for Web Annotations.The Annotation class must be associated with an Annotation using type. |
| **body** | Relationship  | The relationship between an Annotation and its Body.There should be 1 or more body relationships associated with an Annotation but there may be 0.  |
| **target**  |  Relationship	 |  The relationship between an Annotation and its Target.There must be 1 or more target relationships associated with an Annotation. |


## W3C Recommendations for Web Annotation

`Web Annotation Data Model, REC`: Describes the underlying Annotation Abstract Data Model as well as a JSON-LD serialization.

`Web Annotation Vocabulary, REC`: The Vocabulary which underpins the Web Annotation Data Model. 

`Web Annotation Protocol, REC`: The HTTP API for publishing, syndicating, and distributing Web Annotation. 
 
`Embedding Web Annotation in HTML, WG Note`: Various ways annotations can be added to an HTML file using current specifications like JSON-LD or RDFa. 

`Selectors and States, WG Note`: An extract from Web Annotation Data Model to make the use of these classes easier and more broadly usable by other specifications. 


## Examples of Web Annotation Models

```json
EXAMPLE 1: Basic Annotation Model
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno1",
  "type": "Annotation",
  "body": "http://example.org/post1",
  "target": "http://example.com/page1"
}
```

```json
EXAMPLE 2: Typing of Body and Target
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno3",
  "type": "Annotation",
  "body": {
    "id": "http://example.org/video1",
    "type": "Video"
  },
  "target": {
    "id": "http://example.org/website1",
    "type": "Text"
  }
}
```

```json
EXAMPLE 3: Choice
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno10",
  "type": "Annotation",
  "body": {
    "type": "Choice",
    "items": [
      {
        "id": "http://example.org/note1",
        "language": "en"
      },
      {
        "id": "http://example.org/note2",
        "language": "fr"
      }
    ]
  },
  "target": "http://example.org/website1"
}
```

```json
EXAMPLE 4: Text Position Selector
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno24",
  "type": "Annotation",
  "body": "http://example.org/review1",
  "target": {
    "source": "http://example.org/ebook1",
    "selector": {
      "type": "TextPositionSelector",
      "start": 412,
      "end": 795
    }
  }
}
```

```json
EXAMPLE 5: CSS Selector
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno21",
  "type": "Annotation",
  "body": "http://example.org/note1",
  "target": {
    "source": "http://example.org/page1.html",
    "selector": {
      "type": "CssSelector",
      "value": "#elemid > .elemclass + p"
    }
  }
}
```

```json
EXAMPLE 6: Multiple Bodies or Targets
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno9",
  "type": "Annotation",
  "body": [
    "http://example.org/description1",
    {
      "type": "TextualBody",
      "value": "tag1"
    }
  ],
  "target": [
    "http://example.org/image1",
    "http://example.org/image2"
  ]
}
```


```json
EXAMPLE 7: Textual Body
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno5",
  "type": "Annotation",
  "body": {
    "type" : "TextualBody",
    "value" : "<p>j'adore !</p>",
    "format" : "text/html",
    "language" : "fr"
  },
  "target": "http://example.org/photo1"
}
```


## Related work

Hypothesis - Annotation of the web, with anyone, anywhere. 

Europeana Labs - Transform cultural heritage of europe and make it easier to use.
 
Apache Annotator - Provides annotation enabling code for browsers, servers, humans.
 
Open Annotation - Previous data model that lead to W3C WADL. 

Annotorious - One such plugin for image annotation. 

Pundit Annotator -  Based on AngularJS and comes with open source client code which can be downloadable. 

Annotator is being used in many projects: Hypothes.is, Harvard's Open Video Annotation Project, EdX, MIT's Annotation Studio, WritingPod, Crunched Book and many more. 


## The challenges for Web Annotation

Interoperability is a challenge because annotations created with one tool are not always compatible with another. Exporting annotations from one and importing into another successfully should be possible. When a browser has multiple tools installed, these tools should coexist in terms creating, editing and anchoring annotations. One study annotated a webpage with both Hypothesis and Pundit. It then found that the tools are incompatible and somewhat conflicting.







