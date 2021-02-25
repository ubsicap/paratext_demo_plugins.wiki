The developer of a plugin for Paratext needs to make several decisions.
The first is when the plugin should be run.
The options are:
* When Paratext starts up
* When the main window for a project opens
* Only when a menu entry is clicked

(Either of the first two can also be run when a menu entry is clicked.)

The next decision is what will hold the UI for the plugin:
* Paratext
* The plugin

The plugin will provide a class that Paratext will use to interact with the plugin.
Depending on the decisions above, that class will be derived from one of several interface classes as shown in the next table.

|  | Startup | Main Window Opens | Only menu |
| --- | --- | --- | --- |
| Paratext | ? | ? | IParatextWindowPlugin  |
| Plugin | IParatextStartupAutomaticPlugin  | IParatextMainWindowAutomaticPlugin  | IParatextStandalonePlugin  |


