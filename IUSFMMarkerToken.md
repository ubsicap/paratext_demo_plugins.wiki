# Description
A token representing a Standard Format marker. Typically this will be a marker defined in the current USFM standard, though custom additions and MarkerType.Unknown types are also possible. 

# Properties

#### Type

> MarkerType **Type**

----

#### Marker

> string **Marker**

Marker of the token (excluding the leading backslash) 

----

#### Attributes

> IEnumerable<[[IUSFMAttribute]]> **Attributes**

Any attributes associated with this marker 

----

#### Data

> string **Data**

Token data of token. null if not applicable. 

----

#### EndMarker

> string **EndMarker**

End marker (excluding the leading backslash), null if not applicable 

----

*This page is auto-generated. User edits may be lost when updated.*
