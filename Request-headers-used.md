In order to make further decisions on request headers we decided to keep a list

These were found using `git grep headers\\.get` and looking at headers sent during a request normally .

The links are indicative they will get out of date, but seemed worth doing.

The following is a list of public facing code bases with headers in each.

### Headers used by all flask apps

* accept-encoding

### notifications-utils 

* [x-forwarded-for](https://github.com/alphagov/notifications-utils/blob/7dd76f661bc2cda068b523bf6aca094fd763fb76/notifications_utils/logging/flask.py#L54)

### notifications-api

* [X-Notify-User-Id](https://github.com/alphagov/notifications-api/blob/8667e07f9e9062d0fa57dda220d48903db493929/app/authentication/auth.py#L81)
* [User-Agent](https://github.com/alphagov/notifications-api/blob/8667e07f9e9062d0fa57dda220d48903db493929/app/v2/errors.py#L139)
* [x-amz-cf-id](https://github.com/alphagov/notifications-api/blob/8667e07f9e9062d0fa57dda220d48903db493929/app/authentication/auth.py#L135)
[Authorization](https://github.com/alphagov/notifications-api/blob/8667e07f9e9062d0fa57dda220d48903db493929/app/authentication/auth.py#L168)

### notifications-admin

* [X-Forwarded-For](https://github.com/alphagov/notifications-admin/blob/7e1b364a13ae7c9a2f58ebf81929f036292d55b6/app/event_handlers.py#L56)
* Any use of session implies cookies, implies the cookie header

### document-download-frontend

Nothing found

### document-download-api

* [Authorization](https://github.com/alphagov/document-download-api/blob/f820255a4c112ce1dc3ba20b926317a642af1ba7/app/utils/authentication.py#L31)



Some other headers that are set that we might want for logging or are consumed by other parts of the infra (or by flask). These are sent in normal requests to admin in chrome

* :authority
* :method
* :path
* :scheme
* accept
* accept-language
* cache-control
* cookie
* priority
* referer
* sec-ch-ua
* sec-ch-ua-mobile
* sec-ch-ua-platform
* sec-fetch-dest
* sec-fetch-mode
* sec-fetch-site
* sec-fetch-user
* upgrade-insecure-requests
* user-agent