The plugin can choose to be notified when the selection changes in a Scripture text window.
Reference Plugin J demonstrates how to do this.

The plugin's [[IWindowPluginHost]] has an `ActiveWindowSelectionChanged` event the plugin can register for.
The registration is typically done in the plugin control's `OnAddedToParent` method.
The handler will be called when a selection changes in the currently active window, not just the window for the project associated with the plugin.
Therefore the plugin should check that the active window's project is the project the plugin is associated with.

The handler receives a list of [[ISelection]] references.
(Currently, the list has only one entry since Paratext does not support multiple discontinuous selections.)
The ISelection contains an [[IVerseRef]] for the beginning and one for the end of the selection.
The ISelection also contains the selected text in USFM form.