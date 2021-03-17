# Description
--
# Events
### ShuttingDown

> *event CancelEventHandler* **ShuttingDown**;

Raised when Paratext starts shutting down

----
### VerseRefChanged

> *event ReferenceChangedHandler* **VerseRefChanged**;

Raised when the Scripture reference is changed.

----

# Properties
### ApplicationName

> *string* **ApplicationName**

Gets the host application name.

----

### ApplicationVersion

> *Version* **ApplicationVersion**

Gets the version of the host application

----

### UserInfo

> *IUserInfo* **UserInfo**

Gets an object representing the current user

----

### UserSettings

> *[[IUserSettings]]* **UserSettings**

The per-user settings currently in effect

----

### ActiveWindowState 

> *[[IParatextChildState]]* **ActiveWindowState**

State of the active Paratext child window. Null if no child window is active.

----

### DefaultKeyboard

> *[[IKeyboard]]* **DefaultKeyboard**

Gets the default keyboard for the system default input language.

----

# Methods
### ShowEmbeddedUi

> *void* **ShowEmbeddedUi**(T control, [[IProject]] project) where T : [[EmbeddedPluginControl]], new();

Plugin calls this to ask the host to create a new child window for it

Parameter|Description
------------ | -------------
control|The control to embed/dock in the new window.
project|The project to display as selected for the new window

----

### GetPluginDataWriter

> *TextWriter* **GetPluginDataWriter**([[IPluginObject]] obj, string dataIdentifier)

Gets a text writer that the plugin can use to write project-agnostic data (will not be Sent/Received by any project).  
The plugin is responsible for closing the writer.

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
dataIdentifier|string identifying the data (e.g. a filename)

Exception|Reason
------------ | -------------
[[ParatextPluginException]]|If plugin gave invalid data
IOException|If something went wrong accessing the file on disk

----
        
### GetPluginDataReader

> *TextReader* **GetPluginDataReader**([[IPluginObject]] obj, string dataIdentifier)

The reader containing the data, or null if it did not exist.
The plugin is responsible for closing the reader.

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
dataIdentifier|string identifying the data (e.g. a filename)

Exception|Reason
------------ | -------------
[[ParatextPluginException]]|If plugin gave invalid data
IOException|If something went wrong accessing the file on disk

----

### DeletePluginData

> *void* **DeletePluginData**([[IPluginObject]] obj, string dataIdentifier)

Removes project-agnostic data.

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
dataIdentifier|string identifying the data (e.g. a filename)

Exception|Reason
------------ | -------------
[[ParatextPluginException]]|If plugin gave invalid data
IOException|If something went wrong accessing the file on disk

----

### SetReferenceForSyncGroup

> *void* **SetReferenceForSyncGroup**([[IVerseRef]] verseRef, [[SyncReferenceGroup]] group);

Sets the Scripture reference for the specified synchronized reference group (i.e., a "scroll group" in Paratext).
