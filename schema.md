## USERS

***

| Column Name  |   data type | details| 
| ------------- | ------------- | ------------- | 
|`id`  | integer  | not null, primary key | 
|`name`| string| nut null, unique, indexed | 
|`email`| string  | nut null, unique, indexed | 
| `session_token`  | string  | not null, indexed, unique | 
| `password_digest`  | string  |  not null | 
| `created_at` |datetime  |  not null | 
| `updated_at` | datetime  |  not null | 




***

***
## POSTS

| Column Name  |   data type | details| 
| ------------- | ------------- | ------------- | 
|`id`  | integer  | not null, primary key | 
|`body`|string| nut null | 
|`author_id`|integer| nut null, indexed | 
| `created_at` |datetime  |  not null | 
| `updated_at` | datetime  |  not null | 


`author_id` references users


***

***
## COMMENTS

| Column Name  |   data type | details| 
| ------------- | ------------- | ------------- | 
|`id`    | integer  | not null, primary key | 
|`body`   |string| nut null | 
|`author_id`   |integer| nut null, indexed | 
|`post_id`    |integer| nut null, indexed | 
|`parent_comment_id`| integer| | 
| `created_at` |datetime  |  not null | 
| `updated_at` | datetime  |  not null | 

`post_id` refers to posts

`author_id` refers to users

`parent_comment_id` refers to comment the comment is nested under (not required)



***

***

## REACTIONS

| Column Name  |   data type | details| 
| ------------- | ------------- | ------------- | 
|`id`    | integer  | not null, primary key | 
| `reaction_type`  |string| nut null | 
|`user_id`   |integer| nut null | 
|`reacted_id`    |integer| nut null | 
|`reacted_type`    |string| nut null | 
| `created_at`|datetime  |  not null | 
| `updated_at` | datetime  |  not null | 

`user_id` refers to users

`reacted_id` refers to the id to the content reacted to 

`reacted_type` refers to comment/post/media

`reacted_id` unique for `reacted_type` and `user_id` combination (i.e 1 user cannot react to the same content multiple times

model level inclusion validations for `reacted_type`


***

***

## FRIENDS
| Column Name  |   data type | details| 
| ------------- | ------------- | ------------- | 
|`id`    | integer  | not null, primary key | 
| `user_id`  |integer| nut null | 
|`friend_id`   |integer| nut null | 
| `created_at`|datetime  |  not null | 
| `updated_at` | datetime  |  not null | 


`user_id` refers to users

`friend_id` refers to users




