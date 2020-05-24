## users
| column name | data type | details |
| --- |:---:| --- |
| id | integer | not null, primary key |
| email | string | not null, unique |
| account_type | string | not null |
| first_name | string | not null |
| last_name | string | not null |
| about | text | |
| profile_picture_url | string | not null |
| phone_number | string | not null, unique |
| password_digest | string | not null |
| session_token | string | not null, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `email, unique: true`
* index on `phone_number, unique: true`
* index on `session_token, unique: true`

## tasks
| column name | data type | details |
| --- |:---:| --- |
| id | integer | not null, primary key |
| artist_id | integer | not null, foreign key |
| client_id | integer | not null, foreign key |
| title | string | not null |
| type | string | not null |
| details | text | not null |
| completed | boolean | not null |
| start_date | datetime | not null |
| end_date | datetime | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `artist_id` references `artists`
* index on `artist_id`
* index on `client_id`

## reviews
| column name | data type | details |
| --- |:---:| --- |
| id | integer | not null, primary key |
| task_id | integer | not null, foreign key | 
| rating | integer | not null |
| details | text | |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `task_id` references `tasks`
* index on `task_id`

