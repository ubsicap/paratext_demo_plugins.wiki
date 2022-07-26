# Description
Project quotation mark information

# Properties

#### AlternateLevels

> IReadOnlyList<[[IQuotationMarkLevel]]> **AlternateLevels**

List of levels defined for the alternate quotation mark system.

NOTE: *Typically this will only contain a single level and is used for a "dialogue" or "narrative" quote, often introduced by a dash.*

----

#### FirstLevelCloserClosesAllLevels

> bool **FirstLevelCloserClosesAllLevels**

Gets whether the closer for the first level implicitly closes all open nested levels.

----

#### PrimaryLevels

> IReadOnlyList<[[IQuotationMarkLevel]]> **PrimaryLevels**

List of levels defined for the primary quotation mark system.

----

# Methods

#### IsContinuerRequired

> bool **IsContinuerRequired**(string inParagraphStyle, string previousParagraphStyle)

Gets whether a quotation continuer is required in a particular context

Parameter|Description
------------ | -------------
**inParagraphStyle**|The style tag of the paragraph in question (i.e., where the continuer is potentially required)
**previousParagraphStyle**|The style tag of the preceding paragraph

----

*This page is auto-generated. User edits will be lost when regenerated.*
