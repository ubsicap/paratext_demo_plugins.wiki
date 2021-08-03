# Description
Plugin host for plugins that need to show embedded Paratext child windows

# Events

#### ShuttingDown

> CancelEventHandler **ShuttingDown**

Raised when Paratext starts shutting down

----

#### VerseRefChanged

> [[ReferenceChangedHandler]] **VerseRefChanged**

Raised when the Scripture reference is changed.

----

#### ActiveWindowSelectionChanged

> [[WindowSelectionChangedHandler]] **ActiveWindowSelectionChanged**

Raised when the active window and/or the selection in that window is changed

NOTE: *Note that the currentSelections is passed for convenience; it is always the same object as returned by the [IParatextChildState.Selections](./IParatextChildState#Selections) property of the ActiveWindowState*

----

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

NOTE: *During Paratext startup, the state of the active window might be undefined. Therefore, plugins should avoid accessing this property in [EmbeddedPluginControl.OnAddedToParent](./EmbeddedPluginControl#OnAddedToParent).*

----

#### DefaultKeyboard

> [[IKeyboard]] **DefaultKeyboard**

Gets the default keyboard for the system default input language.

----

#### ReferenceList

> [[IReferenceListWindow]] **ReferenceList**

Gets an object representing the (one and only) list of references.

NOTE: *Even if the list window is not showing in Paratext, this will return a valid object.*

----

#### BiblicalTermsWindow

> [[IBiblicalTermsWindow]] **BiblicalTermsWindow**

Gets an object representing the (one and only) Biblical Terms tool window.

NOTE: *Even if the Biblical Terms tool window is not showing in Paratext, this will return a valid object.*

----

# Methods

#### ShowEmbeddedUi< T >

> void **ShowEmbeddedUi< T >**(T control, [[IProject]] project)

Plugin calls this to ask the host to create a new child window for it

Parameter|Description
------------ | -------------
control|The control to embed/dock in the new window.
project|The project to display as selected for the new window

----

#### PutPluginData

> void **PutPluginData**([[IPluginObject]] obj, string dataIdentifier, Action< TextWriter > writeData)

Requests Paratext to obtain a text writer and call back to the plugin so it can use it to write project-agnostic data (will not be Sent/Received by any project).

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
dataIdentifier|string identifying the data (e.g. a filename)
writeData|A callback supplying a TextWriter that the plugin should use to write the data.

----

#### GetPluginData

> TextReader **GetPluginData**([[IPluginObject]] obj, string dataIdentifier)

Gets a text reader that the plugin can use to read project-agnostic data. The plugin is responsible for closing the reader.

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
dataIdentifier|string identifying the data (e.g. a filename)

----

#### GetPluginDataModifiedTime

> DateTime **GetPluginDataModifiedTime**([[IPluginObject]] obj, string dataIdentifier)

Gets the date/time when the specified project-agnostic data was last modified. 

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

> void **SetReferenceForSyncGroup**([[IVerseRef]] verseRef, [[SyncReferenceGroup]] group)

Sets the Scripture reference for the specified synchronized reference group (i.e., a "scroll group" in Paratext).

----

#### GetStandardVersification

> [[IVersification]] **GetStandardVersification**([[StandardScrVersType]] type)

Gets the requested standard versification. 

Parameter|Description
------------ | -------------
ParatextPluginException|type  is [[StandardScrVersType.Unknown|StandardScrVersType#Unknown]]

----

#### GetBiblicalTermList

> [[IBiblicalTermList]] **GetBiblicalTermList**([[BiblicalTermListType]] type)

Gets the requested list of biblical terms.

----

#### Log

> void **Log**([[IPluginObject]] obj, string logFormatStr, params object[] formatArguments)

Writes the given string to the host's log file as an error (tagged with the plugin's ID to identify the source of the logged info).

NOTE: *The log is not guaranteed to be written to disk immediately. If you need to ensure that the contents are written to disk, call FlushLog.*

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
logFormatStr|The string to log. May be a standard .Net format string.
formatArguments|Optional parameters for the format string.

----

#### FlushLog

> void **FlushLog**()

Forces any outstanding writes to the log file to be flushed to disk.

----

*This page is auto-generated. User edits will be lost when regenerated.*
