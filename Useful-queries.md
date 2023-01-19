# Find services sending emails without a reply to email address

```sql
select
    services.id as service_id,
    services.name,
    services.volume_email as go_live_expected_email_count,
    services.go_live_at as service_go_live_date,
    count(*) as notifications_sent_without_reply_to_in_last_7_days
from
    notifications
left join services on
    services.id = notifications.service_id
    and services.research_mode is false
    and services.restricted is false
where
    notifications.notification_type = 'email'
    and notifications.reply_to_text is null
    and services.id not in (select distinct(service_id) from service_email_reply_to)
group by
    services.id
order by
    5 desc;
```

# Delete old broadcast messages

As part of our functional tests suite we create and send broadcasts messages on preview and check that they appear correctly in `/alerts`. The accumulation of such test broadcast messages can slow down our functional tests to the point they fail due to timeouts. 

Use these queries to delete old broadcasts messages (notice the cache clearing in the end)

```sql

\set messages_to_keep '7 days'

DELETE FROM broadcast_provider_message_number WHERE broadcast_provider_message_id IN (
    SELECT id FROM broadcast_provider_message WHERE broadcast_event_id IN (
        SELECT id FROM broadcast_event WHERE broadcast_message_id IN (
            SELECT id FROM broadcast_message WHERE created_at < NOW() - INTERVAL :'messages_to_keep'
        )
    )
);

DELETE FROM broadcast_provider_message WHERE broadcast_event_id IN (
    SELECT id FROM broadcast_event WHERE broadcast_message_id IN (
        SELECT id FROM broadcast_message WHERE created_at < NOW() - INTERVAL :'messages_to_keep'
    )
);

DELETE FROM broadcast_event WHERE broadcast_message_id IN (
    SELECT id FROM broadcast_message WHERE created_at < NOW() - INTERVAL :'messages_to_keep'
);

DELETE FROM broadcast_message WHERE created_at < NOW() - INTERVAL :'messages_to_keep';
```

Clear the broadcast cache from platform admin: https://www.notify.works/platform-admin/clear-cache


# List of potential users to send satisfaction survey to 2022

```sql
select
  users.id,
  users.name,
  users.email_address,
  users.logged_in_at as last_login,
  count_of_logins.num_of_logins,
  count(distinct services.id) as num_live_services_member_of,
  count(distinct organisation.id) as num_of_orgs_member_of,
  count(distinct organisation.organisation_type) as num_of_org_types_member_of,
  count(CASE WHEN permissions.permission = 'manage_settings' THEN 1 END) as num_of_live_services_manager_of,
  most_used_service.service_name,
  most_used_service.org_name,
  most_used_service.org_type
from users
join user_to_service on user_to_service.user_id = users.id
join services on user_to_service.service_id = services.id
join organisation on services.organisation_id = organisation.id
left outer join permissions on (services.id = permissions.service_id and users.id = permissions.user_id)
join (
  select (data ->> 'user_id')::uuid as user_id, count(*) as num_of_logins
  from events where event_type = 'sucessful_login'
  and created_at > '2021-06-24'
  group by 1
  ) as count_of_logins on users.id = count_of_logins.user_id
join (
  SELECT
  distinct users.id,
  FIRST_VALUE(service_name) OVER (PARTITION BY users.id ORDER BY service_usage.num_sent DESC) as service_name,
  FIRST_VALUE(organisation_name) OVER (PARTITION BY users.id ORDER BY service_usage.num_sent DESC) as org_name,
  FIRST_VALUE(organisation_type) OVER (PARTITION BY users.id ORDER BY service_usage.num_sent DESC) as org_type
  FROM users
  join user_to_service on user_id = users.id
  join (
      select
      services.id,
      services.name as service_name,
      organisation.name as organisation_name,
      organisation.organisation_type,
      sum(notifications_sent) as num_sent
      from ft_billing
      join services on services.id = ft_billing.service_id
      join organisation on services.organisation_id = organisation.id
      WHERE services.active = true
      and services.restricted = false
      and services.count_as_live = true
      and bst_date > '2021-06-27'
      group by 1, 2, 3, 4
  ) as service_usage on user_to_service.service_id = service_usage.id
) as most_used_service on users.id = most_used_service.id
WHERE services.active = true
and services.restricted = false
and services.count_as_live = true
and users.state = 'active'
and users.platform_admin = false
and users.logged_in_at > '2021-06-27'
group by 1,2,3,4,5,10,11,12
order by 3;
```

# List of potential users to send satisfaction survey to 2021

