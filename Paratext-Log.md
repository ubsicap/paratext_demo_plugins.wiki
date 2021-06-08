There is a log that Paratext keeps of significant events.
When a user experiences a crash or other unexpected action, a developer may request that a user sends in the log file.
This file is C:\Users\{UserName}\AppData\Local\Paratext92\ParatextLog.log.
Plugins may chose to add significant events to the log file through the Plugin API.

The [[IPluginHost]] has two methods involved in adding an event to the log file:
* `Log` - which puts a formatted string into the log file.
* `FlushLog` - which causes the currently unwritten events to be written to the file on disk.

The `Log` method gets a .Net string with formatting markup in it.
See [Microsoft documentation](https://docs.microsoft.com/en-us/dotnet/api/system.string.format) for information about .Net formatting markup.
The `Log` method also gets an array of `object` instances that can be used to fill in placeholders in the formatting string.