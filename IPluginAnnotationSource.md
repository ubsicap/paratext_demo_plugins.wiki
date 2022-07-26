# Description
A source of annotations for a particular project

# Events

#### AnnotationsChanged

> EventHandler **AnnotationsChanged**

Raised when annotations are changed.

----

# Properties

#### MaintainSelectionsOnWordBoundaries

> bool **MaintainSelectionsOnWordBoundaries**

Indicates whether selections should stay on word boundaries. That is, if the original selection was on word boundaries then context matching should only return selections on word boundaries.

NOTE: *true to keep selections on word boundaries*

----

# Methods

#### GetAnnotations

> IReadOnlyList<[[IPluginAnnotation]]> **GetAnnotations**([[IVerseRef]] verseRef, string verseUsfm)

Gets all annotations for the specified reference.

Parameter|Description
------------ | -------------
**return value**|all annotations for the verse
**verseRef**|verse reference to find annotations for
**verseUsfm**|usfm of verse to annotate

----

#### GetStyleInfo

> IReadOnlyList<[[AnnotationStyle]]> **GetStyleInfo**(double zoom)

Gets extra CSS definitions. The style names of the returned objects should correspond to the names used in [IPluginAnnotation.StyleName](./IPluginAnnotation#StyleName).

Parameter|Description
------------ | -------------
**zoom**|The current zoom value (where 1.0 represents 100%)

----

*This page is auto-generated. User edits will be lost when regenerated.*
