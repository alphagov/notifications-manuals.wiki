# Welcome to the Notify Knowledge sharing page.
## Please fell free to add a topic that might help your fellow Notify team member.

Add a sub page under this main page and use this page a content page
If you feel there is no topic yet for your content, just create a topic here and the sub page, adding a link to it under your new topic.


## TOPICS

# AWS


# Datatabases



### Connecting to the database

1. Clone the [notifications-aws](https://github.com/alphagov/notifications-aws) repo
2. Go into the `scripts` directory and follow the instructions there to install the script that will connect to the database
3. Use the script to connect to the database in the appropriate environment: 

```bash 
gds aws notify-preview-admin -- db-connect.sh notifydb
```

