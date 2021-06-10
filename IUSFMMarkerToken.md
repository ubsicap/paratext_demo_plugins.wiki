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

#### VerseRef

> [[IVerseRef]] Paratext.PluginInterfaces.IUSFMToken.**VerseRef**

Current verse reference 

----

#### VerseOffset

> int Paratext.PluginInterfaces.IUSFMToken.**VerseOffset**

Character offset of start of token in verse 

----

#### IsSpecial

> bool Paratext.PluginInterfaces.IUSFMToken.**IsSpecial**

True if the token is part of a special indivisible group of tokens (link, category, or chapter/verse alternate/publishable) 

----

#### IsFigure

> bool Paratext.PluginInterfaces.IUSFMToken.**IsFigure**

True if the token is part of a figure. 

----

#### IsFootnoteOrCrossReference

> bool Paratext.PluginInterfaces.IUSFMToken.**IsFootnoteOrCrossReference**

True if the token is part of a footnote or cross reference 

----

#### IsScripture

> bool Paratext.PluginInterfaces.IUSFMToken.**IsScripture**

Determines if the token is in Scripture (includes chapter/verse numbers) 

----

#### IsMetadata

> bool Paratext.PluginInterfaces.IUSFMToken.**IsMetadata**

Determines if the token is metadata (as opposed to publishable material) 

----

#### IsPublishableVernacular

> bool Paratext.PluginInterfaces.IUSFMToken.**IsPublishableVernacular**

Determines if the token is in publishable (not metadata) vernacular material 

----

*This page is auto-generated. User edits will be lost when regenerated.*
