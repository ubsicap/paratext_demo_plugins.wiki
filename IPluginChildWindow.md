# Description
Represents the window owning an embedded control. Paratext creates one of these at the request of a plugin when [IWindowPluginHost.ShowEmbeddedUi](../IWindowPluginHost#ShowEmbeddedUi)<T> is called. 

# Properties

#### AllowUserToChangeProject

> bool **AllowUserToChangeProject**

Set to false to keep the user from changing the project set on this window. (Default is true.) 

----

#### Icon

> Icon **Icon**

Icon displayed in the titlebar of the hosting window. 

----

#### CurrentState

> [[IParatextChildState]] **CurrentState**

Gets the current state of the window. 

----

# Methods

#### SetReference

> void **SetReference**([[IVerseRef]] newReference)

A plugin should call this to notify its parent window if its notion of the current reference changes. 

----

#### SetTitle

> void **SetTitle**(string title, bool appendReference=true, bool appendProject=true)

Sets the title of the window. It is generally advisable to keep this short. An [[EmbeddedPluginControl]] should generally set this in [EmbeddedPluginControl.OnAddedToParent](../EmbeddedPluginControl#OnAddedToParent). 

Parameter|Description
------------ | -------------
title|The title
appendReference|True to append the reference to the title in a standard way; false to omit it.
appendProject|True to append the project to the title in a standard way; false to omit it.

----

*This page is auto-generated. User edits will be lost when regenerated.*
