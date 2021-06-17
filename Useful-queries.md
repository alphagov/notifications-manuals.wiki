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

# List of users with `manage_settings` or `manage_api_keys` permissions for all live services
Useful if we need to email all live services an update about Notify, this will copy a CSV file to your Downloads folder.
You might need to copy this into an editor from the PSQL command line tool (sometimes the editor doesn't like the linebreaks when pasting this query). To access an editor type `\e`. 

```sql
\copy (select s.id service_id,
       s.name service_name,
       u.name user_name,
       u.email_address
 from users u
 join user_to_service us on (u.id = us.user_id)
 join services s on (s.id = us.service_id)
 join permissions p on (s.id = p.service_id and u.id = p.user_id)
where p.permission = 'manage_api_keys'
and s.restricted = False
and s.research_mode = False
and s.active = True
and s.name not ilike ('%test%')
order by s.name) To '~/Downloads/service_managers.csv' delimiter ',' CSV HEADER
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

## The free allowance and number of billable units used per service 
(This example is for the start of the 2020 financial year to yesterday)
```sql
select services.id as service_id, services.name as service_name, annual_billing.free_sms_fragment_limit as free_allowance, coalesce(sum(billable_units * rate_multiplier), 0) as units_used from services
join annual_billing on services.id = annual_billing.service_id
left outer join ft_billing on services.id = ft_billing.service_id and bst_date >= '2020-04-01'
where services.active = 't'
and services.restricted = 'f'
and services.count_as_live = 't'
and financial_year_start = 2020
and (bst_date is null or bst_date >= '2020-04-01')
and ft_billing.notification_type = 'sms'
group by(services.id, annual_billing.free_sms_fragment_limit)
order by services.name;
```

## Total volumes for all services.

```sql
select service_id,
       service_name,
       sum(total_sms) total_sms,
       sum(total_sms_fragments) as total_sms_fragments,
       free_sms_fragment_limit,
       sum(total_letters) total_letters,
       sum(total_letter_cost) total_letter_cost,
       sum(total_emails) total_emails
from (
    select b.service_id,
           s.name service_name,
           sum(notifications_sent) total_sms,
           sum(billable_units * b.rate_multiplier) total_sms_fragments,
           a.free_sms_fragment_limit,
           0 as total_letters,
           0 as total_letter_cost,
           0 as total_emails
     from ft_billing b
     join services s on s.id = b.service_id
     join annual_billing a on s.id = a.service_id
     where bst_date >= '2020-04-01'
     and bst_date <= '2021-03-31'
     and a.financial_year_start = 2020
     and notification_type = 'sms'
    group by b.service_id, s.name, a.free_sms_fragment_limit
    UNION ALL
    select b.service_id,
           s.name service_name,
           0 total_sms,
           0 total_sms_fragments,
           a.free_sms_fragment_limit,
           sum(notifications_sent) as total_letters,
           sum(notifications_sent * b.rate) as total_letter_cost,
           0 as total_emails
     from ft_billing b
     join services s on s.id = b.service_id
     join annual_billing a on s.id = a.service_id
     where bst_date >= '2020-04-01'
     and bst_date <= '2021-03-31'
     and a.financial_year_start = 2020
     and notification_type = 'letter'
    group by b.service_id, s.name, a.free_sms_fragment_limit
    UNION ALL
    select b.service_id,
           s.name service_name,
           0 total_sms,
           0 total_sms_fragments,
           a.free_sms_fragment_limit,
           0 as total_letters,
           0 as total_letter_cost,
           sum(notifications_sent) as total_emails
     from ft_billing b
     join services s on s.id = b.service_id
     join annual_billing a on s.id = a.service_id
     where bst_date >= '2020-04-01'
     and bst_date <= '2021-03-31'
     and a.financial_year_start = 2020
     and notification_type = 'letter'
    group by b.service_id, s.name, a.free_sms_fragment_limit
    ) as results
group by service_id, service_name, free_sms_fragment_limit
order by 2;
```

# Total volumes on the platform

```sql
select sum(total_sms) total_sms,
       sum(total_letters) total_letters,
       sum(total_emails) total_emails
from (
select case when notification_type = 'sms' then sum(notifications_sent) else 0 end total_sms,
       case when notification_type = 'letter' then sum(notifications_sent) else 0 end as total_letters,
       case when notification_type = 'email' then sum(notifications_sent) else 0 end as total_emails
 from ft_billing b
 where bst_date >= '2020-05-01'
 and bst_date <= '2021-05-31'
group by notification_type
    ) as results;
```
