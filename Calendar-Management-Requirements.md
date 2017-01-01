### Creating a new calendar
When a user first visits the site, they should be presented with a button to create a new calendar.  When the user clicks on the button to create a new calendar, the user should be taken to page showing a newly created blank calendar with admin privileges.  The calendar is considered to be a _pending calendar_ at this point.  Two URLs should be associated with the pending calendar, an admin URL and a public URL.  The user’s URL bar should be updated to show the admin URL and the user should effectively become an admin as long as they visit with that URL.  Visiting the admin URL should take the user to a view of the calendar with the admin role.  Visiting the public URL should take the user to a view of the calendar with the community role.

### Letting a pending calendar expire
After 72 hours, a pending calendar should be turned into a _deleted calendar_ if no calendars or events have been associated to it.  After 72 hours, if a pending calendar has not been claimed but has associated events or calendars, it will be turned into a _read-only calendar_.

### Taking ownership of a calendar
A user who visits the admin URL of a calendar should be able to claim ownership of a pending calendar by associating an email address or another external account with the calendar.  This will convert the calendar into a _managed calendar_.

### Relinquishing ownership of a calendar
A user who visits the admin URL of a calendar should be able to relinquish ownership privileges of a calendar.  This will convert the calendar into an _anonymous calendar_.  No further admin-level operations are permitted on this calendar.
