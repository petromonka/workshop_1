# Notifications

## LeoHR sends the English app's emails

The English app (`leo-english-blazor`) has no email code. After its own save it reports an event to
`POST api/integrations/events`, and LeoHR sends the email from a template HR can edit:

- level changed -> `EmployeeEventType.EnglishLevelChanged` -> template `english_level_changed`;
- student added to a group -> `EnglishGroupAssigned` -> template `english_group_assigned`.

Contract:

- The English app calls once, with no retry. If LeoHR is down, that email is lost.
- It sends plain text; LeoHR builds all the HTML. Lists arrive joined with `\n`, empty optional values are
  left out, and a cleared level is sent as `"-"`.
- A new English email means a new event type and template here, not email code in the English app.
- Release order: LeoHR first, then the English app; otherwise the new events fail with 400.
- "The email never came": search the LeoHR log for `Failed to send email` around the event time.
