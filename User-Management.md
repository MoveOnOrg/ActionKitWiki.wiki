### User changes their email address

What happens exactly when a user updates their email address from:
* either /me/update/
* is fully logged in and then fills in user_email with a different value
?

Taking action with a new email address will create a new user, regardless of whether the user is logged in or not. There isn't currently any way to change that.

Updating on /me/update does make the change in-place.