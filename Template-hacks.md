Main documentation for template tags/filters and variables is at https://roboticdogs.actionkit.com/docs/manual/guide/customtags.html

This page is meant to list ways of getting around a thorny non-straightforward issue.

###Comparing render time to a particular date based on a custom field

Using the [`right_now` tag](https://roboticdogs.actionkit.com/docs/manual/guide/customtags.html#right-now), here we
use it to determine if a hosting deadline has passed

```
{% right_now %}
{% if page.custom_fields.hosting_signup_deadline and page.custom_fields.hosting_signup_deadline < now|date:"Y-m-d" %}
<h1>HOSTING DEADLINE PASSED.</h1>
{% else %}
... normal form ...
{% endif %}
```

###What template am I?

Use the {{ filename }} snippet to determine which template is getting rendered. for example 'user_update.html'

###Page args?

You can get at query args by accessing the 'request' object's GET dict.

(on /me/update/?blarg=yes)
blarg is {{ request.GET.blarg }} => blarg is yes