```sql
select
  users.name,
  email_address,
  users.created_at,
  logged_in_at,
  sum(case when services.restricted = true then 1 else 0 end) as num_trial_services,
  sum(case when services.restricted = false then 1 else 0 end) as num_live_services,
  string_agg(distinct (organisation.name || '--' || organisation.organisation_type), '|') as org_name_types
from users
left outer join user_to_service on user_to_service.user_id = users.id
left outer join services on user_to_service.service_id = services.id
left outer join organisation on services.organisation_id = organisation.id
where (services.active is null or services.active = true)
and (services.count_as_live is null or services.count_as_live = true)
and users.state = 'active'
and users.platform_admin = false
group by 1,2,3,4
```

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

# Daily notifications by channel

```sql
select
  bst_date,
  sum(case when notification_type = 'sms' then notifications_sent else 0 end) as sms,
  sum(case when notification_type = 'letter' then notifications_sent else 0 end) as letter,
  sum(case when notification_type = 'email' then notifications_sent else 0 end) as email
from ft_billing
where bst_date >= '2021-10-01' and bst_date < '2021-11-01'
group by bst_date
order by bst_date asc;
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

## Number of total letters sent and cost for time period
```
select bst_date, postage, rate as cost_per_letter, sum(notifications_sent) as num_letters, rate * sum(notifications_sent) as total_cost
from ft_billing
where notification_type = 'letter' 
and bst_date >= '2021-04-01'
and bst_date <= '2021-06-30'
group by bst_date, postage, rate
order by bst_date, postage, rate;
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
           case when notification_type = 'sms' then sum(notifications_sent) else 0 end total_sms,
           case when notification_type = 'sms' then sum(billable_units * b.rate_multiplier) else 0 end total_sms_fragments,
           a.free_sms_fragment_limit,
           case when notification_type = 'letter' then sum(notifications_sent) else 0 end as total_letters,
            case when notification_type = 'letter' then sum(notifications_sent * b.rate) else 0 end as total_letter_cost,
           case when notification_type = 'email' then sum(notifications_sent) else 0 end as total_emails
     from ft_billing b
     join services s on s.id = b.service_id
     join annual_billing a on s.id = a.service_id
     where bst_date >= '2020-04-01'
     and bst_date <= '2021-03-31'
     and a.financial_year_start = 2020
    group by b.service_id, s.name, a.free_sms_fragment_limit, notification_type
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


# Live Services - SMS and letter notifications and costs for a financial year
```sql
select
 s.name,
 s.id,
 o.name,
 o.id,
 sum(case when ft_b.notification_type = 'sms' then ft_b.billable_units else 0 end) as sms_fragments,
 sum(case when ft_b.notification_type = 'sms' then ft_b.notifications_sent else 0 end) as sms_notifications,
 sum(case when ft_b.notification_type = 'letter' then ft_b.notifications_sent else 0 end) as letter_notifications,
 sum(case when ft_b.notification_type = 'letter' then ft_b.notifications_sent * ft_b.rate else 0 end) as letter_cost
 from ft_billing ft_b
 join services s on ft_b.service_id = s.id
 join organisation o on s.organisation_id = o.id
 where not s.restricted and s.count_as_live and s.active
 and bst_date between '2020-04-01' and '2021-03-31'
 group by 1, 2, 3, 4
 order by 3, 1;
```

## International SMS sent by country

