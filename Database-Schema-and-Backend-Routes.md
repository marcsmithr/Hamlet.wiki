![image](https://github.com/marcsmithr/Hamlet/assets/111596216/03e7a193-8f9f-4a92-b030-9e1de1a1960f)

## `Users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| email       | string    | not null, unique          |
| user_name   | string    | not null, unique          |
| profile_pic | string    |                           |
| hash_password | string  | not null                  |


## `Posts`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| community_id | integer  |  foreign key              |
| cause_id     | integer  |  foreign key              |
| goal_id      | integer  |  foreign key              |
| event_id     | integer  |  foreign key              |
| text         | string   |                           |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

* `user_id` references `users` table
* `community_id` references `Communities` table
* `cause_id` references `Causes` table
* `goal_id` references `Goals` table
* `event_id` references `Events` table

## `Post_Images`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| post_id     | integer   | not null, foreign key     |
| image_url   | varchar   | not null                  |

* `post_id` references `Posts` table

## `Post_Likes`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| user_id     | integer   | not null, foreign key     |
| post_id     | integer   | not null, foreign key     |
| is_like     | boolean   | not null                  |

* `user_id` references `users` table
* `post_id` references `Posts` table



## `Comments`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| post_id     | integer   | not null, foreign key     |
| parent_id   | integer   |  foreign key              |
| text         | string   |                           |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

* `user_id` references `users` table
* `post_id` references `Posts` table
* `parent_id` references `Comments` table

## `Comment_Images`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| comment_id  | integer   | not null, foreign key     |
| image_url   | varchar   | not null                  |

* `comment_id` references `Comments` table

## `Comment_Likes`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| user_id     | integer   | not null, foreign key     |
| comment_id  | integer   | not null, foreign key     |

* `user_id` references `users` table
* `comment_id` references `Comments` table

## `Communities`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| owner_id    | integer   | not null, foreign key     |
| name        | string    | not null                  |
| description | string    | not null                  |
| community_banner | string |                         |
| is_public | boolean | not null                      |

* `owner_id` references `users` table

## `Community_Users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| user_id     | integer   | not null, foreign key     |
| community_id | integer | not null, foreign key     |
| is_mod      | boolean | not null                   |

* `user_id` references `users` table
* `community_id` references `Communities` table

## `Community_Rules`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| community_id | string   | not null, foreign key     |
| rule         | string   | not null                  |

* `community_id` references `Communities` table

## `Causes`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| owner_id    | integer   | not null, foreign key     |
| community_id | integer   |  foreign key             |
| name        | string    | not null                  |
| description | string    | not null                  |
| community_banner | string |                         |
| is_public | boolean | not null                      |

* `owner_id` references `users` table
* `community_id` references `communities` table

## `Cause_Likes`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| user_id     | integer   | not null, foreign key     |
| cause_id  | integer   | not null, foreign key       |

* `user_id` references `users` table
* `cause_id` references `Causes` table

## `Polls`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| community_id| integer   | not null, foreign key     |
| cause_id  | integer   | not null, foreign key       |
| goal_id  | integer   | not null, foreign key        |
| prompt   | string   | not null                      |

* `user_id` references `users` table
* `communty_id` references `Communities` table
* `cause_id` references `Causes` table
* `goal_id` references `Goals` table

## `Poll_Options`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| poll_id     | integer   | not null, foreign key     |
| option   | string   | not null                      |
| is_selected   | boolean   | not null                |

* `poll_id` references `polls` table

## `Poll_Votes`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| poll_option_id| integer   | not null, foreign key   |
| user_id| integer   | not null, foreign key          |

* `poll_options_id` references `Poll_Options` table

## `Event`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| owner_id    | integer   | not null, foreign key     |
| community_id | integer   |  foreign key             |
| cause_id | integer   |  foreign key                 |
| details | string    | not null                      |
| name        | string    | not null                  |
| start_date  | date      | not null                  |
| end_date  | date      | not null                    |
| description | string    | not null                  |
| location    | string      |                         |
| is_public | boolean | not null                      |
| cover_image | string | not null                     |

* `owner_id` references `users` table
* `community_id` references `communities` table
* `cause_id` references `causes` table

## `Goals`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| owner_id    | integer   | not null, foreign key     |
| community_id | integer   |  foreign key             |
| cause_id | integer   |  foreign key                 |
| numeric_goal | string    |                          |
| numeric_suffix | string  |                          |
| name        | string    | not null                  |
| start_date  | date      | not null                  |
| end_date  | date      | not null                    |
| description | string    | not null                  |
| is_checklist | boolean | not null                   |
| is_approved  | boolean | not null                   |
| cover_image | string | not null                     |

* `owner_id` references `users` table
* `community_id` references `communities` table
* `cause_id` references `causes` table

## `checklist`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| goal_id     | integer   | not null, foreign key     |
| description   | string   | not null                 |

* `goal_id` references `goals` table

## `Checklist_Items`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| checklist_id     | integer | not null, foreign key  |
| check_item   | string   | not null                  |
| is_checked   | boolean   | not null                 |

* `checklist_id` references `checklists` table