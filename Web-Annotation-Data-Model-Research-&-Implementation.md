# Web Annotation Data Model Research & Implementation

## Summary for Implementation

Annotation is a JSON object. We will make the "body" field reference to a text inside our web app, and the "target" field to an outer web resource. References will be implemented via the usage of selectors. Selections can be refined by nested usage of selectors.

Reference: https://www.w3.org/TR/annotation-model

Important points from the reference for implementation of annotations for this particular project are listed below. Be aware of the bold text.

## 1.2 Serialization of the Model
The examples throughout the document are serialized as [JSON-LD] using the Context given in Appendix A of the Annotation Vocabulary [annotation-vocab], which is the preferred serialization format. The media type of this format is defined in Section 3 of the Annotation Protocol [annotation-protocol] as `application/ld+json;profile="http://www.w3.org/ns/anno.jsonld"`.

When the only information that is recorded in the annotation is the IRI of a resource, then that IRI is used as the value of the relationship, as in Example 1. When there is more information about the resource, the IRI is the value of the id property of the object which is the value of the relationship, as in Example 2.

## 2. Web Annotation Principles

The Web Annotation Data Model is defined using the following basic principles:
* An Annotation is a rooted, directed graph that represents a relationship between resources.
* There are two primary types of resource that participate in this relationship, Bodies and Targets.
* Annotations have 0 or more Bodies.
* Annotations have 1 or more Targets.
* **The content of the Body resources is related to, and typically "about", the content of the Target resources.**
* Annotations, Bodies and Targets may have their own properties and relationships, typically including creation and descriptive information.
* The intent behind the creation of an Annotation or the inclusion of a particular Body or Target is an important property and represented by a Motivation resource.

The following principles describe additional distinctions regarding the exact nature of Target and Body:
* The Target or Body resource may be more specific than the entity identified by the resource's IRI alone.
* In particular,
  * The Target or Body resource may be a specific segment of the resource.
  * The Target or Body resource may be styled in a specific way.
  * The Target or Body resource may be a specific state of the resource.
  * The Target or Body resource may be included in the Annotation to play a specific role.
  * The Target or Body resource may be any combination of the above.
* The resource with these constraints is a separate resource from the Annotation, Body or Target, and is called a SpecificResource.
* The SpecificResource refers to the source resource and the constraints that make it more specific.
* The identity of the SpecificResource is separate from the descriptions of the constraints.
* The Body resource may be a choice between multiple resources.

## 3.1 Annotations
### Model

Term | Type | Description
-|-|-
@context | Property | The context that determines the meaning of the JSON as an Annotation. The Annotation must have 1 or more @context values and http://www.w3.org/ns/anno.jsonld must be one of them. If there is only one value, then it must be provided as a string.
id | Property | The identity of the Annotation. An Annotation must have exactly 1 IRI that identifies it.
type | Relationship | The type of the Annotation. An Annotation must have 1 or more types, and the Annotation class must be one of them.
Annotation | Class | The class for Web Annotations. The Annotation class must be associated with an Annotation using type.
body | Relationship | The relationship between an Annotation and its Body. There should be 1 or more body relationships associated with an Annotation but there may be 0.
target | Relationship | The relationship between an Annotation and its Target. There must be 1 or more target relationships associated with an Annotation.

### Example

```
EXAMPLE 1: Basic Annotation Model
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno1",
  "type": "Annotation",
  "body": "http://example.org/post1",
  "target": "http://example.com/page1"
}
```

## 3.2.3 Segments of External Resources

Many Annotations involve part of an External Web Resource, rather than its entirety. 

Example Use Case: Dawn wants to describe a particular region of an image. She highlights that area in her client and types in the description. Her client then constructs an IRI with an appropriate fragment component as the target.

It is important to be aware of the consequences of using an IRI with a fragment component, and the restrictions that using them places on implementations.
* IRIs with a fragment component are not compatible with other methods of describing the segment more specifically. For example, it is not possible to describe how to retrieve the correct representation, add style information, or associate a role with the resource, using such IRIs. The method to accomplish these requirements is described in the **"4.2.1 Fragment Selector"** portion of the **"4. Specific Resources"** section.
* As IRIs are considered to be opaque strings, annotation systems may not discover annotations with fragment components when searching by means of the IRI without the fragment. For example, an Annotation with the Target http://example.com/image.jpg#xywh=1,1,1,1 would not be discovered in a simple search for http://example.com/image.jpg, even though it is part of it.

