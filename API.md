### users
To create a user and add their phone number in one API call, pass `[{"phone": "12345", ...}, {"phone": "5678", ...}]` where phone looks like `{'phone': '12345', 'type': 'home', 'source': 'API'}﻿⁠⁠⁠⁠` as part of the user data

### actions
POSTing an action to /rest/v1/action/ for an unsubbed user re-subscribes them and sends them an after-action email on that action too unless you suppress those side effects with parameters

sending and tracking actions at /act/ with cross-domain ajax: 
* see https://act.moveon.org/admin/core/ajaxwidget/
* underneath, it's using http://act.moveon.org/samples/widget.js
* and what widget.js is doing is a JSONP post: it creates a script tag like `﻿⁠⁠⁠⁠<script src="//act.moveon.org/act?page=usda&email=randall@wawd.com&callback=receivedWidgetResponse">﻿⁠⁠⁠⁠` that has the user's submissions in the query string, and ﻿⁠⁠⁠⁠callback=receivedWidgetResponse﻿⁠⁠⁠⁠ means that the script will call ﻿⁠⁠⁠⁠`receivedWidgetResponse({"result":"success"})﻿⁠⁠⁠⁠` or ﻿⁠⁠⁠⁠`receivedWidgetResponse({"result":"error", errors:["ZIP is required"]})﻿⁠⁠⁠⁠`. widget.js has artisanal small-batch handwritten code for each step of JSONP (making the script tag, etc.), but you can do it more succinctly with recent versions of jQuery: search for 'jsonp' at http://api.jquery.com/jquery.ajax/
 api.jquery.com
* See also [https://act.moveon.org/docs/manual/api/rest/actionprocessing.html](https://act.moveon.org/docs/manual/api/rest/actionprocessing.html)

### events

It is possible to POST the same event ID and field name combination to /rest/v1/eventfield/ multiple times. It will create multiple event field records with the same name for the same event. Must GET and then DELETE previous records to enforce uniqueness. If you have the custom field ID already, then use PUT.

Delete events with CURL:
`curl -X PATCH -d '{"status" : "deleted"}' -H 'Content-Type: application/json' -u 'user:pwd' https://act.moveon.org/rest/v1/event/<event-id>/`
