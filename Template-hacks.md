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

### What template am I?

Use the `{{ filename }}` snippet to determine which template is getting rendered. for example 'user_update.html'

### Query string page arguments

You can get at query args by accessing the 'request' object's GET dict.

(on /me/update/?blarg=yes)
blarg is `{{ request.GET.blarg }}` => blarg is yes

### Doing a/b/c splits with modulo: examples 
First include in the template, if not already there `{% load actionkit_tags %}` (this is true for mailings/mailing templates, too)

2-way split: `{% if user.id|mod:5233|mod:2 == 0 %} {% else %} {% endif %}`

Multi-way split--in this case 5 way: `{% if user.id|mod:613|mod:5 == 0 %} {% elif user.id|mod:613|mod:5 == 1 %} {% elif user.id|mod:613|mod:5 == 2 %} {% elif user.id|mod:613|mod:5 == 3 %} {% else %}`

Consult your analytics team for a largish prime to use in the first modulo -- the important thing is that it does not intersect current ongoing tests.

### Including template snippets from variables

If you have a large block of template code you'd like to make a little more readable while editing a mailing, you can drop the template code in a mailing field and include it like this: `{% include_tmpl custom_fields.name_of_your_field %}`

### User form custom classes
When user_form.html includes fields via ﻿⁠⁠⁠⁠{{ field.input_tag }}﻿⁠⁠⁠⁠, you need to use a custom HTML field if you want any control over the HTML that's output.

### Sortin'

E.g. sorting a dictionary of events in a mailing template:
`{% for event in events|dictsort:'starts_at' %} ... {% endfor %}`

### Rolling your own Tell-a-friend form (TAF)

The form requires name="taf" on the form, which then runs some JS on submit to add a bunch of input values to the form: akid, referring_akid, form_name, url, and js. If you do your own form, you probably  need to add those inputs to it.

## Template tools

You can develop and test your templates locally with [Actionkit Templates](https://github.com/MoveOnOrg/actionkit-templates) developed by MoveOn


