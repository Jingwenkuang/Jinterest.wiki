##  `users`
| column name        | data type          | details  |
| ------------- |:-------------:| :-----|
| `id`           | integer|        not null, primary key |
| `username`     | string      |   not null, indexed, unique |
| `first_name`| string      |    not null |
| `last_name` | string      |    not null |
| `location` | string      |     |
| `email` | string     |    not null, indexed, unique |
| `description` | text     |    |
| `password_digest` | string      |    not null |
| `session_token` | string     |   not null, indexed, unique |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime      |    not null |
* index on `:username, unique: true`
* index on `:email, unique: true`
* index on `:session_token, unique: true`
* index on `:first_name`
* index on `:last_name`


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
* belongs_to `:user`
* has_many `:pins`
* has_many `:follows, as: :followable`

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
