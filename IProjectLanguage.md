
# Properties

#### WordMatchRegex

> string **WordMatchRegex**

Gets a regular expression string that will match a whole word in the language. 

----

#### StringComparer

> IComparer<string> **StringComparer**

Gets a string comparer that takes into consideration any custom sort order rules for this language. 

----

#### QuotationMarkInfo

> [[IQuotationMarkInfo]] **QuotationMarkInfo**

Information about the quotation mark system(s) used by the language. Returns null if the quotation settings have not been set or are otherwise invalid (rare). 

----

#### Id

> string Paratext.PluginInterfaces.ILanguage.**Id**

Gets the IETF BCP-47 language tag. 

----

#### Font

> [[IFont]] Paratext.PluginInterfaces.ILanguage.**Font**

Gets the default font. 

----

#### IsRtoL

> bool Paratext.PluginInterfaces.ILanguage.**IsRtoL**

Gets whether the language is displayed right-to-left. 

----

*This page is auto-generated. User edits will be lost when regenerated.*
