##  `users`
| column name        | data type          | details  |
| ------------- |:-------------:| :-----|
| `id`           | integer|        not null, primary key |
| `username`     | string      |   |
| `first_name`| string      |     |
| `last_name` | string      |    |
| `location` | string      |     |
| `email` | string     |    not null, indexed, unique |
| `description` | text     |    |
| `age` | string    |   not null |
| `password_digest` | string      |    not null |
| `session_token` | string     |   not null, indexed, unique |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime      |    not null |
* index on `:age`
* index on `:email, unique: true`
* index on `:session_token, unique: true`


## `boards`
| column name        | data type          | details  |
| ------------- |:-------------:| :-----|
| `id`           | integer|        not null, primary key |
| `name`     | string      |   not null, indexed|
| `description`| text      |     |
| `user_id` | integer      |    not null, indexed, foreign key |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime      |    not null |
* `user_id` references `users` 
* index on `[:user_id, :name], unique: true`


## `pins`
| column name        | data type          | details  |
| ------------- |:-------------:| :-----|
| `id`           | integer|        not null, primary key |
| `title`     | string      |   not null|
| `description`| text      |     |
| `user_id` | integer      |    not null, indexed, foreign key |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime      |    not null |
* `user_id` references `users`
* index on `:user_id`


## `boards_pins`
| column name        | data type          | details  |
| ------------- |:-------------:| :-----|
| `id`           | integer|        not null, primary key |
| `pin_id` | integer      |    not null, indexed, foreign key |
| `board_id` | integer      |    not null, indexed, foreign key |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime      |    not null |
* `pin_id` references `pins`
* `board_id` references `boards`
* index on `[:board_id, :pin_id], unique: true`


## `follows`
| column name        | data type          | details  |
| ------------- |:-------------:| :-----|
| `id`           | integer|        not null, primary key |
| `follower_id` | integer      |    not null, indexed, foreign key |
| `followable_id` | integer      |    not null, indexed, foreign key |
| `followable_type` | string      |    not null, indexed |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime      |    not null |
* `follower_id` reference `users`
* `followable_id` and `followable_type` references `users/boards`
* index on `:follower_id`
* index on `[:followable_type, :followable_id]`


## `comments`
| column name        | data type          | details  |
| ------------- |:-------------:| :-----|
| `id`           | integer|        not null, primary key |
| `user_id` | integer      |    not null, indexed, foreign key |
| `pin_id` | integer      |    not null, indexed, foreign key |
| `content` | text      |    not null |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime      |    not null |
* `user_id` reference `users`
* `pin_id` references `pins`
* index on `:pin_id`
