### Welcome to the Notify infrastructure paas-aws migration page.

## AWS

* [Running commands inside ECS containers](Running-commands-inside-ECS-containers)

## Datatabases

* [Connecting to a database](Connecting-to-a-database)

## Query ECS logs

### See all error logs across all ECS apps

First, log into the preview AWS console using `gds aws notify-preview -l` and then [see all error logs across all ECS apps][1] using a custom Cloudwatch Logs Insights search

[1]: https://eu-west-1.console.aws.amazon.com/cloudwatch/home?region=eu-west-1#logsV2:logs-insights\$3FqueryDetail\$3D~(end~0~start~-43200~timeType~'RELATIVE~unit~'seconds~editorString~'fields*20*40timestamp*2c*20*40message*2c*20*40logStream*2c*20*40log*0a*7c*20filter*20*40message*20like*20*2fERROR*2f*0a~queryId~'942558f2be1d6-f1aad3ba-4d770b6-485c478d-c447f11f663f7ca856f1f3c~source~(~'*2fnotify*2fecs*2fadmin~'*2fnotify*2fecs*2fantivirus-web~'*2fnotify*2fecs*2fantivirus-worker~'*2fnotify*2fecs*2fapi-web~'*2fnotify*2fecs*2fapi-worker-internal~'*2fnotify*2fecs*2fapi-worker-jobs~'*2fnotify*2fecs*2fapi-worker-letters~'*2fnotify*2fecs*2fapi-worker-periodic~'*2fnotify*2fecs*2fapi-worker-receipts~'*2fnotify*2fecs*2fapi-worker-reporting~'*2fnotify*2fecs*2fapi-worker-research~'*2fnotify*2fecs*2fapi-worker-retry-tasks~'*2fnotify*2fecs*2fapi-worker-save-api-notifications~'*2fnotify*2fecs*2fapi-worker-sender~'*2fnotify*2fecs*2fapi-worker-sender-letters~'*2fnotify*2fecs*2fapi-worker-service-callbacks~'*2fnotify*2fecs*2fdocument-download-api~'*2fnotify*2fecs*2fdocument-download-frontend~'*2fnotify*2fecs*2fmigration~'*2fnotify*2fecs*2ftemplate-preview-web~'*2fnotify*2fecs*2ftemplate-preview-worker))


