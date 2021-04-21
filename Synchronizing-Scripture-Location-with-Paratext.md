Paratext has a feature where the various windows stay in sync with each other as the user moves from one passage of Scripture to another.
The plugin can participate in this synchronization.
There can be two-way synchronization:
* Paratext can notify the plugin when the user selects a passage in a Paratext-controlled window.
* The plugin can notify Paratext when the user selects a passage in a plugin-controlled window.

If the plugin wants to be notified when Paratext changes the passage, it should add a handler to the `VerseRefChanged` property of the plugin's parent window.
This is typically done in the `OnAddedToParent` method which is called when the plugin window is being created.
Then, whenever Paratext changes the passage, the handler is called with both the old and new verse references.

If the plugin wants to notify Paratext when the plugin changes the passage, it needs to call host's `SetReferenceForSyncGroup` method each time it changes the reference.
It needs to supply the new reference and the sync group to this method.
The host has an `ActiveWindowState` member which contains the `SyncReferenceGroup`.