### User changes their email address

What happens exactly when a user updates their email address from:
* either /me/update/
* is fully logged in and then fills in user_email with a different value
?

Taking action with a new email address will create a new user, regardless of whether the user is logged in or not. There isn't currently any way to change that.

Updating on /me/update does make the change in-place.

### Reengagement

When are migrations on and off reengagement run when we enable the "Automatic list migration enabled" Re-engagement option? 

The jobs currently run daily, no earlier than 0830 UTC. The exact time of the run will vary, night-to-night.

### Login token api through rest?
the XML RPC api makes it possible to get a login token: https://act.moveon.org/docs/manual/api/index.html?highlight=login%20token%20api but you have to actually send them to /login and pass the actual target through as the next param: https://act.moveon.org/login/?next=/your/actionkit/next/page/&i=al.1454438152.86400.33000002.sTVGsr&l=1  Right now xmlrpc requests require a super-user.

### Tracking unsubscribes
What's the best way to query unsubscribes in actionkit for synchronization purposes? Check out core_subscriptionhistory and 
core_unsubscrbeaction and core_subscriptionchangetype

If the user asks to unsub from lists they were already unsubbed from, an action in core_unsubscrbeaction is recorded, but not a core_subscriptionhistory When we don't make a subscription history record, it's because we really didn't unsubscribe anyone. Same goes for subscription requests to lists the user is already subscribed to.

### Workaround for email being a required user field (SMS/Social)

For receiving members without an email (e.g. for sms subscriptions or social logins), a workaround is to set the email (in a hidden field) to `SOMETHING@example.com` while making sure that SOMETHING is unique to the user.  When doing so, it's also important to add the hidden field `<input type="hidden" name="suppress_subscribe" value="1" />` so that Actionkit does not subscribe the fake email to any actual list.

