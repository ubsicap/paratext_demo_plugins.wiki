# Description
An object representing a selection in the Scripture text 

# Properties

#### VerseRefStart

> [[IVerseRef]] **VerseRefStart**

The verse where the selection starts. 

----

#### VerseRefEnd

> [[IVerseRef]] **VerseRefEnd**

The verse where the selection ends. 

----

#### SelectedText

> string **SelectedText**

The selected text represented by this object. Can be an empty string (representing an insertion point). 

----

#### Offset

> int **Offset**

The character offset (in the raw USFM data) starting from the point before the \v (i.e., the slash is the 0th character). 

----

#### BeforeContext

> string **BeforeContext**

The raw USFM text preceding the SelectedText (typically the entirety of the verse represented by VerseRefStart up to Offset). 

----

#### AfterContext

> string **AfterContext**

The raw USFM text following the SelectedText (typically the remainder of the verse represented by VerseRefEnd). 

----

# Methods
#### Selection

> **Selection**([[IVerseRef]] verseRefStart, [[IVerseRef]] verseRefEnd, string selectedText, int offset, string beforeContext, string afterContext)

Creates an object representing a selection in the Scripture text. 

Parameter|Description
------------ | -------------
verseRefStart|The verse where the selection starts.
verseRefEnd|The verse where the selection ends.
selectedText|The selected text represented by this object. Can be an empty string (representing an insertion point).
offset|The character offset (in the raw USFM data) starting from the point before the \v (i.e., the slash is the 0th character).
beforeContext|The raw USFM text preceding the selectedText  (typically the entirety of the verse represented by verseRefStart  up to offset ).
afterContext|The raw USFM text following the selectedText  (typically the remainder of the verse represented by verseRefEnd ).

----


*This page is auto-generated. User edits may be lost when updated.*
