##  `users`
| column name        | data type          | details  |
| ------------- |:-------------:| :-----|
| `id`           | integer|        not null, primary key |
| `username`     | string      |   not null, indexed, unique |
| `first_name`| string      |    not null, indexed |
| `last_name` | string      |    not null, indexed |
| `location` | string      |     |
| `email` | string     |    not null, indexed, unique |
| `description` | text     |    |
| `password_digest` | string      |    not null |
| `session_token` | string     |   not null, indexed, unique |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime      |    not null |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* index on `first_name`
* index on `last_name`
* has_many `:boards`
* has_many `:pins`
* has_many `:follows, as: :followable`
* has_many `:followers, as: :followable`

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

