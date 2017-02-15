###Event mailings
The From: lines on event mailings come from several different places:
* When an admin emails event attendees, the email uses the from-line from the event attend page. Same when an event is canceled.
* When an admin emails a host, the email uses the from-line of the event signup page.
* Emails between hosts and attendees use the sender's email address for reply-to, and from: is the User-Generated Emails From Address configured for your instance here: /dash/config/.

### Cancel, delete, hide

`Make private` removes the event from public listing without sending a notification; hosts and attendees can still use tools. `Cancel` sends a notification email. `Delete` also sends a notification email but it is logged with a different status and can only be done by an admin.
Cancelled events cannot be restored (except maybe by API? haven't tried it yet)

###Templates
See also [Template hacks](https://github.com/MoveOnOrg/ActionKitWiki/wiki/Template-hacks).

Campaign dashboard and event list are not editable templates.

Templates for event mailings are set when the corresponding event creation page is created. Subsequent edits to the template will not show up in mailings sent from existing event pages.

Example snippets that will display the 3 closest events to user within a campaign and within a 40 mile radius, ordered by start date:

```
{% withevents with user as nearby_user 'campaign-name' as campaign 40 as radius 3 as limit %}{% requires_value events %}{% for event in events|dictsort:'starts_at' %}
<blockquote><strong>{{ event.title }}</strong><br /> 
{{ event.starts_at }}<br /> {{ event.venue }}<br /> 
{{ event.city }}, {{ event.state }}<br /> 
<strong><a href="http://act.moveon.org/event/{{ page_name }}/{{ event.id }}/signup/?no_redirect=1">Sign me up!</a></strong></blockquote>
{% endfor %}{% endwithevents %}
```

You can also replace `user.zip as zip` instead of `user as nearby_user`.  When you use `{% withevents with user.zip as zip %}` you're using zip codes for the radius search on the content. So he recommends that you use `{% withevents with user as nearby_user %}` in order to have the content also use location codes for the radius search, and therefore better match the targeting.

`{% requires_value events %}` is important to prefix any `{% for event in events ... %}` otherwise people will be sent emails even if they have no events to list.

`{{ event.creator.name }}` will include the event host's/creator's name in an event mailing template.
There is currently no way to include the sender's name in the event email body unless the sender is the host.

⁠⁠⁠⁠`{{ event.custom_fields.[custom_field_name] }}` gets the contents of a custom eventfield﻿⁠⁠⁠⁠

See below for snippets that work on host pages only.
 
###Date/Time

When an event is created or changed, the event timezone is determined based on the location of the venue. The event timezone is then only used to check whether an event is in the past. AK doesn't take the timezone of hosts or attendees into account.

Date recognition (see datepicker.html template) is pretty rigid, with _date, _time, _ampm fields all required. The parts are concatenated then run through python's strptime with the format "%m/%d/%Y %I:%M %p". %I is the limiting formatter, as it only accepts a 12-hour format.

### Invitation form (template)

akid, url, and form_name fields need to be added to the https://act.moveon.org/docs/manual/developer/templates.html?highlight=template#event-invite form immediately before submit (via JS) rather than on page load (in the template) bc AK supports hosting those pages outside of an actionkit server and has to be able to populate those fields if someone chooses to host a page externally.

### Host pages

attendees count: `{{ event.attendee_signups|length }}`
hosts count: `{{ event.hosts|length }}`
event rsvp total on the event host dashboard page includes hosts AND attendees

### Host login and act as host

"Act as host" is intended for use only by staff users of AK. There is no system to manage non-staff users' passwords. Confusingly, clicking that link if you don't have a staff account will ask you to login as a non-staff user but the link ultimately doesn't let you act as host.

### Bulk imports
By API only. See [https://github.com/boldprogressives/actionkit-csv-events](https://github.com/boldprogressives/actionkit-csv-events)

### Event search
Default event search pages work with zip as well as with city, state.
[This](https://roboticdogs.actionkit.com/docs/manual/api/events.html#public-search) is the closest thing we have to a public event search API.

### Emails

AK does not store the contents of emails sent by event hosts. Unsubscribed members still receive transaction mailings such as event RSVP confirmations and messages to attendees from hosts.

### Social share meta image and text / Open Graph / Twitter cards

These aren't built into the events UI. Add them to your event templates with custom fields.