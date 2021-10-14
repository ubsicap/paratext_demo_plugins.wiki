
NOTE: *This interface is in ParatextInternal deliberately as we do not want normal plugin developers to be aware of accessing files at the root level of the project. This is primarily used for Xml Resource Authoring.*

# Methods

#### RequestWriteLock

> [[IWriteLock]] **RequestWriteLock**(Action< [[IWriteLock]] > releaseRequested, string pluginDataIdentifier=null)

Requests a write lock for the specified plugin data at the root level of the project.

NOTE: *An appropriate lock should be obtained before calling PutPluginData.*

Parameter|Description
------------ | -------------
releaseRequested|Delegate to call when some other task requests a lock that overlaps with the lock granted as a result of this request. Plugin should normally release the lock in response to this.
pluginDataIdentifier|string identifying the data (e.g. a filename)

----

#### GetPluginData

> TextReader **GetPluginData**(string dataIdentifier)

Gets a text reader that the plugin can use to read project-specific data at the root level of the project. The plugin is responsible for closing the reader.

Parameter|Description
------------ | -------------
dataIdentifier|string identifying the data (e.g. a filename)

----

#### PutPluginData

> void **PutPluginData**([[IWriteLock]] writeLock, string dataIdentifier, Action< TextWriter > writeData)

Requests Paratext to obtain a text writer and call back to the plugin so it can use it to write project-specific data at the root level of the project (will be Sent/Received). The plugin is responsible for checking [IProject.CanEdit](./IProject#CanEdit)(IPluginObject, DataType) (for [DataType.PluginData](./DataType#PluginData)) to make sure the current user has permission to write data for the project.

NOTE: *The caller is responsible for disposing the lock if so desired. Notifications will be sent only when the lock is disposed or when [IWriteLock.SendNotifications](./IWriteLock#SendNotifications) is called.*

Parameter|Description
------------ | -------------
writeLock|The write lock previously obtained by a call to RequestWriteLock.
dataIdentifier|string identifying the data (e.g. a filename)
writeData|A callback supplying a TextWriter that the plugin should use to write the data.

----

#### DeletePluginData

> void **DeletePluginData**([[IWriteLock]] writeLock, string dataIdentifier)

Removes project-specific data at the root level of the project. The plugin is responsible for checking [IProject.CanEdit](./IProject#CanEdit)(IPluginObject, DataType) to make sure the current user has permission to write data for the project.

NOTE: *The caller is responsible for disposing the lock if so desired. Notifications will be sent only when the lock is disposed or when [IWriteLock.SendNotifications](./IWriteLock#SendNotifications) is called.*

Parameter|Description
------------ | -------------
writeLock|The write lock previously obtained by a call to RequestWriteLock.
dataIdentifier|string identifying the data (e.g. a filename)

----

*This page is auto-generated. User edits will be lost when regenerated.*
