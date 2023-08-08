### Welcome to the Notify infrastructure paas-aws migration page.

## AWS

* [Running commands inside ECS containers](Running-commands-inside-ECS-containers)

## Datatabases

* [Connecting to a database](Connecting-to-a-database)

## Query ECS logs

### See all error logs across all ECS apps

1. Log into the preview AWS console using `gds aws notify-preview -l`
2. Visit https://eu-west-1.console.aws.amazon.com/cloudwatch/home?region=eu-west-1#logsV2:logs-insights
3. Select all log groups beginning with `/notify/ecs/`
4. Add the query
    ```
    fields @timestamp, @message, @logStream, @log
    | filter @message like /ERROR/
    ````
5. Choose your time and click 'Run query'

https://eu-west-1.console.aws.amazon.com/cloudwatch/home?region=eu-west-1#logsV2:logs-insights$3FqueryDetail$3D~(end~0~start~-3600~timeType~'RELATIVE~unit~'seconds~editorString~'fields*20*40timestamp*2c*20*40message*2c*20*40logStream*2c*20*40log*0a*7c*20filter*20*40message*20like*20*2fERROR*2f*0a~queryId~'d71e9063865bea69-2d4c88c-4a958ff-4aa29ae8-c1ce328c4070a6c9537e8cbd~source~(~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fadmin~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fantivirus-web~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fantivirus-worker~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fapi-web~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fapi-worker-internal~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fapi-worker-jobs~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fapi-worker-letters~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fapi-worker-periodic~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fapi-worker-receipts~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fapi-worker-reporting~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fapi-worker-research~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fapi-worker-retry-tasks~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fapi-worker-save-api-notifications~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fapi-worker-sender~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fapi-worker-sender-letters~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fapi-worker-service-callbacks~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fdocument-download-api~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fdocument-download-frontend~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fmigration~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2fprometheus-preview~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2ftemplate-preview-web~'arn*3aaws*3alogs*3aeu-west-1*3a302763885840*3alog-group*3a*2fnotify*2fecs*2ftemplate-preview-worker))




