Paratext has a List Window, which contains a list of Scripture references and a message and severity level for each reference.
A plugin can:
* Generate content for the List Window
* Read the current content of the List Window
* Respond to user actions on the items in the List Window

The plugin accesses the List Window through the `IReferenceList` member of the host.
The plugin can register handlers for a set of events supported by the `IReferenceList` interface.

The plugin can optionally provide a rerun method to Paratext.
If provided, Paratext will add a rerun button to the List Window.
When clicked, Paratext will call the rerun method which the plugin can use to recreate the content.
The rerun method receives an `IProgressInfo' that the plugin can use to indicate progress if the rerun method is anticipated to take a long time to execute.

The items in the list implement the `IReferenceListItem` interface.
The members of `IReferenceListItem` are:
* `Selection` which specifies the beginning and ending verse reference and an offset into the verse of the items of concern
* `Message` which is a textual description of the concern, for example "Should 'coode' be replaced with 'code'?"
* `MessageId` which is a unique identifier of the kind of message, for example "Spelling error"
* `Severity` which is one of:
  * `Information`
  * `Warning`
  * `Error`

See [[IReferenceList]] and [[IReferenceListItem]] for more information.