### Web viewable
This option on the mailing report page lets you create a web-viewable version of a mailing.

### Event-related targeting
ActionKit event snippets let you [target events by campaign and date](https://roboticdogs.actionkit.com/docs/manual/developer/customizing_text.html#events-snippets)
Noting that `0 as days_from_today`, as in `{% withevents with user as attendee 'waves' as campaign 0 as days_from_today %}`, doesn't work - AK reads that as "false" and just lists all the events. The workaround is to use `on_date` with a custom variable like so:

`{% with today=now|date:"Y-m-d" %}{% withevents with user as attendee 'waves' as campaign today as on_date %}...{% endwithevents %} {% endwith %}`