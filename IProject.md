
# Properties

#### ID

> string **ID**

Gets the unique ID of the project 

----

#### ShortName

> string **ShortName**

Gets the short name of the project 

----

#### Versification

> [[IVersification]] **Versification**

Gets the versification used by the project 

----

#### Language

> [[ILanguage]] **Language**

Gets the language of the project. 

----

#### LanguageName

> string **LanguageName**

Gets the name of the language as associated with this project. 

----

#### Type

> ProjectType **Type**

Gets the type of project 

----

#### BaseProject

> [[IProject]] **BaseProject**

Gets the base project; or null, if not based on another project. 

----

#### VernacularKeyboard

> [[IKeyboard]] **VernacularKeyboard**

Gets the default vernacular keyboard. Can be null. 

----

#### NotesKeyboard

> [[IKeyboard]] **NotesKeyboard**

Gets the "notes" keyboard (i.e., the keyboard for the default language used to write project notes. Often a LWC). Can be null. 

----

#### AvailableBooks

> IEnumerable<[[IBookInfo]]> **AvailableBooks**

Gets the books that are available in the project. 

----

# Methods
#### NormalizeText

> string **NormalizeText**(string text)

Normalizes the text according to the project settings (either Unicode composed or decomposed form). 

----

#### GetFormattedReference

> string **GetFormattedReference**([[IVerseRef]] reference, BookNameType nameType)

Creates a string from the given verse reference formatted as specified in the project reference settings. 

Parameter|Description
------------ | -------------
reference|The reference to format
nameType|What form of the book name to use.

----

#### GetUSX

> string **GetUSX**(int bookNum, int chapterNum=0)

Parameter|Description
------------ | -------------
bookNum|The book number
chapterNum|The chapter number. Zero to get the whole book

----

#### GetUSFM

> string **GetUSFM**(int bookNum, int chapterNum=0)

Parameter|Description
------------ | -------------
bookNum|The book number
chapterNum|The chapter number. Zero to get the whole book

----

#### GetUSFMTokens

> IEnumerable<[[IUSFMToken]]> **GetUSFMTokens**(int bookNum, int chapterNum=0)

Gets the USFM in a form that is easier to parse. 

Parameter|Description
------------ | -------------
bookNum|The book number
chapterNum|The chapter number. Zero to get the whole book

----

#### PutPluginData

> void **PutPluginData**([[IPluginObject]] obj, string dataIdentifier, Action< TextWriter > writeData)

Requests Paratext to obtain a text writer and call back to the plugin so it can use it to write project-specific data (will be Sent/Received). The plugin is responsible for checking CanEdit(IPluginObject, DataType) (for DataType.PluginData) to make sure the current user has permission to write data for the project. 

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
dataIdentifier|string identifying the data (e.g. a filename)
writeData|A callback supplying a TextWriter that the plugin should use to write the data.

----

#### GetPluginData

> TextReader **GetPluginData**([[IPluginObject]] obj, string dataIdentifier)

Gets a text reader that the plugin can use to read project-specific data. The plugin is responsible for closing the reader. 

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
dataIdentifier|string identifying the data (e.g. a filename)

----

#### DeletePluginData

> void **DeletePluginData**([[IPluginObject]] obj, string dataIdentifier)

Removes project-specific data. The plugin is responsible for checking {TBD} to make sure the current user has permission to write data for the project. 

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
dataIdentifier|string identifying the data (e.g. a filename)

----

#### CanEdit

> bool **CanEdit**([[IPluginObject]] obj, DataType dataType=DataType.PluginData)

Checks whether the current user can edit the specified type of data using the given plugin. 

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
dataType|The type of data

----

#### CanEdit

> bool **CanEdit**([[IPluginObject]] obj, int bookNum, int chapterNum=0)

Checks whether the current user can edit a specified book and chapter (optional) using the given plugin. 

Parameter|Description
------------ | -------------
obj|Any object owned by the plugin that can be used to uniquely identify the plugin
bookNum|book or 0 for all books
chapterNum|chapter or 0 for entire book/text

----


*This page is auto-generated. User edits may be lost when updated.*