### Example
```
EXAMPLE 4: IRIs with Fragment Components
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno4",
  "type": "Annotation",
  "body": "http://example.org/description1",
  "target": {
    "id": "http://example.com/image1#xywh=100,100,300,300",
    "type": "Image",
    "format": "image/jpeg"
  }
}
```

## 4.2 Selectors

Many Annotations refer to part of a resource, rather than all of it, as the Target. We call that part of the resource a Segment (of Interest). A Selector is used to describe how to determine the Segment from within the Source resource. The nature of the Selector will be dependent on the type of resource, as the methods to describe Segments from various media-types will differ. Multiple Selectors can be given to describe the same Segment in different ways in order to maximize the chances that it will be discoverable later, and that the consuming user agent will be able to use at least one of the Selectors.

Example Use Case: Ramona wants to associate a selection of text in a web page, with a slice of a dataset. She selects both using her client, and creates the Annotation with a SpecificResource that has a Selector for each of the Body and the Target.

### Model
Term | Type | Description
-|-|-
selector | Relationship | The relationship between a Specific Resource and a Selector.There may be 0 or more selector relationships associated with a Specific Resource. Multiple Selectors should select the same content, however some Selectors will not have the same precision as others. Consuming user agents must pick one of the described segments, if they are different.

### Example
```
EXAMPLE 19: Selectors
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno19",
  "type": "Annotation",
  "body": {
    "source": "http://example.org/page1",
    "selector": "http://example.org/paraselector1"
  },
  "target": {
    "source": "http://example.com/dataset1",
    "selector": "http://example.org/dataselector1"
  }
}
```

## 4.2.1 Fragment Selector
As the most well understood mechanism for selecting a Segment is to use the fragment part of an IRI defined by the representation's media type, it is useful to allow this as a description mechanism via a Selector. This allows existing and future fragment specifications to be used with Specific Resources in a consistent way. To be clear about which fragment type is being used, the Selector may refer to the specification that defines it.

Example Use Case: Sally wants to associate part of a video as the description of an image. She selects the time range within the video and clicks that it is describing the target. Her client then creates the Annotation using a SpecificResource with a FragmentSelector and the describing Motivation.

### Model
Term | Type | Description
-|-|-
type | Relationship | The class of the Selector. FragmentSelectors must have exactly 1 type and the value must be FragmentSelector.
FragmentSelector | Class | A resource which describes the Segment through the use of the fragment component of an IRI.
value | Property | The contents of the fragment component of an IRI that describes the Segment. The FragmentSelector must have exactly 1 value property.
conformsTo | Relationship | The relationship between the FragmentSelector and the specification that defines the syntax of the IRI fragment in the value property. The Fragment Selector should have exactly 1 conformsTo link to the specification that defines the syntax of the fragment and must not have more than 1.

It is recommended to use FragmentSelector as a consistent method compatible with other means of describing SpecificResources, rather than using the IRI with a fragment directly. Consuming applications should be aware of both.

The following IRIs are some of the specifications that define the semantics of fragments, and hence may be used with the conformsTo relationship. Other IRIs may also be used.

Name | Fragment Specification | Description
-|-|-
HTML | http://tools.ietf.org/rfc/rfc3236 | [rfc3236] Example: namedSection
PDF | http://tools.ietf.org/rfc/rfc3778 | [rfc3778] Example: page=10&viewrect=50,50,640,480
Plain Text | http://tools.ietf.org/rfc/rfc5147 | [rfc5147] Example: char=0,10
XML | http://tools.ietf.org/rfc/rfc3023 | [rfc3023] Example: xpointer(/a/b/c)
RDF/XML | http://tools.ietf.org/rfc/rfc3870 | [rfc3870] Example: namedResource
CSV | http://tools.ietf.org/rfc/rfc7111 | [rfc7111] Example: row=5-7
Media | http://www.w3.org/TR/media-frags/ | [media-frags] Example: xywh=50,50,640,480
SVG | http://www.w3.org/TR/SVG/ | [SVG11] Example: svgView(viewBox(50,50,640,480))
EPUB3 | http://www.idpf.org/epub/linking/cfi/epub-cfi.html | [cfi] Example: epubcfi(/6/4[chap01ref]!/4[body01]/10[para05]/3:10)

