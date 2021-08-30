### Useful template tags with donor stats

{{ user.stats.highest_previous_contribution }} -- one-time donations only
{{ user.stats.second_highest_previous_contribution }} -- one-time donations only
{{ user.stats.donated_avg_once_exclude }} -- one-time donations only
{{ user.stats.most_recent_donation_exclude }} -- one-time donations only

{{ user.stats.most_recent_donation.amount }} -- most recent one time order
{{ user.stats.most_recent_donation_all.amount }} -- most recent, one time or recurring transaction
{{ user.stats.most_recent_recurring.amount }} -- most recently created recurring donation profile
{{ user.stats.most_recent_recurring_transaction.amount }} -- most recently charged recurring transaction

{{ user.stats.donated }} -- count of all donations / transactions
{{ user.stats.donated_once }} -- count of one time donations only
{{ user.stats.donated_recur }} -- count of recurring transactions only
the next four are past recurring transaction counts based on billing period:
{{ user.stats.donated_weekly }}
{{ user.stats.donated_monthly }} -- if you only have monthly recurring donations this would equal donated_recur
{{ user.stats.donated_quarterly }}
{{ user.stats.donated_yearly }}

{{ user.stats.donated_amt }} -- sum of all donations and transactions
{{ user.stats.donated_amt_once }} -- sum of one time donations only
{{ user.stats.donated_amt_recur }} -- sum of recurring transactions only
the next four are the sum of past recurring transactions restricted to specific billing periods:
{{ user.stats.donated_amt_weekly }}
{{ user.stats.donated_amt_monthly }}
{{ user.stats.donated_amt_quarterly }}
{{ user.stats.donated_amt_yearly }}
These last seven are average amounts, not summed amounts:
{{ user.stats.donated_avg }}
{{ user.stats.donated_avg_once }}
{{ user.stats.donated_avg_recur }}
{{ user.stats.donated_avg_weekly }}
{{ user.stats.donated_avg_monthly }}
{{ user.stats.donated_avg_quarterly }}
{{ user.stats.donated_avg_yearly }}

### Manual import from CSV
`core_order_account` field is automatically set to "import". You can add a header named donation_payment_account to associate imported donations with a specific entity.

ActionKit staff have to add new merchant account options (e.g. to import check donations that aren't processed through your credit card payment processor).

### Debugging fraud attempts

ActionKit currently uses the fraud detection system MaxMind to detect and prevent fraudulent txns. MaxMind looks at a bunch of signals, including: Distance between your IP address and your billing address, Distance between where your card was issued and your IP address (rarely a factor for US donors), User-Agent header, Accept-Language header

You can look at transaction attempts and associated maxmind scores in core_donationattemptlog

See more details at [[Credit Card Fraud issues]]

### Donation reversal

User's can't reverse their own donations, but a staff user can reverse in the admin UI, and developers can make an XML-RPC call to `Order.reverse()`

### matching core_transaction to core_order

When you update a recurring donation through an ‘update recurring donation’ page, a `core_transaction` record with `type = ‘recurring_order_update’` is logged, and that an action is also logged for that page_id. Is there a way to tie them together, so you can see which updates are happening through which page? There's no `action_id` in `core_transactions`, and it only ties to the original creation action through `core_order`.

No, there's nothing explicit linking the action to the transaction, and a 'good enough' workaround is to try matching `core_transaction` and `core_order` on timestamp for now. 

### Splitting out candidate donation amounts from order totals

The candidates and amounts are in order_details, the same way that products would be. 

Snippet example to get candidate amounts:

    {% for detail in action.order.order_details %}
    {{ detail.candidate.name }} - ${{ detail.amount }}
    {% endfor %}

How do I get the non-candidate amount into a snippet? Not in `order.amount` as you might expect - you have to use a report. 

If you create a query report named something like order_other_amount containing SQL along the following lines...

    select core_order.total - sum( core_order_detail.amount ) 
    from core_order 
    join core_order_detail on core_order.id = core_order_detail.order_id 
    where core_order.id = {{ order_id }}

... then you can embed the results into your thanks page template with the report tag.

`{% report 'order_other_amount' with order.id as order_id %}`

### Recurring donation tracking

Say a member has a failed recurring payment on 1/3, we email them on 1/5, and they update their payment information on 1/7. Is there a marker in the data that they have successfully updated? Specifically, is a core_transaction record created immediately, or does it not show up until the next billing cycle on 2/3? Does it behave the same for both Braintree and PFP billers? 

When a user updates their recurring donation, a recurring donation update action is immediately recorded and a transaction of type `recurring_order_update` is also created.

### Donation "Other" amount in confirmation email

Use `{{ order.other_amount }}` to get the "Other" amount in a confirmation email.

### Tracking Admin updates

Recurring donations which are cancelled via the admin will have a core_orderrecurring.status of "canceled_by_admin". Unfortunately, there is not a specific admin user associated with those changes.

Changes to the amount or billing information of a card made through the admin are typically processed as actions on the page named "admin_update_recurring" (id 11).

There is also a more general change log for the AK admin, but it only covers some types of changes. Here's a sample query against the tables involved:

```
select action_time, username, concat(app_label, '_', model) as type, object_id, object_repr, change_message from django_admin_log dal join auth_user au on ( dal.user_id = au.id ) left join django_content_type dct on ( dal.content_type_id = dct.id ) order by dal.id desc limit 100; )
```

# Required fields for donations

billing address and city are required for donations without a payment hash.