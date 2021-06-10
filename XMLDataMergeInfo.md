# Description
Represents custom merge information for an XML file 

# Properties

#### RequiresStrictMergeOrder

> bool **RequiresStrictMergeOrder**

Indicates whether or not to require lists to be in a certain order or otherwise be considered a change. 

----

#### MergeLevels

> IList<[[XMLListKeyDefinition]]> **MergeLevels**

The merge information for each list-level in the file 

----

# Methods

#### XMLDataMergeInfo

> **XMLDataMergeInfo**(bool requiresStrictMergeOrder, params XMLListKeyDefinition[] mergeLevels)

Parameter|Description
------------ | -------------
requiresStrictMergeOrder|Indicates whether or not to require lists to be in a certain order or otherwise be considered a change.
mergeLevels|The merge information for each list-level in the file

----

*This page is auto-generated. User edits will be lost when regenerated.*
