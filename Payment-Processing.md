## Retrying Payments during processing

There are two methods for doing retries, Braintree's and ActionKit's.

Braintree's (configurable in the payment gateway) can be set to retry twice and then either leave past due, continue retrying, or cancel the subscription. This is the preferable option if two retries (after up to 10 days each) are enough. The problem with the "continue retrying" option is that the past-due amount accrues over time, resulting in a large payment if the profile recovers. This isn't generally what clients want, or what donors expect.

The ActionKit retry system is for if you want to keep retrying beyond the first month the subscription becomes past-due (and amount due does not accrue). It's configurable in /dash/config.

ActionKit recommends against having both active at the same time.

<b>Q: Does core_transaction.type = 'retry' effectively work the same as 'sale', in that if it's successful it means it actually charged? We have a bunch of reporting and processes that rely on the data that assume that the only recurring transaction charges are type = 'sale', and I want to make sure we update appropriately.</b>

'retry' is a separate transaction type that logs actionkit requests to the payment processor to retry the profile. A separate 'sale' transaction will be created if a the payment succeeds (or fails).

<b>Q: What happens to the core_orderrecurring record status after it starts failing, if Braintree retries are turned off?</b>

The status remains 'active' until canceled by the processor, user, or an admin. (ActionKit is considering adding a 'past-due' status, but hasn't done so.)

<b>If an AK-initiated retry is successful, does it go back and update the Braintree profile and core_orderrecurring to an active status?</b>

It stays "active". (If/when there is a "past-due" status, a successful transaction here would return the profile to 'active' status.)

[ActionKit Retry Documentation](https://docs.actionkit.com/docs/manual/guide/overview.html#recurring-retry)
