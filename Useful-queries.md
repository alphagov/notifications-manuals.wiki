# List of users with `manage_settings` or `manage_api_keys` permissions

Useful when we need to send an email to services. 

```sql
select distinct(u.name), u.email_address, s.name service_name
from services s
join user_to_service us on (s.id = us.service_id)
join users u on (us.user_id = u.id)
join permissions p on (s.id = p.service_id and u.id = p.user_id)
where p.permission in ('manage_settings', 'manage_api_keys')
and s.active = True
and s.id in ('service_id', 'service_id')
order by s.name;
```

# Chris’ big gist of queries

https://gist.github.com/quis/5076e25dae9014771dee65f24daf2682

## Text message status by provider
```sql
select count(*), notification_status, sent_by as provider
from notifications
where notification_type = 'sms'
and key_type != 'test'
and notification_status != 'created'
and created_at >= '2020-04-24 00:00'      -- Add the correct date here
group by notification_status, provider
order by notification_status, provider;
```

## Number of sms messages and billable units sent for time period
```
select provider, sum(notifications_sent) as notifications_sent, sum(billable_units) as billable_units
from ft_billing
where notification_type = 'sms'
and bst_date >= '2020-10-01'
and bst_date < '2020-11-01'
group by provider;
```