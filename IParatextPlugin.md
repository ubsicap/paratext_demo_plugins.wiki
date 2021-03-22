# Description
Base interface for all Paratext plugins 

# Properties

#### Name

> string **Name**

----

#### Description

> string **Description**

----

#### Version

> Version **Version**

----

#### VersionString

> string **VersionString**

----

#### Publisher

> string **Publisher**

----

#### ID

> Guid **ID**

----

#### MergeDataInfo

> IEnumerable<KeyValuePair<string, [[XMLDataMergeInfo]]> > **MergeDataInfo**

Defines the merge handling for all plugin data. The string is the name of the data identifier used when saving and the merge info defines the merge handling for that data. For any plugin data that is not XML or for which you want the default merge behavior, the merge info can be null. (see [[XMLDataMergeInfo]] for more information). 

----

*This page is auto-generated. User edits may be lost when updated.*
