The expeDITA platform represents an extended user interaction with an application. To manage stateful the expeDITA platform makes exclusive use of a user session as a state manager. On first access to an expeDITA site, a PHP session is started. The session clears when the user closes their browser. There is no need for cookies for normal use of the application.

[Note that a cookie or local storage might be used for long term storage of user-specific data such as bookmark lists or macros (workflow repeaters) or favorite searches. These have not been implemented yet; to date, the session-level persistence of user data seems to satisfy concerns about pernicious persistent particulars.]

These session values are fundamental to the preferred default behavior of expeDITA applications:

`groupName`: This variable names the current content group for resolving content requests. Change this value to point the application's fetch to a different content group (or folder).
`themeName`: This variable names the current theme. Change this value to switch the application view and content rendition into that of a different theme (look and feel).
`editorName`: This variable names the current editor (typically meaning for topic-type content). Be aware that its value may be changed by plugins to support their preferred revision interfaces, but the application should switch its value back to the needs of the current content.

Other candidates for persistent fetching may include current author, category, login time, search term, indeed any value that represents a user's current workflow focus.

For each of the defined expeDITA persistent values, you can change it dynamically by passing its name and new value as a parameter query. For example, to switch to a different theme, add this to the end of the URL:

    `?themeName=common`

or

    `?themeName=sbadmin2`

to get back to the default exeDITA demo style.

Allowed values will be documented under topics by those key names.
- [themeName](https://github.com/donrday/expeDITA/wiki/themeName)
- groupName
- editorName