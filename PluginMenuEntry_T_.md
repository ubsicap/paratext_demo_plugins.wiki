
# Properties

#### ImagePath

> string **ImagePath**

The file path to an image to show for the menu. Path can be relative to the plugin folder. 

----

#### Location

> PluginMenuLocation **Location**

A value that specifies a "standard" location where plugins might typically go in the host application's menu structure. 

----

#### CustomLocation

> [[CustomMenuLocation]] **CustomLocation**

A custom location to specify a non-standard location in the menu hierarchy. If this is not specified or its CustomMenuLocation.InsertAfterMenuHierarchy path does not resolve to a valid menu location, the Location will be used as a fallback. 

----

#### Clicked

> Action<T, [[IParatextChildState]]> **Clicked**

The action to invoke when the menu item is clicked. The child state is the state of the active child window at the time the menu item is clicked. 

----

# Methods
#### GetText

> string **GetText**(string locale)

Gets the (localized) text of the menu item. 

----


*This page is auto-generated. User edits may be lost when updated.*
