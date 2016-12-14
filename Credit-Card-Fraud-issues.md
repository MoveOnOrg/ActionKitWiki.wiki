Credit card fraud issues:

* [Maxmind settings](https://act.moveon.org/docs/manual/guide/fundraising_pagesettings.html?highlight=maxmind#fraud-filters-donation): 90 is more permissive, 20 is less restrictive
* You can see these failed attempts and their scores by joining against the core_action table:

```sql
select core_action.created_at, user_id,
maxmind_score, core_action.status
from core_action join core_donationattemptlog
on core_action.id = core_donationattemptlog.action_id
order by 1
```

### Reversing fraudulent donations via API

You can reverse donations via the REST API using a POST:

POST `/rest/v1/order/:id/reverse/`
