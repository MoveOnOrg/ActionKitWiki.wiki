###Event mailings
The From: lines on event mailings come from several different places:
* When an admin emails event attendees, the email uses the from-line from the event attend page. Same when an event is canceled.
* When an admin emails a host, the email uses the from-line of the event signup page.
* Emails between hosts and attendees use the sender's email address for reply-to, and from: is the User-Generated Emails From Address configured for your instance here: /dash/config/.

`{{ event.creator.name }}` will include the event host's creator's name in an event mailing template.

Templates for event mailings are set when the corresponding event creation page is created. Subsequent edits to the template will not show up in mailings sent from existing event pages.
 
###Templates
Campaign dashboard and event list are not editable templates.

