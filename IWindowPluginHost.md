
# Properties

#### ApplicationName

> string Paratext.PluginInterfaces.IPluginHost.**ApplicationName**

Gets the host application name. 

----

#### ApplicationVersion

> Version Paratext.PluginInterfaces.IPluginHost.**ApplicationVersion**

Gets the version of the host application 

----

#### UserInfo

> [[IUserInfo]] Paratext.PluginInterfaces.IPluginHost.**UserInfo**

Gets an object representing the current user 

----

#### UserSettings

> [[IUserSettings]] Paratext.PluginInterfaces.IPluginHost.**UserSettings**

The per-user settings currently in effect 

----

#### ActiveWindowState

> [[IParatextChildState]] Paratext.PluginInterfaces.IPluginHost.**ActiveWindowState**

State of the active Paratext child window. Null if no child window is active. 

NOTE: *During Paratext startup, the state of the active window might be undefined. Therefore, plugins should avoid accessing this property in EmbeddedPluginControl.OnAddedToParent.*

----

#### DefaultKeyboard

> [[IKeyboard]] Paratext.PluginInterfaces.IPluginHost.**DefaultKeyboard**

Gets the default keyboard for the system default input language. 

----

#### ReferenceList

> [[IReferenceListWindow]] Paratext.PluginInterfaces.IPluginHost.**ReferenceList**

Gets an object representing the (one and only) list of references. 

NOTE: *Even if the list window is not showing in Paratext, this will return a valid object.*

----

#### BiblicalTermsWindow

> [[IBiblicalTermsWindow]] Paratext.PluginInterfaces.IPluginHost.**BiblicalTermsWindow**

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

> void Paratext.PluginInterfaces.IPluginHost.**PutPluginData**([[IPluginObject]] obj, string dataIdentifier, Action< TextWriter > writeData)

Requests Paratext to obtain a text writer and call back to the plugin so it can use it to write project-agnostic data (will not be Sent/Received by any project). 

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
dataIdentifier|string identifying the data (e.g. a filename)
writeData|A callback supplying a TextWriter that the plugin should use to write the data.

----

#### GetPluginData

> TextReader Paratext.PluginInterfaces.IPluginHost.**GetPluginData**([[IPluginObject]] obj, string dataIdentifier)

Gets a text reader that the plugin can use to read project-agnostic data. The plugin is responsible for closing the reader. 

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
dataIdentifier|string identifying the data (e.g. a filename)

----

#### DeletePluginData

> void Paratext.PluginInterfaces.IPluginHost.**DeletePluginData**([[IPluginObject]] obj, string dataIdentifier)

Removes project-agnostic data. 

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
dataIdentifier|string identifying the data (e.g. a filename)

----

#### SetReferenceForSyncGroup

> void Paratext.PluginInterfaces.IPluginHost.**SetReferenceForSyncGroup**([[IVerseRef]] verseRef, SyncReferenceGroup group)

Sets the Scripture reference for the specified synchronized reference group (i.e., a "scroll group" in Paratext). 

----

#### GetBiblicalTermList

> [[IBiblicalTermList]] Paratext.PluginInterfaces.IPluginHost.**GetBiblicalTermList**(BiblicalTermListType type)

Gets the requested list of biblical terms. 

----

#### Log

> void Paratext.PluginInterfaces.IPluginHost.**Log**([[IPluginObject]] obj, string logFormatStr, params object[] formatArguments)

Writes the given string to the host's log file as an error (tagged with the plugin's ID to identify the source of the logged info). 

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
logFormatStr|The string to log. May be a standard .Net format string.
formatArguments|Optional parameters for the format string.

----

#### FlushLog

> void Paratext.PluginInterfaces.IPluginHost.**FlushLog**()

Forces any outstanding writes to the log file to be flushed to disk. 

----

*This page is auto-generated. User edits will be lost when regenerated.*
