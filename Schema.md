## Users

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## Products

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|title|string|not null, indexed, unique|
|description|string|not null, unique|
|quantity|integer|not null|
|price|integer|not null, unique|
|user_id|integer|not null, unique|
|cart_id|integer|not null, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on user_id
* index on cart_id
* user_id references user
* cart_id references cart

## Cart

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|user_id|integer|not null, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on user_id
* user_id references user

