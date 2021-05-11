# Description
Represents a menu item that is to be inserted into an existing Paratext child window. 

# Properties

#### GetSource

> Func<IProject, [[IPluginAnnotationSource]]> **GetSource**

The function to invoke to get the annotation source for a particular project. 

----

# Methods
#### PluginAnnotationMenuEntry

> **PluginAnnotationMenuEntry**(string defaultText, Func< IProject, [[IPluginAnnotationSource]] > getSource, string imagePath=null)

Parameter|Description
------------ | -------------
defaultText|
getSource|The function to invoke to get the annotation source for a particular project.
imagePath|The file path to an image to show for the menu. Path can be relative to the plugin folder.

----


*This page is auto-generated. User edits may be lost when updated.*
