### Welcome to the Notify infrastructure paas-aws migration page.

## AWS

* [Running commands inside ECS containers](Running-commands-inside-ECS-containers)
* [Connecting to a database](Connecting-to-a-database)
* [Connecting to redis](Connecting-to-REDIS)

## Query ECS logs

### See all error logs across all ECS apps

1. Log into the preview AWS console using `gds aws notify-preview -l`
2. Visit [AWS Cloudwatch Logs Insights](https://eu-west-1.console.aws.amazon.com/cloudwatch/home?region=eu-west-1#logsV2:logs-insights)
3. Select all log groups beginning with `/notify/ecs/`
4. Add the query
    ```
    fields @timestamp, @message, @logStream, @log
    | filter @message like /ERROR/
    ````
5. Choose your time and click 'Run query'
