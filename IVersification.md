# Description
A system representing how chapter and verse numbers are assigned to the content of a Scripture book. 

# Properties

#### Type

> StandardScrVersType **Type**

The standard system used as the basis of this versification. IsCustomized

----

#### IsCustomized

> bool **IsCustomized**

Gets whether this versification is customized in any way that diverges from the standard system. 

NOTE: *If the Type is StandardScrVersType.Unknown a versification is implicitly considered to be customized.*

----

# Methods

#### GetLastVerse

> int **GetLastVerse**(int book, int chapter)

Gets the last verse for the specified book and chapter 

----

#### GetLastChapter

> int **GetLastChapter**(int bookNum)

Gets the last chapter for the specified book 

----

#### CreateReference

> [[IVerseRef]] **CreateReference**(int bookNum, int chapterNum, int verseNum)

Creates a new [[IVerseRef]] using this versification. 

Parameter|Description
------------ | -------------
bookNum|The one-based book number based on the "standard" canonical order.
chapterNum|The one-based chapter number.
verseNum|The verse number.

----

#### CreateReference

> [[IVerseRef]] **CreateReference**(string refStr)

Creates a new [[IVerseRef]] from the specified standard reference format string. 

Parameter|Description
------------ | -------------
refStr|The reference format string in the standard reference format (bookCode chapter:verse). Bookcode is the standard 3-letter book code. Verse can contain commas (to represent a list of verses), dashes (to represent a range of verses), and/or letters (to represent partial verses).

----

#### ChangeVersification

> [[IVerseRef]] **ChangeVersification**([[IVerseRef]] verseRef)

Gets a new [[IVerseRef]] object representing the given verse reference mapped into this versification. IVerseRef.ChangeVersification

----

*This page is auto-generated. User edits will be lost when regenerated.*
