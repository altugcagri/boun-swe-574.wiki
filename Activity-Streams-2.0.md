# Introduction

An "Activity" is a semantic description of an action. Goal of Activity Stream 2.0 is to specify a JSON-based syntax which can express metadata about activities in a human friendly version but machine-processable.

Activity Stream 2.0 is suitable as a social data syntax.

The first version was published in May 2011. Some of the differences from the first version is listed below for the current version (2.0):

* Multi-lingual representation of activities
* Unification of "verb" and "objectType" to "type"
* Removal of activity types and object types that weren't core to social use cases
* Introduction of the Link type for richly-described links
* Incorporation of audience targeting into the core spec
* The generalized "Undo" activity type, so all activities can be undone
* Consistent collection and paging representation
* Formalizing the namespace of the base vocabulary of object types and activity types
* Extensibility framework for other types and properties
* Compatibility with JSON-LD

# Serialization

Activity Streams 2.0 documents must be serialized using the UTF-8 character encoding. An Activity Streams Document is a JSON document whose root value is an Activity Streams Object of any type, including a Collection, and whose MIME media type is " application/activity+json".

# JSON-LD

JSON-LD uses the special @context property to define the processing context. The value of the @context property is defined by the [JSON-LD] specification. Implementations producing Activity Streams 2.0 documents should include a @context property with a value that includes a reference to the normative Activity Streams 2.0 JSON-LD @context definition using the URL " https://www.w3.org/ns/activitystreams". Implementations may use the alternative URL " http://www.w3.org/ns/activitystreams" instead. This can be done using a string, object, or array.

## Context with a string

```
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "A note",
  "type": "Note",
  "content": "My dog has fleas."
}
```
## Context with an object

```
{
  "@context": {
     "@vocab": "https://www.w3.org/ns/activitystreams",
     "ext": "https://canine-extension.example/terms/",
     "@language": "en"
  },
  "summary": "A note",
  "type": "Note",
  "content": "My dog has fleas.",
  "ext:nose": 0,
  "ext:smell": "terrible"
}
```
