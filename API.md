### users
To create a user and add their phone number in one API call, pass `[{"phone": "12345", ...}, {"phone": "5678", ...}]` where phone looks like `{'phone': '12345', 'type': 'home', 'source': 'API'}﻿⁠⁠⁠⁠` as part of the user data

### actions
POSTing an action to /rest/v1/action/ for an unsubbed user re-subscribes them and sends them an after-action email on that action too unless you suppress those side effects with parameters