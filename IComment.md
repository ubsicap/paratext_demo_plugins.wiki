# Description
An object representing a comment in a project note

# Properties

#### AssignedUser

> [[IUserInfo]] **AssignedUser**

User to whom a comment is/was assigned.

----

#### Author

> [[IUserInfo]] **Author**

User who authored this comment

----

#### Contents

> IReadOnlyList<[[CommentParagraph]]> **Contents**

The list of paragraphs making up the contents of this comment.

----

#### Created

> DateTimeOffset **Created**

Date/time this comment was created

----

#### Language

> [[ILanguage]] **Language**

The language used in the comment (except where specified explicitly in a FormattedString).

----

*This page is auto-generated. User edits will be lost when regenerated.*
