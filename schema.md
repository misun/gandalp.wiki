## Users
|column name###|data type###|details###|
|---|---|---|
|id|integer|null false, primary key|
|f_name|string|null false|
|l_name|string|null false|
|username|string|null false|
|password_digest|string|null false|
|session_token|string|null false|
|created_at|datetime|not null|
|updated_at|datetime|not null|
|zip_code|string|optional|
|birthday|date|optional|
|Businesses|
|Photos|

## Businesses
|column name###|data type###|details###|
|---|---|---|
|id|integer|null false, primary key|
|owner_id|integer|null false, foreign key|
|name|string|null false|
|price_range|string|null false|
|category|string|null false|
|address|string|null false|
|phone|string|null false|
|address|string|optional|
|direction|string|null false|
|phone|string|null false|
|monday|string|optional|
|tuesday|string|optional|
|wednesday|string|optional|
|thursday|string|optional|
|friday|string|optional|
|saturday|string|optional|
|sunday|string|optional|
|created_at|datetime|null false|
|updated_at|datetime|null false|
|Reviews|
|Photos|

## Reviews
|column name###|data type###|details###|
|---|---|---|
|id|integer|null false, primary key|
|user_id|integer|null false, foreign key|
|business_id|integer|null false, foreign key|
|rating|integer|null false|
|body|text|null false|
|timestamp|date|null false|
|created_at|datetime|null false|
|updated_at|datetime|null false|
|Photos|

## Photos
|column name###|data type###|details###|
|---|---|---|
|id|integer|null false, primary key|
|img_url|string| null false|
|user_id|integer|null false, foreign key|
|business_id|integer|null false, foreign key|