```sql
select c.country_name, count(*)
from (select
normalised_to,
CASE
    WHEN substr(normalised_to, 1, 4) = '1876' THEN 'Jamaica'
    WHEN substr(normalised_to, 1, 4) = '1869' THEN 'Saint Kitts and Nevis'
    WHEN substr(normalised_to, 1, 4) = '1868' THEN 'Trinidad and Tobago'
    WHEN substr(normalised_to, 1, 4) = '1849' THEN 'Dominican Republic'
    WHEN substr(normalised_to, 1, 4) = '1829' THEN 'Dominican Republic'
    WHEN substr(normalised_to, 1, 4) = '1809' THEN 'Dominican Republic'
    WHEN substr(normalised_to, 1, 4) = '1784' THEN 'Saint Vincent and the Grenadines'
    WHEN substr(normalised_to, 1, 4) = '1767' THEN 'Dominica'
    WHEN substr(normalised_to, 1, 4) = '1758' THEN 'Saint Lucia'
    WHEN substr(normalised_to, 1, 4) = '1721' THEN 'Sint Maarten'
    WHEN substr(normalised_to, 1, 4) = '1684' THEN 'American Samoa'
    WHEN substr(normalised_to, 1, 4) = '1671' THEN 'Guam'
    WHEN substr(normalised_to, 1, 4) = '1670' THEN 'Northern Mariana Islands'
    WHEN substr(normalised_to, 1, 4) = '1664' THEN 'Montserrat'
    WHEN substr(normalised_to, 1, 4) = '1649' THEN 'Turks and Caicos Islands'
    WHEN substr(normalised_to, 1, 4) = '1473' THEN 'Grenada'
    WHEN substr(normalised_to, 1, 4) = '1441' THEN 'Bermuda'
    WHEN substr(normalised_to, 1, 4) = '1345' THEN 'Cayman Islands'
    WHEN substr(normalised_to, 1, 4) = '1340' THEN 'United States Virgin Islands'
    WHEN substr(normalised_to, 1, 4) = '1284' THEN 'British Virgin Islands'
    WHEN substr(normalised_to, 1, 4) = '1268' THEN 'Antigua and Barbuda'
    WHEN substr(normalised_to, 1, 4) = '1264' THEN 'Anguilla'
    WHEN substr(normalised_to, 1, 4) = '1246' THEN 'Barbados'
    WHEN substr(normalised_to, 1, 4) = '1242' THEN 'Bahamas'
    WHEN substr(normalised_to, 1, 3) = '998' THEN 'Uzbekistan'
    WHEN substr(normalised_to, 1, 3) = '996' THEN 'Kyrgyzstan'
    WHEN substr(normalised_to, 1, 3) = '995' THEN 'Georgia'
    WHEN substr(normalised_to, 1, 3) = '994' THEN 'Azerbaijan'
    WHEN substr(normalised_to, 1, 3) = '993' THEN 'Turkmenistan'
    WHEN substr(normalised_to, 1, 3) = '992' THEN 'Tajikistan'
    WHEN substr(normalised_to, 1, 3) = '977' THEN 'Nepal'
    WHEN substr(normalised_to, 1, 3) = '976' THEN 'Mongolia'
    WHEN substr(normalised_to, 1, 3) = '975' THEN 'Bhutan'
    WHEN substr(normalised_to, 1, 3) = '974' THEN 'Qatar'
    WHEN substr(normalised_to, 1, 3) = '973' THEN 'Bahrain'
    WHEN substr(normalised_to, 1, 3) = '972' THEN 'Israel'
    WHEN substr(normalised_to, 1, 3) = '971' THEN 'United Arab Emirates'
    WHEN substr(normalised_to, 1, 3) = '970' THEN 'State of Palestine'
    WHEN substr(normalised_to, 1, 3) = '968' THEN 'Oman'
    WHEN substr(normalised_to, 1, 3) = '967' THEN 'Yemen'
    WHEN substr(normalised_to, 1, 3) = '966' THEN 'Saudi Arabia'
    WHEN substr(normalised_to, 1, 3) = '965' THEN 'Kuwait'
    WHEN substr(normalised_to, 1, 3) = '964' THEN 'Iraq'
    WHEN substr(normalised_to, 1, 3) = '963' THEN 'Syrian Arab Republic'
    WHEN substr(normalised_to, 1, 3) = '962' THEN 'Jordan'
    WHEN substr(normalised_to, 1, 3) = '961' THEN 'Lebanon'
    WHEN substr(normalised_to, 1, 3) = '960' THEN 'Maldives'
    WHEN substr(normalised_to, 1, 3) = '886' THEN 'Taiwan'
    WHEN substr(normalised_to, 1, 3) = '880' THEN 'Bangladesh'
    WHEN substr(normalised_to, 1, 3) = '870' THEN 'Pitcairn'
    WHEN substr(normalised_to, 1, 3) = '856' THEN 'Lao Peoples Democratic Republic'
    WHEN substr(normalised_to, 1, 3) = '855' THEN 'Cambodia'
    WHEN substr(normalised_to, 1, 3) = '853' THEN 'China, Macao Special Administrative Region'
    WHEN substr(normalised_to, 1, 3) = '852' THEN 'China, Hong Kong Special Administrative Region'
    WHEN substr(normalised_to, 1, 3) = '850' THEN 'Democratic Peoples Republic of Korea'
    WHEN substr(normalised_to, 1, 3) = '692' THEN 'Marshall Islands'
    WHEN substr(normalised_to, 1, 3) = '691' THEN 'Micronesia'
    WHEN substr(normalised_to, 1, 3) = '690' THEN 'Tokelau'
    WHEN substr(normalised_to, 1, 3) = '689' THEN 'French Polynesia'
    WHEN substr(normalised_to, 1, 3) = '688' THEN 'Tuvalu'
    WHEN substr(normalised_to, 1, 3) = '687' THEN 'New Caledonia'
    WHEN substr(normalised_to, 1, 3) = '686' THEN 'Kiribati'
    WHEN substr(normalised_to, 1, 3) = '685' THEN 'Samoa'
    WHEN substr(normalised_to, 1, 3) = '683' THEN 'Niue'
    WHEN substr(normalised_to, 1, 3) = '682' THEN 'Cook Islands'
    WHEN substr(normalised_to, 1, 3) = '681' THEN 'Wallis and Futuna Islands'
    WHEN substr(normalised_to, 1, 3) = '680' THEN 'Palau'
    WHEN substr(normalised_to, 1, 3) = '679' THEN 'Fiji'
    WHEN substr(normalised_to, 1, 3) = '678' THEN 'Vanuatu'
    WHEN substr(normalised_to, 1, 3) = '677' THEN 'Solomon Islands'
    WHEN substr(normalised_to, 1, 3) = '676' THEN 'Tonga'
    WHEN substr(normalised_to, 1, 3) = '675' THEN 'Papua New Guinea'
    WHEN substr(normalised_to, 1, 3) = '674' THEN 'Nauru'
    WHEN substr(normalised_to, 1, 3) = '673' THEN 'Brunei Darussalam'
    WHEN substr(normalised_to, 1, 3) = '672' THEN 'Antarctica and Heard Island and McDonald Islands and Norfolk Island'
    WHEN substr(normalised_to, 1, 3) = '670' THEN 'Timor-Leste'
    WHEN substr(normalised_to, 1, 3) = '599' THEN 'Bonaire, Sint Eustatius and Saba and Curaçao'
    WHEN substr(normalised_to, 1, 3) = '598' THEN 'Uruguay'
    WHEN substr(normalised_to, 1, 3) = '597' THEN 'Suriname'
    WHEN substr(normalised_to, 1, 3) = '596' THEN 'Martinique'
    WHEN substr(normalised_to, 1, 3) = '595' THEN 'Paraguay'
    WHEN substr(normalised_to, 1, 3) = '594' THEN 'French Guiana'
    WHEN substr(normalised_to, 1, 3) = '593' THEN 'Ecuador'
    WHEN substr(normalised_to, 1, 3) = '592' THEN 'Guyana'
    WHEN substr(normalised_to, 1, 3) = '591' THEN 'Bolivia'
    WHEN substr(normalised_to, 1, 3) = '590' THEN 'Guadeloupe, Saint Barthélemy, Saint Martin'
    WHEN substr(normalised_to, 1, 3) = '509' THEN 'Haiti'
    WHEN substr(normalised_to, 1, 3) = '508' THEN 'Saint Pierre and Miquelon'
    WHEN substr(normalised_to, 1, 3) = '507' THEN 'Panama'
    WHEN substr(normalised_to, 1, 3) = '506' THEN 'Costa Rica'
    WHEN substr(normalised_to, 1, 3) = '505' THEN 'Nicaragua'
    WHEN substr(normalised_to, 1, 3) = '504' THEN 'Honduras'
    WHEN substr(normalised_to, 1, 3) = '503' THEN 'El Salvador'
    WHEN substr(normalised_to, 1, 3) = '502' THEN 'Guatemala'
    WHEN substr(normalised_to, 1, 3) = '501' THEN 'Belize'
    WHEN substr(normalised_to, 1, 3) = '500' THEN 'Falkland Islands (Malvinas), South Georgia and the South Sandwich Islands'
    WHEN substr(normalised_to, 1, 3) = '423' THEN 'Liechtenstein'
    WHEN substr(normalised_to, 1, 3) = '421' THEN 'Slovakia'
    WHEN substr(normalised_to, 1, 3) = '420' THEN 'Czechia'
    WHEN substr(normalised_to, 1, 3) = '389' THEN 'The former Yugoslav Republic of Macedonia'
    WHEN substr(normalised_to, 1, 3) = '387' THEN 'Bosnia and Herzegovina'
    WHEN substr(normalised_to, 1, 3) = '386' THEN 'Slovenia'
    WHEN substr(normalised_to, 1, 3) = '385' THEN 'Croatia'
    WHEN substr(normalised_to, 1, 3) = '382' THEN 'Montenegro'
    WHEN substr(normalised_to, 1, 3) = '381' THEN 'Serbia'
    WHEN substr(normalised_to, 1, 3) = '380' THEN 'Ukraine'
    WHEN substr(normalised_to, 1, 3) = '379' THEN 'Holy See'
    WHEN substr(normalised_to, 1, 3) = '378' THEN 'San Marino'
    WHEN substr(normalised_to, 1, 3) = '377' THEN 'Monaco'
    WHEN substr(normalised_to, 1, 3) = '376' THEN 'Andorra'
    WHEN substr(normalised_to, 1, 3) = '375' THEN 'Belarus'
    WHEN substr(normalised_to, 1, 3) = '374' THEN 'Armenia'
    WHEN substr(normalised_to, 1, 3) = '373' THEN 'Republic of Moldova'
    WHEN substr(normalised_to, 1, 3) = '372' THEN 'Estonia'
    WHEN substr(normalised_to, 1, 3) = '371' THEN 'Latvia'
    WHEN substr(normalised_to, 1, 3) = '370' THEN 'Lithuania'
    WHEN substr(normalised_to, 1, 3) = '359' THEN 'Bulgaria'
    WHEN substr(normalised_to, 1, 3) = '358' THEN 'Finland'
    WHEN substr(normalised_to, 1, 3) = '358' THEN 'Åland Islands'
    WHEN substr(normalised_to, 1, 3) = '357' THEN 'Cyprus'
    WHEN substr(normalised_to, 1, 3) = '356' THEN 'Malta'
    WHEN substr(normalised_to, 1, 3) = '355' THEN 'Albania'
    WHEN substr(normalised_to, 1, 3) = '354' THEN 'Iceland'
    WHEN substr(normalised_to, 1, 3) = '353' THEN 'Ireland'
    WHEN substr(normalised_to, 1, 3) = '352' THEN 'Luxembourg'
    WHEN substr(normalised_to, 1, 3) = '351' THEN 'Portugal'
    WHEN substr(normalised_to, 1, 3) = '350' THEN 'Gibraltar'
    WHEN substr(normalised_to, 1, 3) = '299' THEN 'Greenland'
    WHEN substr(normalised_to, 1, 3) = '298' THEN 'Faroe Islands'
    WHEN substr(normalised_to, 1, 3) = '297' THEN 'Aruba'
    WHEN substr(normalised_to, 1, 3) = '291' THEN 'Eritrea'
    WHEN substr(normalised_to, 1, 3) = '290' THEN 'Saint Helena'
    WHEN substr(normalised_to, 1, 3) = '269' THEN 'Comoros'
    WHEN substr(normalised_to, 1, 3) = '268' THEN 'Eswatini'
    WHEN substr(normalised_to, 1, 3) = '267' THEN 'Botswana'
    WHEN substr(normalised_to, 1, 3) = '266' THEN 'Lesotho'
    WHEN substr(normalised_to, 1, 3) = '265' THEN 'Malawi'
    WHEN substr(normalised_to, 1, 3) = '264' THEN 'Namibia'
    WHEN substr(normalised_to, 1, 3) = '263' THEN 'Zimbabwe'
    WHEN substr(normalised_to, 1, 3) = '262' THEN 'French Southern Territories'
    WHEN substr(normalised_to, 1, 3) = '262' THEN 'Mayotte'
    WHEN substr(normalised_to, 1, 3) = '262' THEN 'Réunion'
    WHEN substr(normalised_to, 1, 3) = '261' THEN 'Madagascar'
    WHEN substr(normalised_to, 1, 3) = '260' THEN 'Zambia'
    WHEN substr(normalised_to, 1, 3) = '258' THEN 'Mozambique'
    WHEN substr(normalised_to, 1, 3) = '257' THEN 'Burundi'
    WHEN substr(normalised_to, 1, 3) = '256' THEN 'Uganda'
    WHEN substr(normalised_to, 1, 3) = '255' THEN 'United Republic of Tanzania'
    WHEN substr(normalised_to, 1, 3) = '254' THEN 'Kenya'
    WHEN substr(normalised_to, 1, 3) = '253' THEN 'Djibouti'
    WHEN substr(normalised_to, 1, 3) = '252' THEN 'Somalia'
    WHEN substr(normalised_to, 1, 3) = '251' THEN 'Ethiopia'
    WHEN substr(normalised_to, 1, 3) = '250' THEN 'Rwanda'
    WHEN substr(normalised_to, 1, 3) = '249' THEN 'Sudan'
    WHEN substr(normalised_to, 1, 3) = '248' THEN 'Seychelles'
    WHEN substr(normalised_to, 1, 3) = '246' THEN 'British Indian Ocean Territory'
    WHEN substr(normalised_to, 1, 3) = '245' THEN 'Guinea-Bissau'
    WHEN substr(normalised_to, 1, 3) = '244' THEN 'Angola'
    WHEN substr(normalised_to, 1, 3) = '243' THEN 'Democratic Republic of the Congo'
    WHEN substr(normalised_to, 1, 3) = '242' THEN 'Congo'
    WHEN substr(normalised_to, 1, 3) = '241' THEN 'Gabon'
    WHEN substr(normalised_to, 1, 3) = '240' THEN 'Equatorial Guinea'
    WHEN substr(normalised_to, 1, 3) = '239' THEN 'Sao Tome and Principe'
    WHEN substr(normalised_to, 1, 3) = '238' THEN 'Cabo Verde'
    WHEN substr(normalised_to, 1, 3) = '237' THEN 'Cameroon'
    WHEN substr(normalised_to, 1, 3) = '236' THEN 'Central African Republic'
    WHEN substr(normalised_to, 1, 3) = '235' THEN 'Chad'
    WHEN substr(normalised_to, 1, 3) = '234' THEN 'Nigeria'
    WHEN substr(normalised_to, 1, 3) = '233' THEN 'Ghana'
    WHEN substr(normalised_to, 1, 3) = '232' THEN 'Sierra Leone'
    WHEN substr(normalised_to, 1, 3) = '231' THEN 'Liberia'
    WHEN substr(normalised_to, 1, 3) = '230' THEN 'Mauritius'
    WHEN substr(normalised_to, 1, 3) = '229' THEN 'Benin'
    WHEN substr(normalised_to, 1, 3) = '228' THEN 'Togo'
    WHEN substr(normalised_to, 1, 3) = '227' THEN 'Niger'
    WHEN substr(normalised_to, 1, 3) = '226' THEN 'Burkina Faso'
    WHEN substr(normalised_to, 1, 3) = '225' THEN 'Côte dIvoire'
    WHEN substr(normalised_to, 1, 3) = '224' THEN 'Guinea'
    WHEN substr(normalised_to, 1, 3) = '223' THEN 'Mali'
    WHEN substr(normalised_to, 1, 3) = '222' THEN 'Mauritania'
    WHEN substr(normalised_to, 1, 3) = '221' THEN 'Senegal'
    WHEN substr(normalised_to, 1, 3) = '220' THEN 'Gambia'
    WHEN substr(normalised_to, 1, 3) = '218' THEN 'Libya'
    WHEN substr(normalised_to, 1, 3) = '216' THEN 'Tunisia'
    WHEN substr(normalised_to, 1, 3) = '213' THEN 'Algeria'
    WHEN substr(normalised_to, 1, 3) = '212' THEN 'Morocco'
    WHEN substr(normalised_to, 1, 3) = '212' THEN 'Western Sahara'
    WHEN substr(normalised_to, 1, 3) = '211' THEN 'South Sudan'
    WHEN substr(normalised_to, 1, 2) = '98' THEN 'Iran'
    WHEN substr(normalised_to, 1, 2) = '95' THEN 'Myanmar'
    WHEN substr(normalised_to, 1, 2) = '94' THEN 'Sri Lanka'
    WHEN substr(normalised_to, 1, 2) = '93' THEN 'Afghanistan'
    WHEN substr(normalised_to, 1, 2) = '92' THEN 'Pakistan'
    WHEN substr(normalised_to, 1, 2) = '91' THEN 'India'
    WHEN substr(normalised_to, 1, 2) = '90' THEN 'Turkey'
    WHEN substr(normalised_to, 1, 2) = '86' THEN 'China'
    WHEN substr(normalised_to, 1, 2) = '84' THEN 'Viet Nam'
    WHEN substr(normalised_to, 1, 2) = '82' THEN 'Republic of Korea'
    WHEN substr(normalised_to, 1, 2) = '81' THEN 'Japan'
    WHEN substr(normalised_to, 1, 2) = '66' THEN 'Thailand'
    WHEN substr(normalised_to, 1, 2) = '65' THEN 'Singapore'
    WHEN substr(normalised_to, 1, 2) = '64' THEN 'New Zealand'
    WHEN substr(normalised_to, 1, 2) = '63' THEN 'Philippines'
    WHEN substr(normalised_to, 1, 2) = '62' THEN 'Indonesia'
    WHEN substr(normalised_to, 1, 2) = '61' THEN 'Australia, Christmas Island, Cocos (Keeling) Islands'
    WHEN substr(normalised_to, 1, 2) = '60' THEN 'Malaysia'
    WHEN substr(normalised_to, 1, 2) = '58' THEN 'Venezuela'
    WHEN substr(normalised_to, 1, 2) = '57' THEN 'Colombia'
    WHEN substr(normalised_to, 1, 2) = '56' THEN 'Chile'
    WHEN substr(normalised_to, 1, 2) = '55' THEN 'Brazil'
    WHEN substr(normalised_to, 1, 2) = '54' THEN 'Argentina'
    WHEN substr(normalised_to, 1, 2) = '53' THEN 'Cuba'
    WHEN substr(normalised_to, 1, 2) = '52' THEN 'Mexico'
    WHEN substr(normalised_to, 1, 2) = '51' THEN 'Peru'
    WHEN substr(normalised_to, 1, 2) = '49' THEN 'Germany'
    WHEN substr(normalised_to, 1, 2) = '48' THEN 'Poland'
    WHEN substr(normalised_to, 1, 2) = '47' THEN 'Bouvet Island, Norway, Svalbard and Jan Mayen Islands'
    WHEN substr(normalised_to, 1, 2) = '46' THEN 'Sweden'
    WHEN substr(normalised_to, 1, 2) = '45' THEN 'Denmark'
    WHEN substr(normalised_to, 1, 2) = '44' THEN 'Guernsey, Isle of Man, Jersey'
    WHEN substr(normalised_to, 1, 2) = '43' THEN 'Austria'
    WHEN substr(normalised_to, 1, 2) = '41' THEN 'Switzerland'
    WHEN substr(normalised_to, 1, 2) = '40' THEN 'Romania'
    WHEN substr(normalised_to, 1, 2) = '39' THEN 'Italy'
    WHEN substr(normalised_to, 1, 2) = '36' THEN 'Hungary'
    WHEN substr(normalised_to, 1, 2) = '34' THEN 'Spain'
    WHEN substr(normalised_to, 1, 2) = '33' THEN 'France'
    WHEN substr(normalised_to, 1, 2) = '32' THEN 'Belgium'
    WHEN substr(normalised_to, 1, 2) = '31' THEN 'Netherlands'
    WHEN substr(normalised_to, 1, 2) = '30' THEN 'Greece'
    WHEN substr(normalised_to, 1, 2) = '27' THEN 'South Africa'
    WHEN substr(normalised_to, 1, 2) = '20' THEN 'Egypt'
    WHEN substr(normalised_to, 1, 1) = '7' THEN 'Russian Federation and Kazakhstan'
    WHEN substr(normalised_to, 1, 1) = '1' THEN 'United States of America, Canada, Puerto Rico'
    ELSE 'Unknown'
END as country_name
from notifications 
where notification_type = 'sms' and key_type = 'normal' and international is true) as c
group by 1
order by 1;
```

