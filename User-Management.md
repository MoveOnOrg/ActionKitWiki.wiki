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