Plugins derived from `IParatextWindowPlugin` and `IParatextMainWindowAutomaticPlugin` can display information in a Paratext tab.
("Tab" is how Paratext refers to a display element that can have its own menu, whether it is a panel, tab pane, autohide, or docked.)
These plugins start when a menu item is clicked.
In the plugin's method that is associated with the menu item, the plugin should
1. Receive an instance of `IWindowPluginHost` passed as a parameter.
1. Construct a plugin-defined control derived from `EmbeddedPluginControl`.
That control will often be a container holding other controls.
Paratext will size the control to fit in its window.
1. Pass that control to the `ShowEmbeddedUi` method of the passed-in `IWindowPluginHost` instance.

The `ShowEmbeddedUi` will cause Paratext to create a tab to host the plugin's content.
Paratext will then call the `OnAddedToParent` method of the control, providing the `IPluginChildWindow` for the control's parent tab.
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
