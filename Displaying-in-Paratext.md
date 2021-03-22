Plugins derived from `IParatextWindowPlugin` and `IParatextMainWindowAutomaticPlugin` can display information in a Paratext window.
These plugins start when a menu item is clicked.
In the plugin's method that is associated with the menu item, the plugin should
1. Receive an instance of `IWindowPluginHost` passed as a parameter.
1. Construct a plugin-defined control derived from `EmbeddedPluginControl`.
That control will often be a container holding other controls.
1. Pass that control to the `ShowEmbeddedUi` method of the passed-in `IWindowPluginHost` instance.

The `ShowEmbeddedUi` will cause Paratext to create a window to host the plugin's content.
Paratext will then call the `OnAddedToParent` method of the control, providing the `IPluginChildWindow` for the control's parent window.
At this time, the control can add handlers for the following events from the parent:
* SaveRequested
* WindowClosing
* ProjectChanged
* VerseChanged

The plugin can also populate the control with its contents.

The initialization sequence looks like:
| Plugin | | Control | | Paratext |
| --- | --- | --- | --- | --- |
| Clicked() | <-- | <-- | <-- | On menu click |
| | --> | new | | |
|  | --> | --> | --> | ShowEmbeddedUi(control) |
| | | OnAddedToParent() | <-- | |
| | | | --> | add event handlers |

After initialization, Paratext interacts with the plugin through the event handlers.
