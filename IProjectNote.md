# Description
An object representing a project note

# Properties

#### Anchor

> [[IScriptureTextSelection]] **Anchor**

A selection in the Scripture text representing the "anchor" location of the note.

----

#### AssignedUser

> [[IUserInfo]] **AssignedUser**

Present in a note when it has been assigned to a particular user.

----

#### Comments

> IReadOnlyList<[[IComment]]> **Comments**

The comments that comprise the note

----

#### IsRead

> bool **IsRead**

Flag indicating whether all the comments of the note have been read by the current user.

----

#### IsResolved

> bool **IsResolved**

Flag indicating whether this note is resolved.

----

#### ReplyToUser

> [[IUserInfo]] **ReplyToUser**

Present in a note when it has been assigned to reply-to a particular user.

----

# Methods

#### AddNewComment

> [[IComment]] **AddNewComment**([[IWriteLock]] writeLock, IEnumerable< [[CommentParagraph]] > contentParagraphs, [[ILanguage]] language=null, [[IUserInfo]] assignedUser=null)

Adds a new comment to this note.

Parameter|Description
------------ | -------------
**return value**|The newly added comment
**writeLock**|The write lock previously obtained by a call to [IProject.RequestWriteLock](./IProject#RequestWriteLock)([[IPluginObject]],Action<[[IWriteLock]]>,int,int)
**contentParagraphs**|One or more paragraphs of formatted text
**language**|The default language used in the comment (except where specified explicitly in a FormattedString).
**assignedUser**|User (if any) to whom this comment is assigned (also changes the AssignedUser of this note).

----

#### Resolve

> void **Resolve**([[IWriteLock]] writeLock)

Marks the note as resolved (by the current user.

Parameter|Description
------------ | -------------
**writeLock**|The write lock previously obtained by a call to [IProject.RequestWriteLock](./IProject#RequestWriteLock)([[IPluginObject]],Action<[[IWriteLock]]>,int,int)

----

*This page is auto-generated. User edits will be lost when regenerated.*