Data for this query was taken from https://github.com/datasets/country-codes/blob/master/data/country-codes.csv
and then manually edited into https://docs.google.com/spreadsheets/d/1kAVLoFbnxDJOkg2YsaJeKCMm0rjAA4YLnfLFaz1dIwA/edit#gid=1095522260 to give just the data needed to generate the query.

# For an organisation, show % delivery for SMS, by day for 7 days, by buckets (<1 minute, 1-10 minutes, >10 minutes)

Should be easily adaptable to run for a specific service, for a different notification type, or for different buckets.

```sql
WITH
fast_delivery AS (
    SELECT
        CONCAT(DATE(notifications.created_at), ' (', TO_CHAR(notifications.created_at, 'Day'), ')') AS created_at_date,
        COUNT(*) AS fast_delivery_count
    FROM
        notifications
    JOIN
        services ON notifications.service_id = services.id
    JOIN
        organisation ON organisation.id = services.organisation_id
    WHERE
        organisation.id = 'UUID'
        AND notifications.created_at > NOW()::date - interval '7 days'
        AND notifications.notification_type = 'sms'
        AND notifications.key_type = 'normal'
        AND notifications.notification_status = 'delivered'
        AND (EXTRACT(EPOCH FROM notifications.updated_at) - EXTRACT(EPOCH FROM notifications.created_at)) < 60
    GROUP BY created_at_date
    ORDER BY created_at_date
),
mid_delivery AS (
    SELECT
        CONCAT(DATE(notifications.created_at), ' (', TO_CHAR(notifications.created_at, 'Day'), ')') AS created_at_date,
        COUNT(*) AS mid_delivery_count
    FROM
        notifications
    JOIN
        services ON notifications.service_id = services.id
    JOIN
        organisation ON organisation.id = services.organisation_id
    WHERE
        organisation.id = 'UUID'
        AND notifications.created_at > NOW()::date - interval '7 days'
        AND notifications.notification_type = 'sms'
        AND notifications.key_type = 'normal'
        AND notifications.notification_status = 'delivered'
        AND (EXTRACT(EPOCH FROM notifications.updated_at) - EXTRACT(EPOCH FROM notifications.created_at)) >= 60
        AND (EXTRACT(EPOCH FROM notifications.updated_at) - EXTRACT(EPOCH FROM notifications.created_at)) <= 600
    GROUP BY created_at_date
    ORDER BY created_at_date
),
slow_delivery AS (
    SELECT
        CONCAT(DATE(notifications.created_at), ' (', TO_CHAR(notifications.created_at, 'Day'), ')') AS created_at_date,
        COUNT(*) AS slow_delivery_count
    FROM
        notifications
    JOIN
        services ON notifications.service_id = services.id
    JOIN
        organisation ON organisation.id = services.organisation_id
    WHERE
        organisation.id = 'UUID'
        AND notifications.created_at > NOW()::date - interval '7 days'
        AND notifications.notification_type = 'sms'
        AND notifications.key_type = 'normal'
        AND notifications.notification_status = 'delivered'
        AND (EXTRACT(EPOCH FROM notifications.updated_at) - EXTRACT(EPOCH FROM notifications.created_at)) > 600
    GROUP BY created_at_date
    ORDER BY created_at_date
)
SELECT
    fast_delivery.created_at_date AS created_at_date,
    ROUND(((fast_delivery.fast_delivery_count::float * 100) / (fast_delivery.fast_delivery_count + mid_delivery.mid_delivery_count + slow_delivery.slow_delivery_count))::numeric, 2) AS "% delivered in <1 minute",
    ROUND(((mid_delivery.mid_delivery_count::float * 100) / (fast_delivery.fast_delivery_count + mid_delivery.mid_delivery_count + slow_delivery.slow_delivery_count))::numeric, 2) AS "% delivered in 1 - 10 minutes",
    ROUND(((slow_delivery.slow_delivery_count::float * 100) / (fast_delivery.fast_delivery_count + mid_delivery.mid_delivery_count + slow_delivery.slow_delivery_count))::numeric, 2) AS "% delivered in >10 minutes"
FROM
    fast_delivery
JOIN mid_delivery on mid_delivery.created_at_date = fast_delivery.created_at_date
JOIN slow_delivery on slow_delivery.created_at_date = fast_delivery.created_at_date;
```

