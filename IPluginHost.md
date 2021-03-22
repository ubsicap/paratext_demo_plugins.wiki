# Description
Provides application-level interaction with Paratext. 

# Properties

#### ApplicationName

> string **ApplicationName**

Gets the host application name. 

----

#### ApplicationVersion

> Version **ApplicationVersion**

Gets the version of the host application 

----

#### UserInfo

> [[IUserInfo]] **UserInfo**

Gets an object representing the current user 

----

#### UserSettings

> [[IUserSettings]] **UserSettings**

The per-user settings currently in effect 

----

#### ActiveWindowState

> [[IParatextChildState]] **ActiveWindowState**

State of the active Paratext child window. Null if no child window is active. 

----

#### DefaultKeyboard

> [[IKeyboard]] **DefaultKeyboard**

Gets the default keyboard for the system default input language. 

----

# Methods
#### GetPluginDataWriter

> TextWriter **GetPluginDataWriter**([[IPluginObject]] obj, string dataIdentifier)

Gets a text writer that the plugin can use to write project-agnostic data (will not be Sent/Received by any project). The plugin is responsible for closing the writer. 

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
dataIdentifier|string identifying the data (e.g. a filename)

----

#### GetPluginDataReader

> TextReader **GetPluginDataReader**([[IPluginObject]] obj, string dataIdentifier)

Gets a text reader that the plugin can use to read project-agnostic data. The plugin is responsible for closing the reader. 

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
dataIdentifier|string identifying the data (e.g. a filename)

----

#### DeletePluginData

> void **DeletePluginData**([[IPluginObject]] obj, string dataIdentifier)

Removes project-agnostic data. 

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
dataIdentifier|string identifying the data (e.g. a filename)

----

#### SetReferenceForSyncGroup

> void **SetReferenceForSyncGroup**([[IVerseRef]] verseRef, SyncReferenceGroup group)

Sets the Scripture reference for the specified synchronized reference group (i.e., a "scroll group" in Paratext). 

----


*This page is auto-generated. User edits may be lost when updated.*
