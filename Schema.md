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
|title|string|not null|
|description|string|not null|
|quantity|integer|not null|
|price|integer|not null|
|user_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on title
* index on user_id
* user_id references user

## Cart

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|user_id|integer|not null|
|product_id|integer|not null|
|quantity| integer|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* user_id+product_id indexed and unique
* index on product_id
* index on user_id
* user_id references user

## Cart and Product Join's Table

|column name|data type|details|
|-----------|---------|-------|
|product_id|integer|not null, primary key|
|cart_id|integer|not null, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|



## Reviews

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|title|string|not null|
|body|string|not null|
|stars|integer|not null|
|user_id|integer|not null, index, unique|
|product_id|integer|not null, index, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on user_id
* index on product_id
* user_id references user who wrote the review
* product_id references the product you're writing the review for

