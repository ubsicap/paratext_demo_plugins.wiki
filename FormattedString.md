# Description
A span of text that has formatting specified.

# Properties

#### Language

> [[ILanguage]] **Language**

The language in which the text is written. If null, the language is the [IComment.Language](./IComment#Language) of the owning comment.

----

#### Style

> [[Style]] **Style**

Flags indicating the style

----

#### Text

> string **Text**

The text of the string. Cannot be null or empty.

----

# Methods

#### FormattedString

> **FormattedString**(string text, [[ILanguage]] language=null, [[Style]] style=[Style.Plain](./Style#Plain))

Creates a string.

Exception|Condition
------------ | -------------
[[ParatextPluginException]]|text  is null or empty

----

#### ToString

> override string **ToString**()

Gets the text of this [[FormattedString]]

----

*This page is auto-generated. User edits will be lost when regenerated.*
