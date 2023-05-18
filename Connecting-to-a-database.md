### Connecting to the database

1. Clone the [notifications-aws](https://github.com/alphagov/notifications-aws) repo
2. Go into the `scripts` directory and follow the instructions there to install the script that will connect to the database
3. Use the script to connect to the database in the appropriate environment: 

```bash 
gds aws notify-preview-admin -- db-connect.sh notifydb -- psql
```