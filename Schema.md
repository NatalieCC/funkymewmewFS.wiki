Users
 column name        | data type          |  details|
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| username      | string     |   not null, indexed, unique |
| email      | string     |   not null, indexed, unique |
| password_digest | string     |   not null |
|session_token | string     |   not null, indexed, unique |
|created_at | datetime    |   not null |
| updated_at | datetime    |   not null |

Pins
| column name        | data type          | details  |
| ------------- |:-------------:| -----:|
| id     | integer	 | not null,primary key |
| title      | string      |   not null |
| user_id |integer      |    not null, indexed, foreign key |

boards
| column name        | data type          | details  |
| ------------- |:-------------:| -----:|
| id     | integer	 | not null,primary key |
| title      | string      |   not null |
| user_id |integer      |    not null, indexed, foreign key |

boards_pins
follows
column name| data type       | details | 
| ------------- |:-------------:| -----:|
| id     | integer | not null,primary key |
| follower_id      | integer      |   not null, indexed, foreign key |
| followable_id | 	integer    |   not null, indexed, foreign key |