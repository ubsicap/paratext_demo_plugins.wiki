The plugin can save its data so that it is treated as part of the project data.
The plugin's data will participate in the Paratext Send/Receive process.
Reference Plugin F demonstrates this capability.

The plugin should have a control in Paratext derived from [[EmbeddedPluginControl]].
The plugin should register handlers for the following events:
* SaveRequested, so it can save its data when the user asks Paratext to do a Save
* WindowClosing, so it can save its data before closing

The plugin is responsible for tracking if it has made any changes to its data.
The plugin is responsible to ask the user if they want to save any changes.

The [[IProject]] has a `GetPluginData` method that is used to read previously saved data.
The [[IProject]] has a `PutPluginData` method that is used to save data.

The plugin should save its data in XML format.
It should also keep the line breaks in meaningful locations.
This makes it easier for the Send/Receive process to resolve merge issues.
This process keeps and discards differences on a line basis.
If there is a collision on a line, the merged output will have both lines.

The plugin should use the [[Write Lock]] to make sure it coordinates changes with Paratext.