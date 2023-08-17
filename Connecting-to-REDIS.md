Sometimes it might be necessary to connect to REDIS via cli to troubleshoot.

Connecting to redis involves the following steps:

1. Go 'inside' the **admin** ecs container (please see [Running commands inside ECS containers](https://github.com/alphagov/notifications-manuals/wiki/Running-commands-inside-ECS-containers/_edit))
2. Type the following commands

```
flask shell
from app.extensions import redis_client
```


(optional) To check if redis has connected successfully you can use the command
```
redis_client.redis_store.ping() 
```
(if you get a 'True', then it is ok to continue)


You can then use any redis-cli commands listed in this link https://redis-py.readthedocs.io/en/latest/commands.html

example:
You can replace redis_client.redis_store.ping() with redis_client.redis_store.get(...) or redis_client.redis_store.delete(...) if you want to get or delete a key


Note: These instructions are used to connect to redis running on NOTIFY.
      These instructions and commands work from the admin container.
      Up to 17/08/2023 the only environment that has the necessary REDIS_URL defined is preview.


