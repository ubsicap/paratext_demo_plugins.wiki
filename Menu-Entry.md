There are two concrete classes that are used to define menu entries for plugins:
* `PluginMenuEntry`, which is used for plugins that implement the IParatextStandalonePlugin interface.
* `WindowPluginMenuEntry`, which is used for plugins that implement the IParatextWindowPlugin interface.

Both classes have similar members:
* Text to be displayed in the menu
* Action to be run when the menu is clicked
* Location in the menu hierarchy for the entry
* Image path for an image to be displayed in the menu

The action has slightly different parameters for the two classes:
* The action for the `PluginMenuEntry` class specifies an `IPluginHost`
* The action for the `WindowPluginMenuEntry`  class specifies an `IWindowPluginHost`

The `IWindowPluginHost` is derived from `IPluginHost` and adds the `ShowEmbeddedUi` method.
