### Connecting to the database

1. Clone the [notifications-aws](https://github.com/alphagov/notifications-aws) repo
2. Follow the install instructions [in the readme](https://github.com/alphagov/notifications-aws/blob/main/scripts/db-connect/README.md).
3. Use the script to connect to the database in the appropriate environment with the appropriate rule: 

```
# psql will connect you to the notifydb RDS instance with the readonly user
gds aws notify-preview -- db-connect.sh notifydb -- psql

# psql will connect you to the notifydb RDS instance with the write user
gds aws notify-preview-admin -- db-connect.sh notifydb -- psql

# psql will connect you to the notifydb RDS instance with the admin user which has full rds privileges
gds aws notify-preview-admin -- db-connect.sh --role admin notifydb -- psql
```