>NOTE
The IRI that uses the fragment may be reconstructed by concatenating the source, a #, and the value. For example, the IRI from the example below would be http://example.org/video1#t=30,60.

### Example
```
EXAMPLE 20: Fragment Selector
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno20",
  "type": "Annotation",
  "body": {
    "source": "http://example.org/video1",
    "purpose": "describing",
    "selector": {
      "type": "FragmentSelector",
      "conformsTo": "http://www.w3.org/TR/media-frags/",
      "value": "t=30,60"
    }
  },
  "target": "http://example.org/image1"
}
```

## 4.2.2 CSS Selector
### Example
```
EXAMPLE 21: CSS Selector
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

## 4.2.3 XPath Selector
### Example
```
EXAMPLE 22: XPath Selector
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno22",
  "type": "Annotation",
  "body": "http://example.org/note1",
  "target": {
    "source": "http://example.org/page1.html",
    "selector": {
      "type": "XPathSelector",
      "value": "/html/body/p[2]/table/tr[2]/td[3]/span"
    }
  }
}
```

## 4.2.5 Text Position Selector
### Example
```
EXAMPLE 24: Text Position Selector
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

## 4.2.9 Refinement of Selection
It may be easier, more reliable or more accurate to specify the segment of interest of a resource as a selection of a selection, rather than as a selection of the complete resource. 

### Example
```
EXAMPLE 29: Refinement of Selection
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno29",
  "type": "Annotation",
  "body": "http://example.org/comment1",
  "target": {
    "source": "http://example.org/page1",
    "selector": {
      "type": "FragmentSelector",
      "value": "para5",
      "refinedBy": {
        "type": "TextQuoteSelector",
        "exact": "Selected Text",
        "prefix": "text before the ",
        "suffix": " and text after it"
      }
    }
  }
}
```

## B. Complete Example

```
EXAMPLE 41: Complete Example
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno38",
  "type": "Annotation",
  "motivation": "commenting",
  "creator": {
    "id": "http://example.org/user1",
    "type": "Person",
    "name": "A. Person",
    "nickname": "user1"
  },
  "created": "2015-10-13T13:00:00Z",
  "generator": {
    "id": "http://example.org/client1",
    "type": "Software",
    "name": "Code v2.1",
    "homepage": "http://example.org/homepage1"
  },
  "generated": "2015-10-14T15:13:28Z",
  "stylesheet": {
    "id": "http://example.org/stylesheet1",
    "type": "CssStylesheet"
  },
  "body": [
    {
      "type": "TextualBody",
      "purpose": "tagging",
      "value": "love"
    },
    {
      "type": "Choice",
      "items": [
        {
          "type": "TextualBody",
          "purpose": "describing",
          "value": "I really love this particular bit of text in this XML. No really.",
          "format": "text/plain",
          "language": "en",
          "creator": "http://example.org/user1"
        },
        {
          "type": "SpecificResource",
          "purpose": "describing",
          "source": {
            "id": "http://example.org/comment1",
            "type": "Audio",
            "format": "audio/mpeg",
            "language": "de",
            "creator": {
              "id": "http://example.org/user2",
              "type": "Person"
            }
          }
        }
      ]
    }
  ],
  "target": {
    "type": "SpecificResource",
    "styleClass": "mystyle",
    "source": "http://example.com/document1",
    "state": [
      {
        "type": "HttpRequestState",
        "value": "Accept: application/xml",
        "refinedBy": {
          "type": "TimeState",
          "sourceDate": "2015-09-25T12:00:00Z"
        }
      }
    ],
    "selector": {
      "type": "FragmentSelector",
      "value": "xpointer(/doc/body/section[2]/para[1])",
      "refinedBy": {
        "type": "TextPositionSelector",
        "start": 6,
        "end": 27
      }
    }
  }
}
```