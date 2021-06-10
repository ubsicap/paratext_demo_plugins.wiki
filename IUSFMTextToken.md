# Description
A token representing textual data. When occurring in a sequence of tokens, this text can be understood to pertain to the current paragraph (if any) and any open character style as indicated by the preceding opening - and not subsequently closed - marker(s). IUSFMMarkerToken

# Properties

#### Text

> string **Text**

Text of the token. 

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
