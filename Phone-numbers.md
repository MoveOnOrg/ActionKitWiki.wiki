### Storing only phone numbers (e.g. for SMS subscription form)
email address is required to create an AK user - it is a unique ID. So you can generate a unique email ID for each person who signs up for text messages only.

### Storing wrong numbers
Store an action with action_blacklisted_phone=xyz (ideally with it normalized to the 10-digit form). You can query it with the (name, value) index and the action lets you trace it back to a user/time
