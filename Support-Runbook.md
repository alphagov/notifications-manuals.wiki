# Support Runbook

* [Replay notification callbacks](#Replay-notification-callbacks)
* [Add an external developer to the team](#Add-an-external-developer-to-the-team)
* [Leavers ticket](#Leavers-ticket)
* [Deal with services with high failure rates or sending sms to tv numbers](#Deal-with-services-with-high-failure-rates-or-sending-sms-to-tv-numbers)

## Replay notification callbacks

If callbacks have failed to be sent to a service, for example because their service was down and we have retried the maximum number of times, the service may ask to have the callbacks sent again. To do this:

1. Find the client references for all the notifications that need to be replaced and put these in a CSV file without a header e.g.

```
\copy (select client_reference
from notifications
where notification_type = 'email'
and service_id = 'your-service-id'
and updated_at >= '2019-12-04 05:45'
and updated_at <= '2019-12-04 07:25') To 'callbacks.csv';
```
Your file should look like:
```
client-reference-uuid-1
client-reference-uuid-2
client-reference-uuid-3
```

2. Run the replay-service-callbacks command from the API

```
cat callbacks.csv | cf v3-ssh notify-api -i 0 -c "cat > remote_path.csv" # copy your local file to instance
cf v3-ssh notify-api -i 0
exec /tmp/lifecycle/launcher /home/vcap/app "bash -l" "" # source the environment
flask command replay-service-callbacks -f ../remote_path.csv -s your-service-id
```

## Leavers ticket
When someone leaves you should copy the process found in [this pivotal ticket](https://www.pivotaltracker.com/story/show/170126452). Even if they are not a developer, you should check all the tasks as we often give permissions to non developers such as allowing product managers and content designers to edit Github.

## Add an external developer to the team
We are supported by a company called Unboxed. If they add a new developer to the support rota then you should copy the process found in [this pivotal ticket](https://www.pivotaltracker.com/story/show/170102316).

## Deal with services with high failure rates or sending sms to tv numbers

### What are TV numbers?
These are numbers reserved for the use in TV and drama. The range of TV numbers are 07700 900000 to 900999. When an SMS notification is sent to such a number, we get a 'permanent-failure' status back and we are billed for this notification

### Actions
First, confirm problem through investigating the service dashboard. Next, contact the service about the issue. There is a big chance they are using a live api key for tests without knowing that sending to TV numbers is billable.