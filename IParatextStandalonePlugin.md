# Description
Interface for plugins that have no UI or have stand-alone UI (not embedded in Paratext's windowing framework).

# Properties
### PluginMenuEntries
> *IEnumerable<[[PluginMenuEntry]]>* **PluginMenuEntries**
----

### Name
> *string* **Name**
----

### Description
> *string* **Description**
----

### Version
> *Version* **Version**
----

### VersionString
> *string* **VersionString**
----

### Publisher
> *string* **Publisher**
----

### ID
> *Guid* **ID**
----

### MergeDataInfo
> *IEnumerable<KeyValuePair<string, [[XMLDataMergeInfo]]>>* **MergeDataInfo**

Defines the merge handling for all plugin data.  
The string is the name of the data identifier used when saving and the merge info defines the merge handling for that data.  
For any plugin data that is not XML or for which you want the default merge behavior, the merge info can be null.  
*If the plugin has no data to be saved in a project, null should be returned.*

(see [[XMLDataMergeInfo]] for more information).