# For a service, show the # of text messages currently sending, grouped into buckets

```sql
SELECT SUM(CASE
               WHEN (EXTRACT(EPOCH FROM CURRENT_TIMESTAMP) - EXTRACT(EPOCH FROM notifications.updated_at)) < 60 THEN 1
               ELSE 0 END) AS under_1_minute,
       SUM(CASE
               WHEN (EXTRACT(EPOCH FROM CURRENT_TIMESTAMP) - EXTRACT(EPOCH FROM notifications.updated_at)) >= 60 AND
                    (EXTRACT(EPOCH FROM CURRENT_TIMESTAMP) - EXTRACT(EPOCH FROM notifications.updated_at)) < 600 THEN 1
               ELSE 0 END) AS between_1_minute_and_10_minutes,
       SUM(CASE
               WHEN (EXTRACT(EPOCH FROM CURRENT_TIMESTAMP) - EXTRACT(EPOCH FROM notifications.updated_at)) >= 600 AND
                    (EXTRACT(EPOCH FROM CURRENT_TIMESTAMP) - EXTRACT(EPOCH FROM notifications.updated_at)) < 3600 THEN 1
               ELSE 0 END) AS between_10_minutes_and_1_hour,
       SUM(CASE
               WHEN (EXTRACT(EPOCH FROM CURRENT_TIMESTAMP) - EXTRACT(EPOCH FROM notifications.updated_at)) >= 3600 AND
                    (EXTRACT(EPOCH FROM CURRENT_TIMESTAMP) - EXTRACT(EPOCH FROM notifications.updated_at)) < 14400 THEN 1
               ELSE 0 END) AS between_1_hour_and_4_hours,
       SUM(CASE
               WHEN (EXTRACT(EPOCH FROM CURRENT_TIMESTAMP) - EXTRACT(EPOCH FROM notifications.updated_at)) >= 1400 AND
                    (EXTRACT(EPOCH FROM CURRENT_TIMESTAMP) - EXTRACT(EPOCH FROM notifications.updated_at)) < 43200 THEN 1
               ELSE 0 END) AS between_4_hours_and_12_hours,
       SUM(CASE
               WHEN (EXTRACT(EPOCH FROM CURRENT_TIMESTAMP) - EXTRACT(EPOCH FROM notifications.updated_at)) >= 43200 AND
                    (EXTRACT(EPOCH FROM CURRENT_TIMESTAMP) - EXTRACT(EPOCH FROM notifications.updated_at)) < 86400 THEN 1
               ELSE 0 END) AS between_12_hours_and_24_hours,
       SUM(CASE
               WHEN (EXTRACT(EPOCH FROM CURRENT_TIMESTAMP) - EXTRACT(EPOCH FROM notifications.updated_at)) >= 86400 THEN 1
               ELSE 0 END) AS over_24_hours
FROM notifications
WHERE notifications.service_id = 'UUID'
  AND notifications.created_at > NOW()::date - interval '7 days'
  AND notifications.notification_type = 'sms'
  AND notifications.key_type = 'normal'
  AND notifications.notification_status IN ('sending', 'pending');
```