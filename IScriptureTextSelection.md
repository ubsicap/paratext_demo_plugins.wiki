# Description
A selection in the Scripture text 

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

*This page is auto-generated. User edits will be lost when regenerated.*
