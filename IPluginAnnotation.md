# Description
An object representing an annotation shown in the scripture text

# Properties

#### Icon

> string **Icon**

The file path to an image to display before annotation. Path can be relative to the plugin folder. Null for none.

----

#### IconToolTipText

> string **IconToolTipText**

The text to display as a tooltip when hovering over the icon.

----

#### ScriptureSelection

> [[IScriptureTextSelection]] **ScriptureSelection**

Selection on which the annotation is attached. Note: Annotations may not cross verse boundaries.

NOTE: *Plugins can create their own implementations of [[IScriptureTextSelection]] or use [IProject.FindMatchingScriptureSelections](./IProject#FindMatchingScriptureSelections) to get selections for a verse.*

----

#### StyleName

> string **StyleName**

[[Style]] of the annotation (e.g. error, warning, keyword, comment). This must match the name specified in [AnnotationStyle.Name](./AnnotationStyle#Name).

----

# Methods

#### Click

> bool **Click**([[MouseButton]] button, bool onIcon, Point location)

Called when a click is performed on an annotation

Parameter|Description
------------ | -------------
**return value**|True if the click was handled
**button**|button that was pressed
**onIcon**|true if click was on icon, not text
**location**|location on screen where click occurred

----

*This page is auto-generated. User edits will be lost when regenerated.*
