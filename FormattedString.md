# Description
A string that has formatting specified. 

# Properties

#### Text

> string **Text**

The text of the string. Cannot be null or empty. 

----

#### Style

> [[Style]] **Style**

Flags indicating the style 

----

#### Language

> [[ILanguage]] **Language**

The language in which the text is written. If null, the language is the IComment.Language of the owning comment. 

----

# Methods

#### FormattedString

> **FormattedString**(string text, [[ILanguage]] language=null, [[Style]] style=Style.Plain)

Creates a string. 

Parameter|Description
------------ | -------------
ParatextPluginException|text  is null or empty

----

#### ToString

> override string **ToString**()

----

*This page is auto-generated. User edits will be lost when regenerated.*
