A plugin can be derived from the [[IParatextScrTextAnnotationPlugin]] interface to participate in annotation of the scripture text.
The annotations consist of modifying the style of the text by specifying CSS items for selected text.
The following steps need to be performed by the plugin:
* Create a menu entry that specifies a description of the annotation and an instance of a plugin-provided class derived from [[IPluginAnnotationSource]]
*