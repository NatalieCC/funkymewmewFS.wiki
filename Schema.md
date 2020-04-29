## `users`
 column name        | data type          |  details|
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| username      | string     |   not null, indexed, unique |
| email      | string     |   not null, indexed, unique |
| password_digest | string     |   not null |
|session_token | string     |   not null, indexed, unique |
|created_at | datetime    |   not null |
| updated_at | datetime    |   not null |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many :boards
* has_many :pins
* has_many :follows


## `pins`
| column name        | data type          | details  |
| ------------- |:-------------:| -----:|
| id     | integer	 | not null,primary key |
| user_id |integer      |    not null, indexed, foreign key |
|created_at | datetime    |   not null |
| updated_at | datetime    |   not null |
* user_id references users
* index on user_id
* belongs_to :user
* belongs_to :board

## `boards`
| column name        | data type          | details  |
| ------------- |:-------------:| -----:|
| id     | integer	 | not null,primary key |
| title      | string      |   not null |
| user_id |integer      |    not null, indexed, foreign key |
|created_at | datetime    |   not null |
| updated_at | datetime    |   not null |
* user_id references users
* index on user_id
* belongs_to :user
* has_many :pins
* has_many :follows

## `follows`
column name| data type       | details | 
| ------------- |:-------------:| -----:|
| id     | integer | not null,primary key |
| follower_id      | integer      |   not null, indexed, foreign key |
|created_at | datetime    |   not null |
| updated_at | datetime    |   not null |
* follower_id references users
* index on follower_id