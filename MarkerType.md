# Description
The type of marker a [[IUSFMMarkerToken]] represents 

# Values

#### Book

A marker (always "id") whose [IUSFMMarkerToken.Data](../IUSFMMarkerToken#Data) specifies a canonical or deuterocanonical book or other standard book supported by Paratext. 

----

#### Chapter

A marker (always "c") whose [IUSFMMarkerToken.Data](../IUSFMMarkerToken#Data) specifies a chapter number. 

----

#### Verse

A marker (always "v") whose [IUSFMMarkerToken.Data](../IUSFMMarkerToken#Data) specifies a verse number, verse bridge, or sub-verse segment. 

----

#### Paragraph

A marker that is to be treated as the start of a paragraph or other line-breaking division (such as a new line of poetry). 

----

#### Character

A marker that applies special formatting or significance to a series of characters within a paragraph. (These can be nested within surrounding character styles.) 

----

#### Note

A footnote or cross-reference marker. 

----

#### End

A marker that indicates the end of a Character or Note. 

----

#### Milestone

A marker that indicates a "milestone" corresponding to the start of a span of text. Milestone type markup is required when a document has two or more structures that interact in a non-hierarchical manner. Although not strictly required, when present the "sid" attribute ([IUSFMMarkerToken.Attributes](../IUSFMMarkerToken#Attributes) and IUSFMAttributeToken) can be used to unambiguously associate a milestone start with its corresponding MilestoneEnd. The end may not occur in the same paragraph as the start location. 

----

#### MilestoneEnd

A marker that indicates a "milestone" corresponding to the end of a span of text. Milestone. 

----

#### Unknown

A marker that is unexpected/undefined. Outside of the context of notes, these will typically be treated as paragraph markers. 

----

*This page is auto-generated. User edits will be lost when regenerated.*
