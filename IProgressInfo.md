# Description
An object representing a visible progress indicator. 

# Properties

#### CancelRequested

> bool **CancelRequested**

Gets whether the user has requested to cancel the operation. 

----

#### Message

> string **Message**

Sets a (localized) message indicating the current operation. Keep it short! 

----

#### Value

> int **Value**

Gets or sets the current value representing the progress of the task. 

----

# Methods
#### Initialize

> void **Initialize**(string message, int maxValue, int minValue=0)

Initializes the progress object. Value will be set to minValue . 

Parameter|Description
------------ | -------------
message|A (localized) message indicating the current operation. Keep it short!
maxValue|The value representing completion of the task.
minValue|The value representing the start of the task.

----


*This page is auto-generated. User edits may be lost when updated.*
